# Validation results: Platform Foundation

Recorded for T122 (deployed app), T129 (quickstart on a clean checkout) and T133 (all gates).
Date: 2026-12-09. Auth0: the dev tenant `hl-invest.ca.auth0.com` (see T121).

## T122: deployed app (quickstart §6)

Deployed from hl-helm `8033a32`. Images:

| Service | Image |
|---|---|
| backend | `hl-invest-backend:2-05c4332` |
| frontend | `hl-invest-frontend:2-df2a1d0` |
| worker | `hl-invest-worker:2-59bd7ee` |

| Check | Result |
|---|---|
| Argo CD `hl-invest` | Synced / Healthy |
| Pods | Backend and frontend Ready. Backend uses 311Mi of 512Mi; frontend 42Mi of 256Mi |
| CronJob `hl-invest-worker` | `0 6 * * *` Etc/UTC, `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 600`, `backoffLimit: 0`, `activeDeadlineSeconds: 3600` |
| Secrets | All three VaultStaticSecrets Ready: backend Postgres, frontend Auth0, worker Postgres |
| HTTPS `invest.valyalkin.com` | Let's Encrypt `*.valyalkin.com`, trusted, valid until 2027-01-29. Plain HTTP gets a 301 to HTTPS. HSTS, CSP and `X-Frame-Options: DENY` present |
| DNS | Resolves to the private `10.0.0.100`, also from public resolvers, so it can't be reached from outside. **Mobile data with VPN off: not checked yet (owner)** |
| Manual job (`create job --from=cronjob/…`) | Completed in 9 s, exit 0. One `SUCCEEDED` row, `worker_version` `2-59bd7ee` |
| Two overlapping jobs | The first had `HEARTBEAT_DELAY_SECONDS=45` (test only). The second logged `job_run_skipped` "already running" and exited 0. One new row, `SUCCEEDED`. Test jobs deleted |
| Database unreachable (SC-009) | Not Ready **16 s** after cut-off; the API answered 503 and the landing page stayed 200. Ready again **4 s** after restore, with 0 restarts |
| Journeys on the deployed app (Playwright, `APP_BASE_URL=https://invest.valyalkin.com`) | 14 passed, 2 skipped (the backend-down cases need a second server) |
| Sign-in → Home (SC-001, SC-007) | Whole journey, including the Auth0 round trip: **2.5 s** |

How the database was cut off: Postgres is shared with hl-budget, so it wasn't stopped. Instead, a
temporary NetworkPolicy blocked egress from the backend pod to Postgres, and the backend's open
`hl_invest` sessions were ended with `pg_terminate_backend`. A NetworkPolicy alone doesn't cut
connections that are already open in the pool. The policy was removed afterwards.

Found while deploying:
- **Vault was sealed** after the node restarted on 2026-11-25, so no secret could sync.
  `bootstrap/vault-init.sh` failed with "message authentication failed" because `KUBECONFIG`
  wasn't set and kubectl used the local k3d test cluster. Fixed by running the command with
  `KUBECONFIG=~/.kube/homelab.yaml`.
- **Secret syncs stayed failed after the unseal.** VSO retries a failed sync only on
  `refreshAfter` (1 h), so syncs that failed while Vault was sealed stayed failed.
  `install.sh --only postgres` waits on them. Restarting the VSO controller re-synced all 9 at once.
- **hl-helm conventions:** apps use `<name>.valyalkin.com` with the shared wildcard certificate.
  The contract's per-app TLS secret is dropped.
- **Worker CronJob:** the generic chart schema allows only the standard service keys, so the chart
  has an explicit `worker` entry for `schedule`, `timeZone`, `job` and `activeDeadlineSeconds`.
  `hl-common.podSpec` requires a declared port, so the worker declares `unused: 8080`, with no
  Service.

## T129: quickstart §2 and §4 on a clean checkout

Fresh `git clone` of each repo's `main`: backend `05c4332`, worker `59bd7ee`, frontend `df2a1d0`.
The only additions were copies of the local `.env.local` / `.env.e2e` files, which aren't in Git.

| Step | Result |
|---|---|
| Backend `bootRun` (local profile) | Compose started Postgres 17.7; Flyway applied V1 and V2; `/readyz` UP |
| Contract | `OpenApiExportIT` regenerated `contracts/api.yaml` with no diff |
| Worker `make sync-schema` | No diff |
| Worker `make run JOB=heartbeat` | `SUCCEEDED`, exit 0 |
| Frontend `pnpm generate:api` | No diff in `app/lib/api-schema.d.ts` |
| Missing setting | Worker without `DATABASE_HOST`: exit 2, names it. Frontend without `AUTH0_SECRET`: refuses to start, names it. Backend: `InvestPropertiesTest` |
| §4 Overlap | Second run `job_run_skipped`, exit 0; one `RUNNING` row |
| §4 Stop mid-run (SIGINT) | Exit 143 within 1 s; row `FAILED` "Stopped by the platform" |
| §4 Database down | Worker: exit 1 "database unavailable", no row. Backend `/readyz` 503 |
| §4 Orphan | `kill -9` of the worker process left `RUNNING`. The next run marked it `FAILED` "Interrupted before finishing" and recorded `SUCCEEDED` |
| §4 Stale, Timed out | Covered by `e2e/data-status.spec.ts` (passed) |

Gaps found and fixed:
- **Quickstart §2 backend step:** it said `.env` and a plain `bootRun`. It needs `.env.local` and
  the `local` profile, as the backend README already said.
- **Worker README** ([hl-invest-worker#3](https://github.com/valyalkin/hl-invest-worker/pull/3)):
  - the same `bootRun` gap;
  - how to find the compose Postgres's random port and dev credentials;
  - the compose data is tmpfs, so a Postgres restart needs a backend restart;
  - `kill -9` on `make run` or `uv run` leaves the Python child alive.

  The quickstart's §2 worker step and §4 Database down and Orphan rows now say the same.

## T133: all gates

| Repo | Gate (fresh clone) | CI on `main` |
|---|---|---|
| backend | `./gradlew check` without the build cache: 177 tests, 0 failures; ktlint, detekt, `koverVerify` pass | ci (check, gitleaks) and release green |
| worker | `make check`: ruff, mypy strict, 56 tests, 98% coverage, every package over its floor | ci (check, schema-drift, gitleaks) and release green |
| frontend | typecheck, lint, 148 unit tests, `pnpm build`; `pnpm e2e` 21 passed, 2 skipped | ci (check, gitleaks) and release green; **CI `e2e` skipped until its repository secrets and `E2E_ENABLED` are set** |

A local note, not a repo issue: with Docker Desktop's per-user socket in `DOCKER_HOST`,
Testcontainers also needs `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/var/run/docker.sock`.

## T134: closing

Journeys on the deployed app: see T122 (14 passed, 2 skipped). On 2026-12-09 the owner declared
the feature done. The seven-day observation of the 06:00 UTC run (quickstart §7, SC-005) starts
on 2026-12-10 and continues after merge.
