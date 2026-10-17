Hyperliquid Long-Term Candles is a small collector service. It copies one-minute candles for every Hyperliquid perpetual future into a ClickHouse database, and keeps doing so for as long as it runs.

This wiki is for people who want to know how it works, change it, or run it in an unusual way. To install and use it, the [README](https://github.com/GerardWu100/hyperliquid-long-term#readme) is enough.

## Why it exists

Hyperliquid's public API serves only the most recent 5,000 one-minute candles per market, which is about 3.47 days. Anything older is gone from the API. A research dataset longer than that has to be collected while it is still available, so the collector polls the API every 30 minutes and stores what it gets.

A few terms used throughout:

| Term | Meaning |
|---|---|
| Perpetual (perp) | A futures contract with no expiry date. Hyperliquid lists each one under a coin name such as `BTC` |
| Candle | A summary of one minute of trading: open, high, low, and close price (OHLC), volume, and trade count |
| Closed candle | A candle whose minute has ended, so its values no longer change |
| REST horizon | The recent window of candles the API still serves; set to 5,000 candles in `config.toml` |
| Watermark | The newest candle open time already stored for a symbol. The collector reads it from ClickHouse each cycle |
| Cycle | One pass over all selected symbols: fetch what is missing, store it, record the result |

## What it does

- Asks Hyperliquid for the list of active perpetual markets at the start of each cycle.
- Collects all of them, or only a list you choose.
- For each symbol, fetches the closed candles after its watermark, plus a five-candle overlap, and inserts them into `candles_1m`.
- Fetches up to the full REST horizon for a symbol it has never seen.
- Looks for holes inside the REST horizon after catch-up and fetches them again.
- Paces its requests below Hyperliquid's per-IP request budget and retries temporary failures.
- Waits for ClickHouse to become reachable instead of crashing when it starts first.
- Records each cycle in `ingestion_runs` and each symbol's result in `ingestion_symbol_status`.
- Creates its three tables when they are missing, with column compression chosen by benchmark.
- Can send startup and failure alerts through an Apprise API server.
- Prints a data quality report on request: freshness, gaps, duplicate keys, daily counts, ClickHouse parts, and recent runs.

It does not install, configure, or back up ClickHouse. It does not trade, read Hyperliquid's WebSocket feed, or download Hyperliquid's historical S3 archive. A hole older than the REST horizon cannot be filled by this service.

## Main parts

All product code is in `src/hyperliquid_candles/`.

- `app.py`: one ingestion cycle in three phases, and the service entry point.
- `scheduler.py`: runs a cycle at start, then one every `poll_interval_sec`, and stops cleanly on a signal.
- `config.py`: reads `.env` (ClickHouse and Apprise) and `config.toml` (everything else).
- `hyperliquid/`: the HTTP client, symbol discovery from `meta`, and candle parsing and validation.
- `ingestion/`: time-window arithmetic, the backward-paging fetcher, overlap windows, and gap-finding SQL.
- `storage/`: ClickHouse connection and readiness wait, table definitions, candle inserts, watermarks, and run records.
- `quality/checks.py`: the quality report.
- `ratelimit.py`: the token bucket that paces API requests.
- `notifications.py`: Apprise alerts.
- `logging_setup.py`: console and log file output.

## Project shape

```mermaid
flowchart LR
    HL["Hyperliquid REST<br/>api.hyperliquid.xyz/info"] -->|"meta, candleSnapshot"| C["Collector cycle"]
    CH[("ClickHouse")] -->|"watermarks, gaps"| C
    C -->|"candles_1m"| CH
    C -->|"ingestion_runs<br/>ingestion_symbol_status"| CH
    C --> L["Log files and docker logs"]
    C -.->|"warnings and errors"| A["Apprise API (optional)"]
```

## Pages

| Page | Read it to |
|---|---|
| [Architecture](Architecture) | Follow one cycle, see the API limits, and understand why restarts and repeated writes are safe |
| [Configuration](Configuration) | Look up a `config.toml` option, a `.env` variable, or the ClickHouse grants |
| [Operations](Operations) | Run, update, monitor, back up, and troubleshoot a deployment |
| [Data and Queries](Data-and-Queries) | Learn the table columns and copy SQL that reads candles correctly |
| [Development](Development) | Run from a checkout, test, and publish a release |
