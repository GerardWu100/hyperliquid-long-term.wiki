The collector reads three things at startup:

| Source | Holds | Location |
|---|---|---|
| `.env` | ClickHouse connection and the optional Apprise URL. Secret | Always `.env` in the project root: `/app/.env` in the container |
| `config.toml` | Schedule, symbols, request limits, batch size, log level, alert thresholds. Not secret | `$HL_DATA_DIR/config.toml` if that file exists, otherwise the copy built into the project root |
| `HL_DATA_DIR` | Folder for `logs/` and an optional `config.toml` | Process environment only. Unset means the project root. The image sets `/data` |

All three are read once when the process starts. After a change, restart the service (in Docker, recreate the container; see [Operations](Operations#after-editing-env-or-configtoml)).

`HL_DATA_DIR` cannot be set in `.env`, because the collector must know where its files are before it reads anything else.

## `.env`

Copy [`.env.example`](https://github.com/GerardWu100/hyperliquid-long-term/blob/master/.env.example) and fill it in. Never commit the result; `.gitignore` already excludes it.

| Variable | Required | Meaning |
|---|---|---|
| `IVYDB_CLICKHOUSE_HOST` | Yes | ClickHouse host name or IP address, as seen from where the collector runs |
| `IVYDB_CLICKHOUSE_PORT` | Yes | ClickHouse **HTTP** port (8123 by default). The native protocol port (9000) does not work |
| `IVYDB_CLICKHOUSE_USERNAME` | Yes | ClickHouse user |
| `IVYDB_CLICKHOUSE_PASSWORD` | Yes | That user's password |
| `IVYDB_CLICKHOUSE_SECURE` | Yes | `true` for HTTPS, `false` for plain HTTP. Also accepts `1`/`0`, `yes`/`no`, `on`/`off` |
| `IVYDB_CLICKHOUSE_DATABASE` | Yes | Database for the three tables, usually `hyperliquid` |
| `APPRISE_URL` | No | Apprise API URL such as `apprise://apprise-api:8000/<key>`. Empty or missing turns alerts off |

### Host and port: the common mistake

The right values depend on where the collector runs:

| Collector runs | `IVYDB_CLICKHOUSE_HOST` | `IVYDB_CLICKHOUSE_PORT` |
|---|---|---|
| On the host with `uv run`, ClickHouse in Docker | `localhost` | The port Docker publishes on the host, for example `50050` |
| In Docker, on the same Docker network as ClickHouse | The ClickHouse container name from `docker ps` | The port inside the container, `8123` |
| Anywhere, ClickHouse on another machine | That machine's name or IP address | Its HTTP port, and `IVYDB_CLICKHOUSE_SECURE=true` if it uses TLS |

Inside a container, `localhost` means the container itself, so it never reaches ClickHouse.

### Which value wins

For the six ClickHouse variables, the `.env` file wins. A process environment variable is used only when the file does not have that key. This is deliberate: a shell that exports a password containing `$` can silently change it, and the file is the documented source.

`APPRISE_URL` follows the same rule: the file first, then the environment.

A `$` in the password is safe in `.env`, with one exception: the file reader (`python-dotenv`) replaces `${NAME}` with the value of the variable `NAME`, even inside quotes. Choose a password without the two characters `${` next to each other.

### Apprise URL

`APPRISE_URL` must use the `apprise://` scheme (or `apprises://` for HTTPS) and point at an [Apprise API](https://github.com/caronc/apprise-api) server that stores your notification targets under a key. Write `apprise://host:port/KEY`, not `.../notify/KEY`: the library adds `/notify/` itself. Any other scheme logs `APPRISE_URL is invalid; notifications are disabled` and the collector runs without alerts.

## `config.toml`

The shipped file comments every option. Values below are the shipped values.

### Schedule

| Option | Shipped | Meaning |
|---|---|---|
| `poll_interval_sec` | `1800` | Seconds to sleep after each cycle. A random 0 to 30 seconds (at most a tenth of this value) is added |
| `overlap_candles` | `5` | Already-stored minutes to fetch again in each catch-up |

Keep `poll_interval_sec` longer than one cycle takes (about 4 minutes for 200 symbols at the shipped budget) and far shorter than the REST horizon (about 83 hours). Polling every minute gives no benefit and creates many small ClickHouse parts.

### Hyperliquid requests

| Option | Shipped | Meaning |
|---|---|---|
| `rest_horizon_candles` | `5000` | How many recent minutes the API is assumed to serve. Sets the horizon floor for new symbols, catch-up, and gap repair |
| `weight_budget_per_min` | `1000` | Request weight the collector spends per minute. Hyperliquid's limit is 1,200 per IP address |
| `request_timeout_sec` | `30` | HTTP timeout for each request |
| `max_retries` | `4` | Total attempts for a request, including the first |

Lower `weight_budget_per_min` if other programs on the same IP address call Hyperliquid. Raising `rest_horizon_candles` above what the API really serves does no harm, but gains nothing.

### Symbols

| Option | Shipped | Allowed values |
|---|---|---|
| `symbols_mode` | `"all"` | `"all"`: every active perpetual. `"allowlist"`: only the symbols listed below |
| `symbols_allowlist` | `[]` | A TOML list such as `["BTC", "ETH", "SOL"]`. Used only in `"allowlist"` mode |
| `initial_backfill_start_time_utc` | `""` | Earliest time to fetch for a brand-new symbol, in ISO 8601 with a time zone, such as `"2026-10-15T00:00:00Z"`. Empty means the whole horizon |

Symbol names are Hyperliquid coin names, case-sensitive, as `meta` returns them.

> **Unknown allowlisted symbols.** If an allowlisted symbol is not an active perpetual (a typo, or a coin that was delisted), the cycle skips it and logs `Allowlisted symbols are not active Hyperliquid perps; skipping: ...`, which also sends a warning alert. The other symbols are still collected. The skipped symbol gets a `skipped` row in `ingestion_symbol_status`, and the run is `partial`. If no allowlisted symbol is active, the run is `failed`.

A start time earlier than the horizon floor is moved up to the floor, with a warning. A start time without a time zone fails the cycle whenever a new symbol appears.

### ClickHouse writes and readiness

| Option | Shipped | Meaning |
|---|---|---|
| `batch_insert_max_rows` | `100000` | Most rows in one insert call |
| `readiness_backoff_initial_sec` | `2` | First wait after ClickHouse is unreachable |
| `readiness_backoff_max_sec` | `60` | Longest wait between attempts; each wait doubles up to this |
| `readiness_backoff_jitter_sec` | `1` | Up to this many random seconds added to each wait |

### Logging and freshness thresholds

| Option | Shipped | Meaning |
|---|---|---|
| `log_level` | `"INFO"` | `"DEBUG"`, `"INFO"`, `"WARNING"`, or `"ERROR"`. An unknown name becomes `INFO` |
| `alert_warn_min` | `60` | Minutes behind before the quality report labels a symbol `warning` |
| `alert_serious_min` | `720` | ... `serious` (12 hours) |
| `alert_urgent_min` | `2880` | ... `urgent` (2 days) |
| `alert_critical_min` | `4320` | ... `critical` (3 days, before the 3.47-day horizon runs out) |

The four `alert_*` values affect only the quality report. They do not send alerts.

### Validation and missing keys

- These must be positive or startup fails: `poll_interval_sec`, `overlap_candles`, `rest_horizon_candles`, `weight_budget_per_min`, `request_timeout_sec`, `max_retries`, `batch_insert_max_rows`.
- `symbols_mode` must be `all` or `allowlist`, and `symbols_allowlist` must be a list.
- An unknown key (for example a typo such as `poll_interval_secs`) stops startup with `Unknown keys in <file>: [...]`.
- A value that cannot be converted to the option's type (for example `poll_interval_sec = "abc"`) stops startup.
- A key missing from the file keeps its built-in value. The defaults in `config.py` equal the shipped file, and a test checks this.

### Overriding `config.toml` in Docker

The image contains the shipped `config.toml`. To change settings, put a `config.toml` in the mounted data folder (`/data/config.toml`) with only the keys you change. Its keys are merged over the built-in file, so every key you leave out keeps its shipped value. For example, this file changes only the schedule and the symbols:

```toml
poll_interval_sec = 3600
symbols_mode = "allowlist"
symbols_allowlist = ["BTC", "ETH"]
```

Images built before commit `e39c34d` (including `v1.0.0`) replace the built-in file with the override completely; with those, copy the whole file.

## ClickHouse users and grants

The collector does not create users. Create one per purpose and give each the least access it needs.

### Writing user (the collector)

| Grant on `hyperliquid.*` | Used for |
|---|---|
| `SELECT` | Watermarks, gap search, quality report |
| `INSERT` | Candles and run records |
| `CREATE TABLE` | `CREATE TABLE IF NOT EXISTS` at the start of each cycle |
| `ALTER TABLE` | Listed in the project's setup instructions. The current code runs no `ALTER` statement |

`CREATE DATABASE` is optional. Without it, the collector logs that it is skipping database creation and expects the database to exist. Create it once as an administrator:

```sql
CREATE DATABASE IF NOT EXISTS hyperliquid;
```

With SQL-managed users (an administrator with `access_management` enabled):

```sql
CREATE USER hyperliquid_user IDENTIFIED WITH sha256_password BY 'replace-with-a-strong-password';
GRANT SELECT, INSERT, CREATE TABLE, ALTER TABLE ON hyperliquid.* TO hyperliquid_user;
```

With XML-managed users, use [`clickhouse-user-example.xml`](https://github.com/GerardWu100/hyperliquid-long-term/blob/master/clickhouse-user-example.xml). Copy it to the server's `users.d/` folder and replace the placeholder password first. ClickHouse reloads `users.d/` without a restart. Keep the `<grants>` block: an XML user without one receives every privilege on every database.

The quality report also reads `system.parts`. ClickHouse lists there only the tables a user has some access to, so the grants above are what make the `parts` section show the candle table.

### Read-only user (research and inspection)

[`clickhouse-readonly-user-example.xml`](https://github.com/GerardWu100/hyperliquid-long-term/blob/master/clickhouse-readonly-user-example.xml) defines a user limited three separate ways:

1. A `readonly = 2` profile: read queries and `SET` work; inserts and DDL are refused.
2. Grants of only `SHOW, SELECT ON hyperliquid.*`.
3. A `<networks>` list of addresses allowed to connect. The example allows every address (`::/0`); replace it with your own address or VPN range.

Use this user for notebooks and research code, so a mistake there cannot change the candles.
