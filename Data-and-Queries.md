The collector writes three tables in the database named by `IVYDB_CLICKHOUSE_DATABASE`. The examples below use `hyperliquid`. Read them with the read-only user (see [Configuration](Configuration#read-only-user-research-and-inspection)).

## `candles_1m`

One row per symbol per minute, once ClickHouse has merged repeats (see [Read with de-duplication](#read-with-de-duplication)).

| Column | Type | Meaning | API field |
|---|---|---|---|
| `symbol` | `LowCardinality(String)` | Hyperliquid coin name, such as `BTC` or `0G` | `s` |
| `open_time` | `DateTime64(3, 'UTC')` | Start of the minute | `t` |
| `close_time` | `DateTime64(3, 'UTC')` | `open_time` plus 59.999 seconds | `T` |
| `open` | `Float64` | First trade price in the minute | `o` |
| `high` | `Float64` | Highest trade price | `h` |
| `low` | `Float64` | Lowest trade price | `l` |
| `close` | `Float64` | Last trade price | `c` |
| `volume` | `Float64` | Amount traded, in units of the coin, not in dollars | `v` |
| `trades` | `UInt32` | Number of trades | `n` |
| `inserted_at` | `DateTime64(3, 'UTC')` | When this copy was written. Decides which copy wins | (set by ClickHouse) |

- **Engine:** `ReplacingMergeTree(inserted_at)`, sorted by `(symbol, open_time)`, one partition per month (`toYYYYMM(open_time)`).
- **Values are not rounded or rescaled.** The API sends prices and volume as decimal strings; they are stored as `Float64`. Some look like whole numbers because of the market's tick size (BTC prices) or size precision (`0G` volume).
- **Minutes with no trades** usually arrive as candles with `trades = 0`, `volume = 0`, and the previous price repeated in all four price columns. Leave them out, or weight them, when measuring returns, volatility, or liquidity.
- **Missing minutes are missing rows.** Nothing fills them. Some can be holes from downtime longer than the REST horizon.
- **Delisted symbols stay.** Their rows remain after the collector stops fetching them.
- **Volume is not comparable across coins.** For an approximate value in USDC, multiply by price: `volume * close`. 92.68 BTC at a close of 59,494 is about 5.51 million USDC.

## `ingestion_runs`

One row per finished cycle. Plain `MergeTree`, sorted by `started_at`.

| Column | Type | Meaning |
|---|---|---|
| `run_id` | `UUID` | Cycle identifier; joins to `ingestion_symbol_status` |
| `mode` | `Enum8('initial', 'incremental')` | `initial` if the cycle found at least one symbol with no stored rows |
| `started_at`, `finished_at` | `DateTime64(3, 'UTC')` | Start and end of the cycle |
| `symbols_total` | `UInt32` | Symbols selected this cycle, including skipped allowlist entries |
| `symbols_ok`, `symbols_failed` | `UInt32` | Collected symbols that did and did not fail in any phase. Skipped symbols count in neither |
| `candles_inserted` | `UInt64` | Rows sent to `candles_1m`, including overlap repeats |
| `status` | `Enum8('success', 'partial', 'failed')` | `success`: every symbol collected, none skipped. `failed`: no symbol collected. Otherwise `partial` |
| `error` | `String` | Empty on `success`. Otherwise lists the symbols, for example `failed: BTC, ETH; skipped (not an active Hyperliquid perp): FOO`, or the exception when the whole cycle failed. At most 1,000 characters |

A cycle that failed before it reached the symbols (for example, the `meta` request failed) writes a `failed` row with zero counts and the exception in `error`, such as `HTTPStatusError: ...`. If ClickHouse itself is down, that row cannot be written either.

## `ingestion_symbol_status`

One row per symbol per phase of each cycle. A symbol that had gaps repaired has more than one row in the same cycle. Plain `MergeTree`, sorted by `(run_id, symbol)`.

| Column | Type | Meaning |
|---|---|---|
| `run_id` | `UUID` | The cycle |
| `symbol` | `LowCardinality(String)` | The symbol |
| `mode` | `Enum8('initial', 'incremental')` | `initial` for a new symbol's first fetch; `incremental` for catch-up and gap repair |
| `requested_start` | `DateTime64(3, 'UTC')` | Start asked for (for a new symbol, `initial_backfill_start_time_utc` or the horizon floor) |
| `effective_start` | `DateTime64(3, 'UTC')` | Start actually fetched, after clamping to the horizon |
| `requested_end` | `DateTime64(3, 'UTC')` | End of the window |
| `rows_fetched`, `rows_inserted` | `UInt32` | Candles received and sent to ClickHouse |
| `status` | `Enum8('success', 'skipped', 'failed')` | `skipped` marks an allowlisted symbol that is not an active perpetual; nothing was fetched for it |
| `error` | `String` | The exception message when `failed`; `not an active Hyperliquid perp` when `skipped` |
| `recorded_at` | `DateTime64(3, 'UTC')` | When the row was written |

## Read with de-duplication

The same minute can be stored more than once until ClickHouse merges the copies in the background ([why](Architecture#storage-and-repeated-writes)). A plain `SELECT` can therefore return repeated minutes. Use one of these two forms whenever the result must have one row per minute.

**`FINAL`** asks ClickHouse to merge while reading. It is the simplest form and fine for one symbol or a few days:

```sql
SELECT open_time, open, high, low, close, volume, trades
FROM hyperliquid.candles_1m FINAL
WHERE symbol = 'BTC'
  AND open_time >= now64(3) - INTERVAL 1 DAY
ORDER BY open_time;
```

**`argMax`** keeps, for each minute, the values of the copy with the largest `inserted_at`. It is usually faster for many symbols or long ranges:

```sql
SELECT
    c.symbol,
    c.open_time,
    argMax(c.open,   c.inserted_at) AS open,
    argMax(c.high,   c.inserted_at) AS high,
    argMax(c.low,    c.inserted_at) AS low,
    argMax(c.close,  c.inserted_at) AS close,
    argMax(c.volume, c.inserted_at) AS volume,
    argMax(c.trades, c.inserted_at) AS trades
FROM hyperliquid.candles_1m AS c
WHERE c.symbol IN ('BTC', 'ETH')
  AND c.open_time >= '2026-10-01 00:00:00' AND c.open_time < '2026-10-08 00:00:00'
GROUP BY c.symbol, c.open_time
ORDER BY c.symbol, c.open_time;
```

The `c.` prefixes matter. The results are named after the columns (`open`, `close`, ...), and ClickHouse resolves a bare name to a same-named result first. Inside another expression, a bare `close` could then mean the aggregated value instead of the column, which fails or gives wrong numbers.

Put the `symbol` and `open_time` filters in every query. They match the table's sort order and partitions, so ClickHouse reads only the matching part of the table.

## Example queries

### Hourly candles from minute candles

The open is the first minute's open, the close is the last minute's close:

```sql
SELECT
    toStartOfHour(c.open_time)      AS hour,
    argMin(c.open, c.open_time)     AS open,
    max(c.high)                     AS high,
    min(c.low)                      AS low,
    argMax(c.close, c.open_time)    AS close,
    sum(c.volume)                   AS volume,
    sum(c.volume * c.close)         AS notional_usdc,
    sum(c.trades)                   AS trades,
    count()                         AS minutes_present
FROM hyperliquid.candles_1m AS c FINAL
WHERE c.symbol = 'ETH'
  AND c.open_time >= now64(3) - INTERVAL 7 DAY
GROUP BY hour
ORDER BY hour;
```

For other bar sizes, replace `toStartOfHour(c.open_time)` with `toStartOfInterval(c.open_time, INTERVAL 5 MINUTE)` or `toStartOfDay(c.open_time)`. `minutes_present` below 60 shows an hour with missing minutes.

### Which symbols are stored, and since when

```sql
SELECT
    symbol,
    min(open_time) AS first_candle,
    max(open_time) AS last_candle,
    uniqExact(open_time) AS minutes_stored
FROM hyperliquid.candles_1m
GROUP BY symbol
ORDER BY minutes_stored DESC;
```

### Daily coverage for one symbol

A full day has 1,440 minutes:

```sql
SELECT
    toDate(open_time) AS day,
    uniqExact(open_time) AS minutes_present,
    1440 - minutes_present AS minutes_missing
FROM hyperliquid.candles_1m
WHERE symbol = 'BTC'
GROUP BY day
ORDER BY day DESC
LIMIT 30;
```

### The most active markets yesterday

```sql
SELECT symbol, round(sum(volume * close)) AS notional_usdc, sum(trades) AS trades
FROM hyperliquid.candles_1m FINAL
WHERE open_time >= toStartOfDay(now64(3)) - INTERVAL 1 DAY
  AND open_time <  toStartOfDay(now64(3))
GROUP BY symbol
ORDER BY notional_usdc DESC
LIMIT 20;
```

### All gaps, including old ones

This is the query behind the quality report's `gaps` section. It reads the whole table, so it can be slow:

```sql
SELECT
    symbol,
    prev_open AS gap_after,
    open_time AS gap_before,
    (toUnixTimestamp64Milli(open_time) - toUnixTimestamp64Milli(prev_open)) / 60000 - 1 AS missing_minutes
FROM
(
    SELECT symbol, open_time,
           lagInFrame(open_time) OVER (PARTITION BY symbol ORDER BY open_time) AS prev_open
    FROM hyperliquid.candles_1m FINAL
)
WHERE prev_open != toDateTime64(0, 3)
  AND (toUnixTimestamp64Milli(open_time) - toUnixTimestamp64Milli(prev_open)) > 60000
ORDER BY symbol, gap_after;
```

## Monitoring queries

Recent cycles:

```sql
SELECT started_at, finished_at, mode, status, symbols_ok, symbols_failed, candles_inserted
FROM hyperliquid.ingestion_runs
ORDER BY started_at DESC
LIMIT 20;
```

Symbols that failed in the last day, with one example message:

```sql
SELECT symbol, count() AS failures, any(error) AS example_error
FROM hyperliquid.ingestion_symbol_status
WHERE status = 'failed'
  AND recorded_at >= now64(3) - INTERVAL 1 DAY
GROUP BY symbol
ORDER BY failures DESC;
```

Symbols furthest behind. This includes delisted symbols, which the quality report leaves out because it first asks Hyperliquid which symbols are active:

```sql
SELECT symbol, max(open_time) AS last_candle,
       dateDiff('minute', max(open_time), now64(3)) AS minutes_behind
FROM hyperliquid.candles_1m
GROUP BY symbol
ORDER BY minutes_behind DESC
LIMIT 20;
```

Raw duplicate keys waiting for a merge. A short list is normal:

```sql
SELECT symbol, open_time, count() AS copies
FROM hyperliquid.candles_1m
GROUP BY symbol, open_time
HAVING copies > 1
ORDER BY copies DESC
LIMIT 50;
```

## The quality report

`hyperliquid-candles-quality` prints these sections as plain text:

| Section | Shows |
|---|---|
| `latest_by_symbol` | Last stored candle and minutes behind, for currently active symbols |
| `freshness_alerts` | Symbols at least `alert_warn_min` behind, labelled `warning`, `serious`, `urgent`, or `critical` |
| `duplicate_keys` | Up to 50 raw keys with more than one copy |
| `gaps` | Every gap in the table, recoverable or not |
| `daily_counts` | Rows per day and symbol (raw rows, so repeats count), newest 500 |
| `parts` | Active ClickHouse parts and disk size per month |
| `last_runs` | The 20 most recent cycles |

## From Python

The project already depends on `clickhouse-connect`. A minimal research read into a pandas DataFrame (install `pandas` in your own environment):

```python
import os

import clickhouse_connect

client = clickhouse_connect.get_client(
    host=os.environ["CH_HOST"],
    port=8123,
    username=os.environ["CH_READONLY_USER"],
    password=os.environ["CH_READONLY_PASSWORD"],
)
candles = client.query_df(
    """
    SELECT open_time, open, high, low, close, volume, trades
    FROM hyperliquid.candles_1m FINAL
    WHERE symbol = {symbol:String}
      AND open_time >= {start:DateTime64(3)}
    ORDER BY open_time
    """,
    parameters={"symbol": "BTC", "start": "2026-10-01 00:00:00"},
)
```

`{symbol:String}` is a server-side query parameter: ClickHouse inserts the value safely, so a symbol name can never change the SQL.
