# Contract: deployment changes in 002

**Feature**: `002-us-universe-fundamentals`. Extends
[001 deployment.md](../../001-platform-foundation/contracts/deployment.md). Frontend and backend
deployments are unchanged except for new image tags. Research: R-119.

## hl-helm `charts/apps/hl-invest`: one CronJob per worker job

`values.yaml` replaces the single `worker:` block with a `workers:` list; `templates/worker.yaml`
ranges over it, rendering one CronJob each with 001's settings (`concurrencyPolicy: Forbid`,
`startingDeadlineSeconds: 600`, history limits 3/3, `backoffLimit: 0`, `restartPolicy: Never`,
`terminationGracePeriodSeconds: 30`). The image, env and secrets are shared (`workerDefaults:`).

```yaml
workerDefaults:
  workload:
    image: {name: hl-invest-worker, tag: "<run>-<sha7>", digest: "sha256:<…>"}
    tmpDirs: [/tmp]
    env:
      - {name: DATABASE_HOST, value: postgres-rw.postgres.svc.cluster.local}
      - {name: DATABASE_PORT, value: "5432"}
      - {name: DATABASE_NAME, value: hl_invest}
      - {name: EDGAR_MODE, value: live}
    secrets:
      - {vaultPath: apps/hl-invest/worker, keys: {sec_user_agent: SEC_USER_AGENT}}
  dependencies:
    postgres: {…as in 001…}

workers:
  - name: heartbeat
    schedule: "0 6 * * *"
    activeDeadlineSeconds: 3600
    resources: {limits: {memory: 256Mi}}
  - name: universe-refresh
    schedule: "0 2 * * 0"            # Sunday 02:00 UTC
    activeDeadlineSeconds: 3600      # = jobs.max_duration
    resources: {limits: {memory: 512Mi}}
  - name: fundamentals-refresh
    schedule: "0 4 * * 0"            # Sunday 04:00 UTC, after the universe refresh
    activeDeadlineSeconds: 3600
    resources: {limits: {memory: 768Mi}}
```

CronJob names: `hl-invest-worker-<name>`; args `["run", "<name>"]`. `values.schema.json` and
`ci/default-values.yaml` are updated; render with `helm template` and check three CronJobs.
The release workflow's image-tag bump in hl-helm updates `workerDefaults.workload.image` once for
all three (the onboarding workflow's `yq` path changes from `.worker.workload.image` to
`.workerDefaults.workload.image`).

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
