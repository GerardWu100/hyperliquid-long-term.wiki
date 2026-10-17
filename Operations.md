How to run a deployment, keep it healthy, and fix it when it stops. The [README](https://github.com/GerardWu100/hyperliquid-long-term#readme) has the install steps; this page explains what is behind them.

## What runs

One container, `hyperliquid-candles`, with one process. It opens no ports: it only makes outgoing connections to `api.hyperliquid.xyz` over HTTPS, to ClickHouse over its HTTP interface, and, if set, to an Apprise API server. ClickHouse runs separately and is not part of this project.

## The image

GitHub Actions builds `ghcr.io/gerardwu100/hyperliquid-long-term` for `linux/amd64` (ordinary PCs and cloud servers) and `linux/arm64` (Raspberry Pi and ARM servers). Docker pulls the right one by itself.

| Tag | Points at | Use it to |
|---|---|---|
| `latest` | The newest build from `master` | Follow every change |
| `sha-<7 characters>` | One commit, for example `sha-0867ad4` | Pin an exact build |
| `X.Y.Z`, `X.Y`, `X` | A release from a `vX.Y.Z` git tag | Pin a release, take only fixes (`X.Y`), or take all non-breaking changes (`X`) |

No release tag has been pushed yet, so only `latest` and `sha-...` exist today.

The image is `python:3.13-slim` plus `uv`, the locked dependencies, `src/`, `scripts/`, and the shipped `config.toml`. It starts `uv run hyperliquid-candles` and sets `HL_DATA_DIR=/data`. It contains no `.env` and no credentials: the Dockerfile copies named files only, and `.dockerignore` also excludes `.env`, logs, and data.

## Compose files

The repository has two Compose files for the same service:

| | `docker-compose.example.yml` | `docker-compose.yml` |
|---|---|---|
| Image | Pulls the published image | Builds from the checkout |
| Needs a clone | No | Yes |
| Host data folder | `~/.containers/hyperliquid-long-term` | `~/.containers/hyperliquid-candles` |
| `.env` on the host | `~/.containers/hyperliquid-long-term/.env` | `.env` in the checkout |
| Network `single` | Created if it does not exist | Must already exist (`external: true`) |
| Update with | `docker compose pull && docker compose up -d` | `./update.sh` |

The network is how the collector finds ClickHouse (and Apprise) by container name. ClickHouse must be attached to the same network. If yours uses another network, change `single` in the Compose file.

`TZ` in the example file sets only the clock of a shell inside the container. Candles, log lines, and log file names are always UTC.

## Volumes and files

| Inside the container | On the host (published-image setup) | Contents |
|---|---|---|
| `/data/logs/` | `~/.containers/hyperliquid-long-term/logs/` | Log files |
| `/data/config.toml` | `~/.containers/hyperliquid-long-term/config.toml` | Optional; only the keys you change, merged over the built-in settings |
| `/app/.env` | `~/.containers/hyperliquid-long-term/.env` | ClickHouse and Apprise settings, mounted read-only |

Create the `.env` file before the first start. If it is missing, Docker creates an empty folder with that name, the collector finds no settings, and it stops with `Missing required environment variable: IVYDB_CLICKHOUSE_HOST` in a restart loop. To fix it: `docker compose down`, delete the empty folder, create the file, start again.

The candles are in ClickHouse, not in these folders. Deleting the container or the data folder loses only logs and your `config.toml` copy.

## Logs

Every line goes to two places:

- the container output, read with `docker logs -f hyperliquid-candles`;
- files in `/data/logs/`: `YYYY-MM-DD_NNN.log` with every line, and `YYYY-MM-DD_NNN_errors.log` with errors only. The date is the UTC date the process started and `NNN` counts up from `001`.

The service writes one pair of files per process start. A one-off command run in the container (quality report, single cycle) starts its own pair. Disk use is bounded:

| Limit | Value |
|---|---|
| Size at which a file rolls over to `.log.1`, `.log.2`, ... | 10 MB |
| Rolled-over copies kept per file | 5 |
| Process runs (pairs of files) kept in the folder; older ones are deleted at startup | 30 |

The worst case is therefore about 30 × 2 × 6 × 10 MB, but a normal run stays far below one file. The `httpx` and `httpcore` libraries log at `WARNING`, so per-request lines appear only with `log_level = "DEBUG"`. The limits are constants at the top of `logging_setup.py`.

Docker's own copy of the output is also unlimited by default. To cap it, add this to the service in your Compose file (a Docker option, not part of the shipped file):

```yaml
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "3"
```

A healthy cycle looks like this (shortened):

```text
... INFO hyperliquid_candles.storage.clickhouse_client Connected to ClickHouse version 26.x
... INFO hyperliquid_candles.app Ingestion cycle complete run_id=... status=success symbols=... rows=...
... INFO hyperliquid_candles.scheduler Sleeping 1812.4 seconds before next ingestion cycle
```

## After editing `.env` or `config.toml`

Settings are read once, at process start. Recreate the container after any change:

```bash
docker compose up -d --force-recreate        # published image
./update.sh --force                          # clone setup
```

Recreate rather than restart. `.env` is a single-file bind mount, and many editors save by writing a new file and renaming it over the old one. The running container keeps seeing the old file until it is recreated.

## Updating

| Installed with | Update with |
|---|---|
| Published image, Compose | `docker compose pull && docker compose up -d` |
| Published image, `docker run` | `docker pull ghcr.io/gerardwu100/hyperliquid-long-term:latest`, `docker rm -f hyperliquid-candles`, then the same `docker run` command again |
| Clone | `./update.sh` |

Nothing updates by itself. After an update, the first cycle catches up from the stored watermarks, so a short outage loses nothing.

`update.sh` runs `git pull`, then rebuilds and restarts only if the pull brought new commits or nothing is running. `--force` rebuilds anyway: use it after editing `.env`, to pick up a newer base image, or to replace a container in a bad state. The script stops at the first error, so a failed `git pull` never redeploys old code. It works from any folder.

### Pinning

Replace `latest` in the Compose file with a `sha-...` tag, or a release tag once one exists, then run `docker compose up -d`. To move to a newer build, change the tag and run it again. Pinning protects you from an unwanted change, but you then have to watch the repository for fixes yourself.

## One-off commands

The image contains all three commands. Run them in the running container:

```bash
docker exec hyperliquid-candles uv run hyperliquid-candles-quality    # quality report
docker exec hyperliquid-candles uv run hyperliquid-candles-run-once   # one extra cycle
```

The quality report asks Hyperliquid for `meta` once and then reads ClickHouse. An extra cycle is safe for the data, because writes are idempotent, but it has its own request budget and shares the IP address's 1,200-per-minute limit with the service.

### Without the long-running service

`hyperliquid-candles-run-once` runs exactly one cycle and exits, so cron or a `systemd` timer can do the scheduling instead. For example, from a checkout:

```cron
*/30 * * * * cd /path/to/hyperliquid-long-term && uv run hyperliquid-candles-run-once
```

It exits with an error if ClickHouse rejects the login, and waits for ever if ClickHouse is unreachable, so the scheduler must not start a second copy while one is still waiting. The service sends Apprise alerts; `run-once` does not set up notifications.

## Monitoring

The service has no health endpoint. Four ways to watch it:

| Check | Catches | Misses |
|---|---|---|
| Apprise alerts | ClickHouse unreachable, failed cycles or symbols, rejected candles, failed metadata writes, startup and fatal errors | A host power cut or a killed container: nothing is left to send |
| `docker ps` | Restart loops (`Restarting`, or a recent start time) | A running process that writes nothing |
| `ingestion_runs` in ClickHouse | Everything above, from outside the container | A failing ClickHouse (check that separately) |
| Quality report | Symbols falling behind, gaps, duplicates, part counts | Nothing on its own; it runs only when you run it |

The most reliable outside check is the age of the last finished cycle. With the shipped settings a cycle finishes about every 35 minutes, so more than about 75 minutes means something is wrong:

```sql
SELECT dateDiff('minute', max(finished_at), now64(3)) AS minutes_since_last_cycle
FROM hyperliquid.ingestion_runs;
```

ClickHouse's HTTP interface can run this for any monitor that can make an HTTP request (Uptime Kuma, Gatus, a cron job). Use the read-only user and keep its password in the monitor's secret store:

```bash
curl -s -u "$CH_READONLY_USER:$CH_READONLY_PASSWORD" 'http://clickhouse-host:8123/' \
  --data-binary "SELECT dateDiff('minute', max(finished_at), now64(3)) FROM hyperliquid.ingestion_runs"
```

[Data and Queries](Data-and-Queries#monitoring-queries) has more checks: recent runs, failing symbols, and stale symbols.

The deadline that matters is the REST horizon. If the collector stays down for more than about 83 hours, the oldest missed minutes can no longer be downloaded. The quality report's `critical` level (3 days) is set to warn before that.

## Backups

The project does not back anything up. Only `candles_1m` matters: the two run tables are logs and can be lost. Back it up, because the collector cannot download minutes older than the horizon again.

Three choices, from simplest:

1. **Export closed months to Parquet files.** A month is final once it has ended and its gaps have been repaired, so export it a few days later. The read-only user is enough:

   ```bash
   clickhouse-client --host clickhouse-host --user readonly_user --ask-password \
     --query "SELECT * FROM hyperliquid.candles_1m FINAL
              WHERE toYYYYMM(open_time) = 202609
              ORDER BY symbol, open_time
              FORMAT Parquet" > candles_1m_202609.parquet
   ```

   Restore with `INSERT INTO hyperliquid.candles_1m FROM INFILE 'candles_1m_202609.parquet' FORMAT Parquet` in `clickhouse-client`. Restoring over existing rows is safe: the table de-duplicates.

2. **ClickHouse `BACKUP`.** `BACKUP TABLE hyperliquid.candles_1m TO Disk('backups', 'candles_1m.zip')` needs a backup disk in the server configuration and the `BACKUP` grant, so an administrator sets it up.

3. **Copy ClickHouse's data folder** while ClickHouse is stopped. This copies every database on the server.

## ClickHouse maintenance

Each insert creates a part, and ClickHouse merges parts in the background. The quality report's `parts` section shows active parts per month. If a month keeps many parts, or `duplicate_keys` stays full for days, an administrator can force a merge of one month:

```sql
OPTIMIZE TABLE hyperliquid.candles_1m PARTITION 202610 FINAL;
```

This rewrites the whole month and can be slow. Do not schedule it every cycle. The collector's user does not need the `OPTIMIZE` grant.

To see how much space the candles use:

```sql
SELECT formatReadableSize(sum(bytes_on_disk)) AS on_disk,
       sum(rows) AS raw_rows
FROM system.parts
WHERE database = 'hyperliquid' AND table = 'candles_1m' AND active;
```

## Common failures

| Symptom in the logs | Cause | Fix |
|---|---|---|
| `ClickHouse not ready: ... Name or service not known` repeating | The host name does not resolve: wrong container name, or the two containers are not on the same network | Check `IVYDB_CLICKHOUSE_HOST` against `docker ps`, and `docker network inspect single` |
| `ClickHouse not ready: ... Connection refused` | Wrong port (often the host-published port used inside Docker) or ClickHouse is down | Use the internal HTTP port, usually `8123` |
| `Missing required environment variable: ...` | `.env` is missing, incomplete, or a folder | See [Volumes and files](#volumes-and-files) |
| `Ingestion cycle failed` with `Authentication failed`, `ACCESS_DENIED`, or `Not enough privileges` | Wrong password or missing grant | Fix the user (see [Configuration](Configuration#clickhouse-users-and-grants)). The service retries after each sleep |
| `Allowlisted symbols are not active Hyperliquid perps; skipping: ...` and `partial` runs | A typo or a delisted coin in `symbols_allowlist`. The other symbols are still collected | Fix or remove it and recreate the container |
| `Unknown keys in /data/config.toml: [...]` at startup | A misspelled option in the override file | Fix the key name; see [Configuration](Configuration#validation-and-missing-keys) |
| Many `Transient Hyperliquid status 429` lines | Another program on the same IP address uses Hyperliquid too, or the budget is too high | Lower `weight_budget_per_min` |
| `Symbol X failed during incremental ingestion` with `Candle high is below ...` or a similar check | The API returned a candle that fails validation | Usually passes on the next cycle. If it repeats, the API format may have changed |
| Old entries in the quality report's `gaps` section that never close | The collector was down longer than the horizon | Nothing can recover them from this API |
| `APPRISE_URL is invalid; notifications are disabled` | The URL does not start with `apprise://` or `apprises://` | Fix it; see [Configuration](Configuration#apprise-url) |
| No alerts, even the startup notice | Apprise is not on the same network, or its key has no targets | Put both containers on `single`; test the key in the Apprise web page |
| Container running, but `ingestion_runs` has no new rows | The cycle is waiting for ClickHouse (look for `ClickHouse not ready`), or the `meta` request keeps failing | Read the latest log file |
