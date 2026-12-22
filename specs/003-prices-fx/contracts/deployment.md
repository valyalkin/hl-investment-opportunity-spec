# Contract: deployment changes in 003

**Feature**: `003-prices-fx`. Extends [002 deployment.md](../../002-us-universe-fundamentals/contracts/deployment.md).
Research: R-203, R-220, R-222.

## hl-helm `charts/apps/hl-invest`

`worker.jobs` gains two entries, and two existing entries change:

```yaml
worker:
  jobs:
    - {name: heartbeat,            schedule: "0 6 * * *",    activeDeadlineSeconds: 3600, resources: {limits: {memory: 256Mi}}}
    - {name: universe-refresh,     schedule: "0 2 * * 0",    activeDeadlineSeconds: 3600, resources: {limits: {memory: 512Mi}}}
    - {name: fundamentals-refresh, schedule: "0 4 * * 0",    activeDeadlineSeconds: 7200, resources: {limits: {memory: 768Mi}}}   # was 3600: first class-facts load
    - {name: prices-daily,         schedule: "30 1 * * 2-6", activeDeadlineSeconds: 7200, resources: {limits: {memory: 768Mi}}}   # new: Tue–Sat 01:30 UTC = after Mon–Fri closes; confirmed in the first week (T118), move later if bulk is not ready
    - {name: fx-daily,             schedule: "0 17 * * 1-5", activeDeadlineSeconds: 900,  resources: {limits: {memory: 256Mi}}}   # new: after the ECB fixing
  workload:
    env:
      - {name: EDGAR_MODE,  value: live}
      - {name: EODHD_MODE,  value: live}
      - {name: FX_MODE,     value: live}
      - {name: EODHD_DAILY_CALL_BUDGET, value: "9000"}
  secrets:
    sec:   {vaultPath: apps/hl-invest/worker, rolloutRestart: false, keys: {sec_user_agent: SEC_USER_AGENT, eodhd_api_token: EODHD_API_TOKEN}}
```

`jobs.max_duration` for `fundamentals-refresh` changes from 1 hour to 2 hours in `V8` (it must
equal `activeDeadlineSeconds`, 001 rule). Chart version 0.4.x → 0.5.0; `values.schema.json`
unchanged in shape; `scripts/validate.sh` passes.

Egress: the worker already reaches `data.sec.gov` and `www.sec.gov`; add `eodhd.com` and
`api.frankfurter.dev` (443) if the namespace has an egress policy.

## Vault

| Path | Key | Env | Value |
|---|---|---|---|
| `kv/apps/hl-invest/worker` | `eodhd_api_token` | `EODHD_API_TOKEN` | The operator's EODHD key (10,000 calls/day plan); set once, never committed |

## Storage check (before the first live `prices-daily`)

The first load adds ~2.5 GB (R-203). Check the CloudNativePG cluster's volume (size and free
space) with `homelab:hl-deploy-status`. Continue only with ≥ 5 GB free. Otherwise move
`history_start` (rule-version bump) before the first run.

## Rollout order

1. Backend: `V6`–`V8` and the edited `R__fact_definitions.sql` run at startup; new endpoints.
   Old frontend keeps working (additive contract).
2. Worker image: the new jobs exist but have no CronJob yet; `universe-refresh` runs 2.0.0 rules
   but falls back to 002's rules per company until measures exist (R-214).
3. Vault key, then the hl-helm PR (two CronJobs, env, secret key, deadline).
4. First runs by hand, in this order (analysis I1):
   1. `fx-daily`;
   2. `universe-refresh` (2.0.0: adds every common class as a listing; size falls back to
      public float per company because no market data exists yet);
   3. `fundamentals-refresh` (reads per-class share counts for the multi-class companies);
   4. `prices-daily`, repeated on following days until `historyLoading = 0` (expect one or two
      days).

   Company market measures are computed only after a company's class counts exist, so no
   history is stored as partial.
5. Frontend (new columns, price section, settings, Data status sections).
6. Next Sunday's `universe-refresh` is the first full run under 2.0.0. Review its change list
   (SC-006) before treating the universe as final.
