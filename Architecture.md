## Component boundaries

```mermaid
flowchart LR
    Main["app.main()"] --> Notify["notifications.py"]
    Main --> Config["config.py"]
    Main --> Sched["scheduler.py"]
    Sched --> RunOnce["app.run_once()"]
    RunOnce --> Ready["storage/clickhouse_client.py"]
    RunOnce --> Schema["storage/schema.py"]
    RunOnce --> Cycle["app.run_ingestion_cycle()"]
    Cycle --> Client["hyperliquid/client.py"]
    Client --> Bucket["ratelimit.py"]
    Client --> Parse["hyperliquid/candles.py"]
    Cycle --> Universe["hyperliquid/universe.py"]
    Cycle --> Windows["ingestion/windows.py<br/>ingestion/incremental.py"]
    Cycle --> Fetch["ingestion/fetch.py"]
    Cycle --> Gaps["ingestion/gaps.py"]
    Cycle --> Store["storage/watermarks.py<br/>storage/writer.py<br/>storage/runs.py"]
```

Each area has one job:

- `hyperliquid/` talks to the API and turns its JSON into checked `Candle` objects. It knows nothing about ClickHouse.
- `ingestion/` decides which time windows to fetch. Apart from the gap SQL, it is pure arithmetic and is tested without a network.
- `storage/` owns every SQL statement that reads or writes the candle and run tables.
- `app.py` joins them into one cycle and owns error isolation: which failures stop a symbol, and which stop the cycle.
- `scheduler.py` owns timing and shutdown. It does not know what a cycle does.

There is no local state. No file, cache, or variable remembers progress between cycles. The stored candles in ClickHouse are the only record of what has been collected, so every restart takes the same path as a normal cycle.

## One cycle

`run_once()` runs one cycle. The long-running service calls it repeatedly; `hyperliquid-candles-run-once` calls it once.

