How to run the code from a checkout, test it, and ship it. For what the parts do, read [Architecture](Architecture) first.

## Run from a checkout

You need Python 3.13, [`uv`](https://docs.astral.sh/uv/), and a ClickHouse server you can reach over HTTP.

```bash
git clone https://github.com/GerardWu100/hyperliquid-long-term.git
cd hyperliquid-long-term
uv sync
cp .env.example .env      # then set the ClickHouse values
uv run hyperliquid-candles
```

A local run reads `config.toml` and `.env` from the project root and writes logs to `logs/` there. Set `HL_DATA_DIR` to put logs, and an optional `config.toml` override, in another folder. `.env` always comes from the project root.

For a ClickHouse container on the same machine, use `localhost` and the port Docker publishes on the host, not `8123` inside the container (see [Configuration](Configuration#host-and-port-the-common-mistake)).

To try it without filling your database with every market, set `symbols_mode = "allowlist"` and `symbols_allowlist = ["BTC"]`, and point `IVYDB_CLICKHOUSE_DATABASE` at a scratch database.

## Commands

| Command | Does |
|---|---|
| `uv run hyperliquid-candles` | The service: one cycle now, then one after every sleep, until stopped |
| `uv run hyperliquid-candles-run-once` | One cycle, then prints `run_id`, status, and counts |
| `uv run hyperliquid-candles-quality` | Prints the quality report |
| `uv run python main.py` | Same as `hyperliquid-candles` |
| `uv run python scripts/run_once.py` | Same as `hyperliquid-candles-run-once`, for schedulers that need a file path |
| `uv run python scripts/run_quality_report.py` | Same as `hyperliquid-candles-quality` |

The three commands are defined under `[project.scripts]` in `pyproject.toml`.

## Tests

```bash
uv run pytest -q
```

The tests are in `tests/unit/`. They use fake candle sources and fake ClickHouse clients, so they need no network, no ClickHouse, and no `.env`. They cover window arithmetic, backward paging, overlap and horizon clamping, candle validation, request weights, chunked inserts, gap SQL and parsing, schema DDL (including the codecs and that startup never alters existing tables), configuration loading, override merging and unknown keys, allowlist skipping, run metadata (`skipped` rows and the `error` column), log pruning, notifications, and the quality report's symbol filter.

Nothing tests against the live Hyperliquid API or a real ClickHouse server. After changing the client, the fetcher, or SQL, run one cycle against a scratch database and read the quality report.

`ruff` is installed with the project (`uv run ruff check`, `uv run ruff format`) but has no configuration and CI does not run it.

`pytest`, `ruff`, and `matplotlib` (used by `blog/generate_charts.py`) are in the `dev` dependency group. `uv sync` installs them; the Docker image runs `uv sync --no-dev` and does not contain them.

## Changing the schema

Startup runs `CREATE TABLE IF NOT EXISTS` and never alters a table. A change to the DDL in `storage/schema.py` therefore reaches only new databases. Existing deployments keep their old table until someone migrates it by hand, and the tests assert that startup leaves existing tables alone. Plan a migration step, and say so in the release notes, for any schema change.

## CI workflows

| Workflow | Runs on | Does |
|---|---|---|
| `.github/workflows/tests.yml` | Every push to `master`, every pull request, and when called by another workflow | `uv sync --locked`, then `uv run pytest -q` |
| `.github/workflows/publish-image.yml` | Pushes to `master` that change the image, `v*.*.*` tags, and the **Run workflow** button | Runs the tests first, then builds and pushes the image |

`uv sync --locked` fails if `uv.lock` does not match `pyproject.toml`, so run `uv lock` after changing dependencies.

The image workflow builds `linux/amd64` and `linux/arm64` on one runner (QEMU emulates arm64), caches layers in GitHub Actions, and logs in to GHCR with the workflow's own `GITHUB_TOKEN`. Because it calls the test workflow first, a commit with failing tests is never published.

Its `paths` filter lists only the files that enter the image: `Dockerfile`, `.dockerignore`, `pyproject.toml`, `uv.lock`, `README.md` (the package build reads it), `config.toml`, `src/`, `scripts/`, and the workflow itself. A push that changes only tests, guides, or the blog does not rebuild. If you make the Dockerfile copy another file, add it to the filter too. Tag pushes ignore the filter, so a release always builds.

## Releases

Image tags come from git, not from `pyproject.toml`:

| Push | Image tags |
|---|---|
| A commit to `master` that changes the image | `latest` and `sha-<7 characters>` |
| Git tag `vX.Y.Z` | `X.Y.Z`, `X.Y`, `X`, and `sha-<7 characters>`. `latest` does not move |

No release has been tagged yet. To cut release `X.Y.Z`:

1. Set `version = "X.Y.Z"` in `pyproject.toml` and run `uv lock`, so the package version matches. Nothing reads it at runtime.
2. Run `uv run pytest -q`.
3. Commit and push to `master`.
4. Tag and push the tag:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

5. Watch the **Publish Docker image** run in the Actions tab. Optionally create a GitHub release with notes: `gh release create vX.Y.Z --generate-notes`.

Use a new major version when users must act: a renamed setting or environment variable, or a schema change that needs a migration. Use a minor version for new features and a patch version for fixes. Deployments pinned to `X` then never receive a change that needs their attention.

## Docker from a checkout

`docker-compose.yml` builds the image from the checkout instead of pulling it. It needs `.env` in the repository and an existing `single` network:

```bash
cp .env.example .env
docker network inspect single >/dev/null 2>&1 || docker network create single
docker compose up --build -d
```

Update it with `./update.sh` (see [Operations](Operations#updating)).

## Project layout

| Path | Holds |
|---|---|
| `src/hyperliquid_candles/` | All product code (see [Home](Home#main-parts)) |
| `scripts/` | Thin wrappers that call the package |
| `tests/unit/` | Offline tests |
| `config.toml`, `.env.example` | Shipped settings and the secrets template |
| `clickhouse-user-example.xml`, `clickhouse-readonly-user-example.xml` | Example ClickHouse users |
| `Dockerfile`, `docker-compose.yml`, `docker-compose.example.yml`, `update.sh` | Container build and deployment |
| `docs/reference/IMPLEMENTATION_PLAN.md` | The original design contract, with the reasons behind most decisions |
| `COMPRESSION_BENCHMARK.md` | Measurements behind the column codecs |
| `CODE_EXPLAINED.html` | A function-by-function walkthrough with real inputs and outputs |
| `notes.md` | Notes on rate limits, duplicates, and Hyperliquid field quirks |
| `blog/` | A bilingual article about the project and its chart generator |

Folders that need one have a `GUIDE_*.md` with design reasons and a dated journal of changes. Read `GUIDE_ROOT.md` first.
