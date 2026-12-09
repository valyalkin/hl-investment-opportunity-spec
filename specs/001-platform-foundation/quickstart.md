# Quickstart: Platform Foundation

**Feature**: `001-platform-foundation` | Validation guide: proves the feature works end to end.
Details live in [contracts/](./contracts/) and [data-model.md](./data-model.md); this page only
says what to run and what you should see.

## 0. Prerequisites

- Docker, JDK 21, Node 22 + pnpm, Python 3.15 + `uv`, `make`, `kubectl` (cluster context), `gh`.
- This spec repo initialised as git; worktrees of `hl-invest-backend`, `hl-invest-frontend`,
  `hl-invest-worker` on branch `001-platform-foundation` inside it (research R-001).
- An Auth0 **development** tenant (step 1) and a test user.

## 1. Auth0 (operator, once per tenant)

1. API: identifier = your audience (e.g. `https://api.hl-invest.example`), RS256.
2. Regular Web Application: callback `<APP_BASE_URL>/auth/callback`, logout URL
   `<APP_BASE_URL>`, web origin `<APP_BASE_URL>`; refresh-token rotation on, absolute 30 days,
   inactivity 7 days.
3. Database connection with **sign-ups disabled**, Google social connection; create your user.
4. Post-Login Action from `hl-invest-backend/auth0/post-login-profile-claims.js`, namespace
   `https://hl-invest/`, deployed and added to the Login flow.

**Expect**: the hosted login page offers email/password and Google, and no "Sign up" link.

## 2. Run locally

| Step | Command (in the repo) | Expect |
|---|---|---|
| Backend | `cp .env.example .env.local` (fill Auth0 values), `./gradlew bootRun --args='--spring.profiles.active=local'` | Postgres 17.7 starts via compose; Flyway applies V1, V2; `curl localhost:8080/readyz` → `{"status":"UP"}` |
| Contract | `./gradlew test --tests '*OpenApiExportIT'` | `contracts/api.yaml` written; matches [contracts/openapi.yaml](./contracts/openapi.yaml) in shape |
| Worker schema | `make sync-schema` | `schema/migrations/` equals the backend's migrations |
| Worker | `cp .env.example .env`; set `DATABASE_PORT` from `docker compose --project-directory ../hl-invest-backend port postgres 5432` and `DATABASE_USERNAME`/`DATABASE_PASSWORD` to `hl_invest`; `make run JOB=heartbeat` | Log line `job_run_finished … "outcome":"SUCCEEDED"`; exit code 0 |
| Frontend | `cp .env.example .env.local`, copy `contracts/api.yaml` from the backend, `pnpm generate:api`, `pnpm dev` | `http://localhost:3000` shows the landing page |

Journey: Sign in → `/home` shows your name, email, avatar and **Base currency: USD** → **Data
status** shows Heartbeat **Succeeded**, finish time in your time zone, counts 0/0/0, and the run in
"Recent runs".

Missing setting check: unset `INVEST_AUTH_AUDIENCE` (backend), `AUTH0_SECRET` (frontend) and
`DATABASE_HOST` (worker) one at a time → each fails at start naming the variable; worker exits 2.

## 3. Gates (each repo, must be green)

| Repo | Command |
|---|---|
| backend | `./gradlew check` |
| frontend | `pnpm typecheck && pnpm lint && pnpm test` (CI also: `pnpm build`, Playwright) |
| worker | `make check` |

## 4. Worker behaviour checks (local)

| Scenario | How | Expect on Data status |
|---|---|---|
| Overlap | Start `make run JOB=heartbeat` with a debug delay (`HEARTBEAT_DELAY_SECONDS=60`, dev-only setting), start a second one | Second logs `job_run_skipped`, exits 0; one **Running** row |
| Stop mid-run | Ctrl-C the delayed run | Exit within 30 s; run **Failed**, "Stopped by the platform" |
| Database down | `docker compose stop postgres`, run the worker | Exit 1, no row; backend `/readyz` → 503; page shows "Something went wrong". Locally the compose Postgres is tmpfs on a random port: after `start`, restart the backend and update the worker's `DATABASE_PORT` |
| Orphan | `kill -9` the `python -m main` process of a delayed run (not the `make`/`uv run` wrapper), then run again | Old row **Failed** "Interrupted before finishing"; new row **Succeeded** |
| Stale | `UPDATE job_runs SET finished_at = now() - interval '3 days', started_at = now() - interval '3 days'` | **Stale** badge; last success shown |
| Timed out | Insert a `RUNNING` row started 2 hours ago (with the lock free) | Shown **Timed out**, not Running |

## 5. Containers (`homelab:hl-containerize`)

Each image runs with `--read-only --tmpfs /tmp --user 10001:10001 --cap-drop ALL
--security-opt no-new-privileges`. Backend and frontend answer `/healthz` and `/readyz`;
`docker stop` exits < 10 s. Worker: `… run heartbeat` exits 0 and writes one row (see
[deployment.md](./contracts/deployment.md#hardened-runtime-all-three-images-proven-by-hl-containerize)).

## 6. Deploy (`homelab:hl-onboard-service`, then `homelab:hl-deploy-status`)

1. Operator: Postgres entry `hl_invest` + `KUBECONFIG=~/.kube/homelab.yaml bootstrap/install.sh --only postgres`
   (Vault must be unsealed first); Vault `kv/apps/hl-invest/frontend`. No certificate or DNS step:
   `invest.valyalkin.com` is covered by the shared `*.valyalkin.com` wildcard.
2. Onboard backend, then frontend (same host), then worker (CronJob). Merge each hl-helm PR.
3. `hl-deploy-status`: Argo CD `hl-invest` Synced/Healthy; backend and frontend pods Ready; CronJob
   `hl-invest-worker` present with `concurrencyPolicy: Forbid`.

| Check | Expect |
|---|---|
| `https://invest.valyalkin.com` from home network and VPN | Landing page, trusted certificate; plain HTTP redirected or refused |
| From mobile data, VPN off | Host does not resolve or connect |
| `kubectl -n hl-invest create job hb-manual --from=cronjob/hl-invest-worker` | Job Completed; new **Succeeded** run on Data status within 1 minute |
| Same command twice quickly | Second job completes with `job_run_skipped`; one new run row |
| Scale Postgres away / block it briefly | Backend not Ready within 30 s, Ready again within 30 s of return (SC-009) |
| Sign-in → `/home` | Profile in < 2 s (SC-007); journey < 30 s (SC-001) |

## 7. Seven-day observation (SC-005)

For 7 days after deploy: `kubectl -n hl-invest get jobs` shows one Completed job per day at 06:00
UTC, and Data status lists a **Succeeded** run for each day, never **Stale**.