1. Connect to ClickHouse and run `SELECT 1`. If the error looks like a network problem, wait and try again, forever (see [Restarts and failures](#restarts-and-failures)).
2. Run `CREATE DATABASE IF NOT EXISTS` and `CREATE TABLE IF NOT EXISTS` for the three tables. A user without the `CREATE DATABASE` grant skips the first statement.
3. Ask Hyperliquid for `meta`, the list of perpetual markets. Keep every market not flagged `isDelisted`, then apply `symbols_mode`.
4. Read the watermark of every stored symbol: `SELECT symbol, max(open_time) FROM candles_1m GROUP BY symbol`.
5. Compute the last closed minute and the oldest minute the API still serves (the horizon floor).
6. **Phase 1, new symbols.** For each selected symbol with no stored rows, fetch from the horizon floor (or `initial_backfill_start_time_utc`, if later) to the last closed minute.
7. **Phase 2, catch-up.** For each stored symbol, fetch from its watermark minus `overlap_candles` minutes to the last closed minute. The start is never earlier than the horizon floor.
8. **Phase 3, gap repair.** Find holes inside the horizon and fetch each one again (see [Gap repair](#gap-repair)).
9. Insert one row per symbol and phase into `ingestion_symbol_status`, then one summary row into `ingestion_runs`.

Every phase uses the same fetch function and inserts a symbol's rows as soon as that symbol's fetch finishes, in chunks of at most `batch_insert_max_rows`. Memory use therefore depends on one symbol, not on the whole market. A failure while fetching or inserting one symbol marks that symbol `failed` and the cycle moves to the next one.

## Time windows

All internal times are Unix epoch milliseconds in UTC. They become ClickHouse `DateTime64(3, 'UTC')` values only at insert time.

The collector never stores the minute that is still in progress, because its values will change. The last closed candle is the one that opened one minute before the current minute.

The horizon floor is the open time of the oldest candle in a window of $N$ candles that ends at the last closed candle. $N$ candles span $N - 1$ one-minute gaps:

$$
\text{floor} = \text{last closed} - (N - 1) \times 60\,000 \text{ ms}
$$

**Worked example.** The clock reads 14:37:20 UTC and `rest_horizon_candles` is 5,000.

| Value | Result |
|---|---|
| Current minute opens at | 14:37 |
| Last closed candle opens at | 14:36 |
| Horizon floor | 14:36 minus 4,999 minutes, about 83.3 hours (3.47 days) earlier |
| `BTC` watermark | 14:05 |
| Catch-up window with `overlap_candles = 5` | 14:00 to 14:36, which is 37 candles |

Hyperliquid documents 5,000 candles. A probe on 13 July 2026 returned 5,198 rows for a wider request, so the configured 5,000 is a small safety margin, not an exact limit.

## Why the fetcher pages backward

`candleSnapshot` takes a `startTime` and an `endTime`. When the requested window is wider than what the API holds, the response keeps the candles nearest `endTime` and silently drops the oldest ones. Paging forward from `startTime` would keep receiving the same newest chunk and never reach the older candles.

`ingestion/fetch.py` therefore pages backward:

1. Request `[start, end]`.
2. If the oldest candle returned is at or before `start`, stop: the window is covered.
3. Otherwise set `end` to one minute before the oldest candle returned and request again.
4. Stop on an empty page, or if `end` failed to move backward. The second check stops an endless loop if the API ever ignores `endTime`.

Because callers already clamp windows to the horizon, nearly every call ends after one request. The result is de-duplicated by `(symbol, open_time)` and sorted.

## Hyperliquid API limits

All requests are `POST https://api.hyperliquid.xyz/info`. Hyperliquid limits each IP address to a total request weight of 1,200 per minute. Weight is a cost unit, not a request count:

| Request | Weight |
|---|---|
| `meta` | 20 |
| `candleSnapshot` | 20, plus 1 for every 60 candles returned |

The response size is not known before sending, so the client reserves an upper bound from the number of minute slots requested:

$$
w = 20 + \left\lfloor \frac{\text{slots}}{60} \right\rfloor
$$

| Request | Slots | Weight reserved |
|---|---|---|
| Catch-up after a 30-minute sleep | about 37 | 20 |
| Full horizon for a new symbol | 5,000 | 20 + 83 = 103 |

`ratelimit.py` is a token bucket: a counter that refills at `weight_budget_per_min` (1,000 in the shipped `config.toml`) and holds at most one minute of budget. Before each HTTP attempt, the client takes the request's weight from the bucket and sleeps until enough has refilled. Reserving before the request, not after, stops a burst of large requests at startup.

**What this means for cycle length.** With 200 symbols, a normal cycle reserves about 200 × 20 = 4,000 weight, so it takes about 4 minutes at 1,000 per minute. A first start with an empty table reserves about 200 × 103 = 20,600, so it takes about 21 minutes. Both fit inside the default 30-minute sleep.

Two limits of this design:

- The bucket starts full, so the first minute can spend up to two minutes of budget (2,000 weight). The retry on HTTP 429 absorbs the overshoot.
- The 1,200 limit is shared by everything on the same IP address. The budget assumes the collector is the only client. Two collectors, or a manual `run-once` while the service runs, each have their own bucket.

**Retries.** `tenacity` retries a request on network errors, HTTP 429, HTTP 5xx, and other HTTP error statuses. `max_retries` is the total number of attempts, including the first. The wait grows exponentially from 1 second, up to 30 seconds, with random jitter. Every attempt reserves its weight again.

## Candle validation

`hyperliquid/candles.py` checks each candle before it can reach ClickHouse. It rejects a candle when:

- the interval is not `1m`;
- the open time is not on a minute boundary, or the close time is not open time plus 59,999 ms;
- the high is below the open, low, or close, or the low is above any of them;
- the volume or trade count is negative.

The client also rejects a response that contains another symbol or a candle outside the requested window. One bad candle fails that symbol for that phase; nothing from it is stored. The next cycle tries again. A change in the API format therefore shows up as failed symbols in the logs, not as damaged rows.

Prices and volume arrive as decimal strings and are stored as `Float64` without rounding. See [Data and Queries](Data-and-Queries) for the columns.

## Storage and repeated writes

`candles_1m` uses the `ReplacingMergeTree(inserted_at)` table engine, sorted by `(symbol, open_time)` and partitioned by month of `open_time`.

ClickHouse writes each insert as a new *part* (a set of files on disk) and later *merges* parts in the background. During a merge, `ReplacingMergeTree` keeps only one row per sorting key, `(symbol, open_time)`: the one with the largest `inserted_at`. `inserted_at` defaults to the insert time, so the newest copy wins.

The collector does write the same candle more than once, on purpose:

| Source of a repeat | Why it is there |
|---|---|
| The five-candle overlap in every catch-up | Covers clock edges and replaces a candle the API corrected shortly after it closed |
| Gap repair | Refetches the stored candles on both sides of each hole |
| A cycle that failed half way | The next cycle starts again from the watermark |
| Two collectors on one database | Both write the same minutes |

So the guarantee is not "each candle is written once". It is:

1. **No lost minutes on restart.** Progress comes from stored rows, so a crash between fetch and insert only means the next cycle fetches that window again.
2. **One logical row per minute.** Every copy of a minute has the same key, and the same month partition, so merges collapse them to the newest one.
3. **Reading is exact if you de-duplicate.** Merges run when ClickHouse chooses, so raw duplicates can exist for a while. A query that uses `FINAL` or `argMax(..., inserted_at)` returns one row per minute at any time. [Data and Queries](Data-and-Queries) has the SQL.

The quality report's `duplicate_keys` section counts raw duplicates. A short list that empties after merges is normal.

Startup uses `CREATE TABLE IF NOT EXISTS`. It never changes an existing table, so a table created by an older version keeps its old codecs. The run tables use plain `MergeTree`; they are logs and are never de-duplicated.

### Column compression

Codecs are per-column encodings that ClickHouse applies before writing to disk. They were chosen by benchmark (see [`COMPRESSION_BENCHMARK.md`](https://github.com/GerardWu100/hyperliquid-long-term/blob/master/COMPRESSION_BENCHMARK.md)). All are lossless.

| Columns | Codec | Why |
|---|---|---|
| `open_time`, `close_time`, `inserted_at` | `DoubleDelta, ZSTD(12)` | Timestamps 60 seconds apart have a constant second difference |
| `open`, `high`, `low`, `close` | `Delta(8), ZSTD(12)` | Adjacent minute prices are close, so their differences compress well. Measured 32% smaller than plain `ZSTD` |
| `volume` | `ZSTD(12)` | Volume is noisy; `Delta` made it 20% larger |
| `trades` | `T64, ZSTD(12)` | `T64` packs bounded integers into the fewest bits |
| `symbol` | `LowCardinality(String)` | A few hundred distinct values stored as a dictionary |

## Gap repair

A gap is one or more missing minutes between two stored candles of the same symbol. Gaps appear after downtime that the overlap does not cover, or after a symbol failed in an earlier cycle.

Phase 3 runs this search, limited to rows at or after the horizon floor so the `FINAL` read touches only recent partitions:

```sql
SELECT symbol, prev_open AS gap_after, open_time AS gap_before, ...
FROM (
    SELECT symbol, open_time,
           lagInFrame(open_time) OVER (PARTITION BY symbol ORDER BY open_time) AS prev_open
    FROM hyperliquid.candles_1m FINAL
    WHERE open_time >= <horizon floor>
)
WHERE prev_open != toDateTime64(0, 3)
  AND open_time - prev_open > 1 minute
```

For each gap in a symbol it still collects, the cycle fetches `[gap_after, gap_before]`, including both stored edges, and inserts the result. Gaps of delisted symbols are skipped. If the search query itself fails, the cycle logs it and skips repair; candles already inserted stay.

Some gaps cannot be closed:

- **Older than the horizon.** The API no longer serves those minutes. They stay as permanent holes, and the quality report's `gaps` section (which searches the whole table) lists them.
- **Not a candle at the source.** Hyperliquid does not promise a candle for every minute, though in practice it sends candles with zero trades. If the source has no candle, the refetch returns nothing and the gap is searched again each cycle until it ages out of the horizon.

## Restarts and failures

| What happens | Effect |
|---|---|
| Container or host restarts | `restart: unless-stopped` starts it again (after a host reboot, once the Docker daemon starts). The first cycle runs at once and catches up from the watermarks |
| ClickHouse is not reachable yet | Connection errors (refused, timeout, unknown host name, and similar) are retried for ever. The wait starts at 2 seconds, doubles up to 60 seconds, and adds up to 1 second of jitter. Each retry logs `ClickHouse not ready` |
| ClickHouse rejects the login or a grant | Not retried inside the cycle. The cycle fails, the service logs it and tries again after the next sleep |
| `meta` request fails after retries | The whole cycle fails. A `failed` run row with the exception in `error` is written, if ClickHouse accepts it |
| An allowlisted symbol is not an active perpetual | It is skipped with a warning and a `skipped` status row; the other symbols are collected and the run is `partial` |
| One symbol fails (API error, bad candle, insert error) | That symbol is `failed` for that phase; the cycle continues. The run status becomes `partial`, or `failed` if every symbol failed |
| Writing the run rows fails | Logged and ignored. The candles are already stored |
| Down for longer than the horizon | The catch-up start is clamped to the horizon floor. Minutes older than that are lost for good |
| `SIGTERM` or `SIGINT` (for example `docker stop`) | The service stops after the current cycle, or within 1 second if it is sleeping. `docker stop` kills it after 10 seconds anyway; an interrupted cycle is repeated by the next start |

A failed cycle never ends the service: the scheduler logs the exception, sleeps, and runs the next cycle. The scheduler measures the sleep from the end of a cycle, so the time between cycle starts is the cycle's own length plus `poll_interval_sec` plus a random 0 to 30 seconds.

`ingestion_runs.mode` is `initial` when the cycle found at least one new symbol, and `incremental` otherwise. The `error` column lists failed and skipped symbols, or holds the exception when the whole cycle failed; per-symbol exception text is in `ingestion_symbol_status.error` and in the logs.

## Alerts

`notifications.py` adds a logging handler to the `hyperliquid_candles` loggers. It forwards:

- a startup notice, sent before the configuration loads, so even a broken configuration announces itself;
- every warning and error from the service's own code, with at most one warning alert and one error alert per 15 minutes;
- a final alert if setup or the scheduler stops with an exception.

An alert carries only the logger name and the fixed message template, such as `ClickHouse not ready: %s`. Values and tracebacks stay in the local logs, so credentials cannot leak into a chat channel. Delivery runs in a background thread with a queue of 8 messages and 5-second timeouts, so a dead Apprise server never slows collection.

A process cannot report its own sudden death: a power cut or `SIGKILL` sends nothing. Freshness thresholds (`alert_*_min`) are used only by the quality report; the service does not watch freshness on its own. See [Operations](Operations#monitoring) for outside checks.
