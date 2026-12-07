# Contract: hl-invest-worker job runner

**Feature**: `001-platform-foundation`. The worker has no HTTP interface (Constitution IV). Its
contract is the command line, its environment, its exit codes, its log summary and the rows it
writes. Research: R-013 … R-017.

## Command

```text
python -m main run <job-name>
```

Run from `src/` (the image's working directory and `ENTRYPOINT ["python", "-m", "main"]`, with the
CronJob passing `args: ["run", "heartbeat"]`). Locally: `make run JOB=heartbeat`.

| Job name | Does | Counts |
|---|---|---|
| `heartbeat` | Opens a database session, records the run, does no external call and no other write | always `0 / 0 / 0` |

Later features add jobs to the registry in `runner/` and a `jobs` row through a backend
migration; the command shape stays.

## Run lifecycle

1. Load and validate settings. Invalid → exit `2`, message names the variable.
2. Connect to Postgres. Unreachable → log the failure, exit `1` (no row can be written).
3. Look up `jobs.name = <job-name>`. Missing → exit `2` ("Unknown job …"). Unknown names in the
   CLI registry also exit `2` before connecting.
4. `pg_try_advisory_lock` on the job. Not acquired → log `job_run_skipped` (reason
   `already running`), exit `0`, write nothing.
5. Mark older `RUNNING` rows of this job `FAILED` ("Interrupted before finishing").
6. Insert the run: `RUNNING`, `started_at = now()`, `worker_version`, committed at once.
7. Execute the job.
8. Update the run to `SUCCEEDED` with `finished_at` and counts, or to `FAILED` with `finished_at`
   and a short `failure_reason`. Commit, release the lock, log `job_run_finished`.

SIGTERM/SIGINT at any point after step 6: cancel the job, record `FAILED` ("Stopped by the
platform"), exit `143` within 30 s. An exception in step 7 → `FAILED` with the exception's safe
message ("Heartbeat failed: database query failed"), never a stack trace, host or SQL; exit `1`.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Run succeeded, or skipped because the same job is already running |
| `1` | Run failed (recorded as `FAILED` when the database was reachable) |
| `2` | Invalid configuration or unknown job |
| `143` | Stopped by SIGTERM (recorded as `FAILED`) |

## Logs (stdout, one JSON object per line)

| `event` | Fields |
|---|---|
| `job_run_started` | `job`, `runId`, `workerVersion` |
| `job_run_finished` | `job`, `runId`, `outcome` (`SUCCEEDED`/`FAILED`), `fetched`, `rejected`, `written`, `durationMs`, `failureReason` (when failed) |
| `job_run_skipped` | `job`, `reason` |
| `orphan_runs_failed` | `job`, `count` |

Every line also has `timestamp` (UTC ISO 8601) and `level`. No secret, connection string or
password is ever logged (settings use `SecretStr`).

## Environment (`.env.example`; pydantic-settings, one class per concern, fail fast)

| Variable | Secret | Required | Example (placeholder) | Purpose |
|---|---|---|---|---|
| `DATABASE_HOST` | no | yes | `localhost` | Postgres host (`postgres-rw.postgres.svc.cluster.local` in cluster) |
| `DATABASE_PORT` | no | no (5432) | `5432` | |
| `DATABASE_NAME` | no | yes | `hl_invest` | |
| `DATABASE_USERNAME` | **yes** (Vault) | yes | `changeme` | From `kv/apps/hl-invest/postgres` |
| `DATABASE_PASSWORD` | **yes** (Vault) | yes | `changeme` | From `kv/apps/hl-invest/postgres` |
| `WORKER_VERSION` | no | no (`dev`) | `dev` | Recorded on each run; the chart sets the image tag |
| `LOG_LEVEL` | no | no (`INFO`) | `INFO` | |
| `HEARTBEAT_DELAY_SECONDS` | no | no (`0`) | `0` | Test/dev only: makes the heartbeat wait, to exercise overlap and stop handling. Capped at 300; never set in the chart |

Exact variable names follow the skill's `config/database.py` prefix; if it differs, the skill's
names win and this table and the chart are updated together. No provider keys
(`SEC_USER_AGENT`, `EODHD_API_TOKEN`, `FRED_API_KEY`) exist in this feature.

## Database access

| Table | Access |
|---|---|
| `jobs` | `SELECT` only |
| `job_runs` | `INSERT`, `UPDATE` of its own rows and of orphaned `RUNNING` rows of the same job |
| anything else | none; asserted by a test (research R-016) |
