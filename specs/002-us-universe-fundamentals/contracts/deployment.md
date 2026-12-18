# Contract: deployment changes in 002

**Feature**: `002-us-universe-fundamentals`. Extends
[001 deployment.md](../../001-platform-foundation/contracts/deployment.md). Frontend and backend
deployments are unchanged except for new image tags. Research: R-119.

## hl-helm `charts/apps/hl-invest`: one CronJob per worker job

`values.yaml` keeps the `worker:` block for what every job shares (image, env, Vault secrets,
Postgres) and adds a `worker.jobs` list; `templates/worker.yaml` ranges over it, rendering one
CronJob each with 001's settings (`concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 600`,
history limits 3/3, `backoffLimit: 0`, `restartPolicy: Never`, `terminationGracePeriodSeconds: 30`).
The Vault secrets are rendered once and shared.

```yaml
worker:
  timeZone: Etc/UTC
  jobs:
    - {name: heartbeat,            schedule: "0 6 * * *", activeDeadlineSeconds: 3600, resources: {limits: {memory: 256Mi}}}
    - {name: universe-refresh,     schedule: "0 2 * * 0", activeDeadlineSeconds: 3600, resources: {limits: {memory: 512Mi}}}   # Sunday 02:00 UTC
    - {name: fundamentals-refresh, schedule: "0 4 * * 0", activeDeadlineSeconds: 3600, resources: {limits: {memory: 768Mi}}}   # after the universe
  workload:
    image: {name: hl-invest-worker, tag: "<run>-<sha7>", digest: "sha256:<…>"}
    tmpDirs: [/tmp]
    env:
      - {name: DATABASE_HOST, value: postgres-rw.postgres.svc.cluster.local}
      - {name: DATABASE_PORT, value: "5432"}
      - {name: DATABASE_NAME, value: hl_invest}
      - {name: LOG_LEVEL, value: INFO}
      - {name: EDGAR_MODE, value: live}
  secrets:
    sec: {vaultPath: apps/hl-invest/worker, rolloutRestart: false, keys: {sec_user_agent: SEC_USER_AGENT}}
  dependencies:
    postgres: {…as in 001…}
```

CronJob names: `hl-invest-worker-<name>`, label `hl-invest/job: <name>`; args `["run", "<name>"]`.
Chart version 0.3.0 → 0.4.0. `values.schema.json` is updated (`worker.jobs` required; the old
`worker.schedule`/`job`/`activeDeadlineSeconds` removed) and `scripts/validate.sh` passes.

**Deviation from the plan (2026-12-12):** the plan named the shared block `workerDefaults:` and the
list `workers:`. hl-helm's `scripts/bump-image.py`, which every service's release workflow calls
with its `homelab.yaml` service name, pins `<service>.workload.image` and requires a top-level
`<service>:` block and `templates/<service>.yaml`. Keeping `worker:` leaves that script, the
worker's `homelab.yaml` and its release workflow unchanged; one bump still updates all three
CronJobs (checked on a scratch copy).

## Vault

| Path | Key | Env | Value |
|---|---|---|---|
| `kv/apps/hl-invest/worker` | `sec_user_agent` | `SEC_USER_AGENT` | `"HL Invest <operator contact email>"` (operator sets it once; never committed) |

## Changing a schedule

The time of day changes in values only. Changing the **interval** (weekly → daily) also needs a
backend migration updating `jobs.stale_after` (2 × interval), as in 001.

## Rollout order

1. Backend (migrations V3–V5 and `R__fact_definitions.sql` run at startup; new endpoints).
2. Worker image (new jobs; heartbeat unchanged).
3. hl-helm PR: `workers:` list, Vault secret reference. The secret must exist in Vault first.
4. Frontend (new pages).

The first `universe-refresh` can be started by hand after step 3 with
`kubectl create job --from=cronjob/hl-invest-worker-universe-refresh …` (operator tooling, as in
001), then `fundamentals-refresh` the same way.
