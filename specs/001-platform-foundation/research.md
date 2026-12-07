# Research: Platform Foundation

**Feature**: `001-platform-foundation` | **Date**: 2026-12-06 | **Plan**: [plan.md](./plan.md)

Each decision resolves an unknown from the plan's Technical Context, or settles a point where the
constitution (v1.1.0), [docs/architecture.md](../../docs/architecture.md) and the skills
(`backend-developer`, `frontend-developer`, `python-backend-developer`, `homelab:*`) disagree.
Where they conflict, the constitution wins and the reason is recorded.

**Reuse.** The sister project hl-budget built, deployed and ran the same frontend + backend + Auth0
skeleton on the same homelab (`../hl-budget-spec/specs/001-platform-foundation/research.md`,
R-001 … R-016, implemented 2026-10-26). Decisions R-003 … R-012 below adopt those proven answers,
renamed for this app; they are restated briefly and only differences are argued. R-013 … R-020 are
new: the worker, job runs and the Data status page.

---

## R-001: Repositories, application, names and hostname

- **Decision**: Three GitHub repositories under `valyalkin`, one service each:

  | Repo | Chart service block | Image | In-cluster name |
  |---|---|---|---|
  | `hl-invest-backend` | `backend` | `ghcr.io/valyalkin/hl-invest-backend` | `hl-invest-backend` |
  | `hl-invest-frontend` | `frontend` | `ghcr.io/valyalkin/hl-invest-frontend` | `hl-invest-frontend` |
  | `hl-invest-worker` | `worker` | `ghcr.io/valyalkin/hl-invest-worker` | `hl-invest-worker` (CronJob) |

  One homelab application `hl-invest` (`hl-helm/charts/apps/hl-invest`, namespace `hl-invest`,
  Postgres database `hl_invest` — no hyphen allowed — with credentials at `kv/apps/hl-invest/postgres`). Hostname `invest.<domain>`, set in chart values only.
  Each repo has a main clone in `~/Documents/Projects/<repo>` and a git worktree on branch
  `001-platform-foundation` at `hl-investment-opportunity-spec/<repo>/`, ignored by this repo's
  `.gitignore` and re-included in `.ignore` for search, as in hl-budget.
- **Rationale**: Constitution IV and the homelab model (one service = one repo = one image = one
  values block). One application keeps the frontend and backend on one host (hl-helm forbids a
  host shared across charts) and the worker in the same namespace as the database secret. These
  are the defaults proposed in architecture §1/§9 and accepted in the spec's Assumptions.
- **Prerequisite**: this spec repository is not yet a git repository. `git init` it (and add the
  `.gitignore` above) before the worktrees are created, so the feature branch exists here too.
- **Alternatives considered**: a monorepo — rejected by Constitution IV and `homelab.yaml`.
  A separate application for the worker — it would need its own copy of the database secret and
  namespace, for nothing gained.

## R-002: Profile operation

- **Decision**: `PUT /api/v1/users/me`, no body; `201` + `Location` when this call created the
  record, `200` otherwise; body `UserProfile` now including `baseCurrency`
  ([contracts/openapi.yaml](./contracts/openapi.yaml)).
- **Rationale**: As hl-budget R-002: the call must create and refresh the record (FR-019, FR-020),
  and `GET` must never change state (Principle IX). `PUT` is the idempotent "make my record match
  my verified identity".
- **Base currency**: stored on the user, default `USD`, allowed `USD | CAD` (FR-022, decided by the
  user 2026-12-06). The `PUT` never changes it: refresh touches only name, email, avatar and
  `lastSeenAt`. Changing it is a later feature (a `PATCH` on the same resource; backward
  compatible).

## R-003: Profile claims

- **Decision**: An Auth0 Post-Login Action adds namespaced claims `https://hl-invest/name`,
  `/email`, `/picture` to the access token for the HL Invest API audience. Namespace is config
  (`invest.auth.claims-namespace`, env `INVEST_AUTH_CLAIMSNAMESPACE`). Source kept in `hl-invest-backend/auth0/`.
- **Rationale**: Unchanged from hl-budget R-003 (identity only from the signed token, FR-015).

## R-004: Exactly one user record under concurrency (FR-021, SC-002)

- **Decision**: Unique `users.auth0_subject` + one `INSERT … ON CONFLICT … DO UPDATE … RETURNING
  *, (xmax = 0) AS inserted`. Test: N parallel `PUT`s → one row, one 201.

## R-005: Token validation (FR-015-style rules, SC-003)

- **Decision**: Spring Security resource server, `NimbusJwtDecoder.withJwkSetUri`, issuer +
  timestamps + explicit audience validator; problem+json 401s; no scopes in this feature (any
  valid token for the audience, FR-012). Applies to every `/api/v1/**` operation, including the
  job-status ones (FR-027: system data still requires sign-in).

## R-006: Path layout behind the shared host

- **Decision**: Controllers map `/api/v1/...`; OpenAPI at `/api/v3/api-docs`, **behind a valid
  token** like every non-health endpoint (Constitution V), and disabled on the cluster by env.
  Swagger UI is off everywhere (`springdoc.swagger-ui.enabled: false`): a browser cannot send
  the bearer token to load it, and the contract is read from the exported `contracts/api.yaml`.
  Spring's internal error dispatch is permitted, a direct request to `/error` is not. Health at
  `/healthz` `/readyz` on the main port, not exposed through the ingress. No servlet context path.

## R-007: Database wiring and Postgres version

- **Decision — backend**: no `spring.datasource` block; the chart maps the Vault Postgres keys to
  `SPRING_DATASOURCE_USERNAME/PASSWORD` and sets `SPRING_DATASOURCE_URL` to
  `jdbc:postgresql://postgres-rw.postgres.svc.cluster.local:5432/hl_invest`.
- **Decision — worker**: the skill's `config/database.py` settings (own env prefix); the chart maps
  the same Vault keys to the worker's user/password variables and sets host, port and database
  name explicitly. Driver `asyncpg`.
- **Version**: the platform runs CloudNativePG `postgresql:17.7`. `compose.yaml` and every
  Testcontainers Postgres in both backend and worker pin `postgres:17.7-alpine` (the skills'
  examples use 18; tests run on the production version).
- **One role**: both services use the app's single platform role. The worker's "never writes user
  data" rule (Constitution IV) is enforced by code layout and tests (R-016), not by grants; a
  separate least-privilege role is a platform follow-up if a later feature justifies it.

## R-008: Health and readiness

- **Decision**: Backend: Actuator liveness/readiness groups on additional paths `/healthz`,
  `/readyz`; readiness includes `db`; Hikari connection timeout 2 s. Frontend: route handlers
  returning `200 {"status":"UP"}`; readiness does not call the backend. Worker: **no HTTP port and
  no probes** (R-015).

## R-009: Frontend auth, session and sign-out

- **Decision**: `@auth0/nextjs-auth0` v4: audience + `offline_access`; rolling session 7 d
  inactivity / 30 d absolute (FR-015); stateless encrypted HttpOnly cookie; SDK routes at
  `/auth/*` (outside `/api`); `onCallback` sends errors to `/?signin=failed` and only same-origin
  relative `returnTo` paths through, else `/home`; `/auth/logout` ends the Auth0 session.
  Auth0 tenant: database connection with sign-ups disabled + Google; refresh-token lifetimes
  aligned with the cookie. The Google-session limit after sign-out is documented, not a defect.

## R-010: Route protection and page model

- **Decision**: `proxy.ts` gates `PROTECTED_PREFIXES = ['/home', '/data-status']` and adds
  `Cache-Control: private, no-store` to them. Pages: `/` (public landing; offers "Open the app"
  when signed in), `/home` (profile), `/data-status` (job status), global not-found. Each protected
  segment has `loading.tsx` and an `error.tsx` "Something went wrong / Try again" boundary. A
  shared protected layout renders the navigation (Home, Data status) and "Sign out" (FR-009).
  A 401 from the backend redirects to `/auth/login?returnTo=<current path>`. `apiFetch` uses
  `AbortSignal.timeout(API_TIMEOUT_MS)` (default 5000 ms).

## R-011: Frontend → backend address

- **Decision**: `API_BASE_URL=http://hl-invest-backend` in the cluster, `http://localhost:8080`
  locally.

## R-012: TLS and private-only exposure

- **Decision**: As hl-budget R-012/R-013: the certificate for `invest.<domain>` is stored by the
  operator in Vault at `kv/apps/hl-invest/tls` and synced as a `kubernetes.io/tls` secret
  referenced by both ingresses. The host resolves only on home/VPN DNS; no port-forward.
  If the operator reuses a wildcard certificate already issued for the hl-budget domain, the same
  Vault value can be written to the new path.

---

## R-013: Worker shape — a scheduled CLI, not a web service

- **Decision**: The worker is a Python program with one entry point, run as
  `python -m main run <job-name>` (`src/main.py`), started by a Kubernetes CronJob. It follows the
  `python-backend-developer` skill for uv/pyproject, the `src/` layered layout, pydantic and
  pydantic-settings, async SQLAlchemy 2 + asyncpg, the error tree, the image and `make check`, and
  leaves out the skill's HTTP layer and Alembic (Constitution v1.1.0, Technology constraints).
  Concretely, against the skill's example:

  | Skill element | Worker |
  |---|---|
  | `controller/` (FastAPI routers, `security.py`, `openapi.py`, health controller) | Replaced by `runner/`: argument parsing, job registry, signal handling, the composition root (`runner/dependencies.py`), exit codes |
  | `error/` handlers, problem builder, request id | Kept: exception tree (`BusinessException`/`SystemException`). Dropped: everything that turns an exception into an HTTP response. A run's failure reason is built from the exception's safe message |
  | `migrations/`, `alembic.ini`, `make migrate` | Dropped. Schema comes from the backend's Flyway migrations (R-016) |
  | `config/auth.py`, PyJWT, uvicorn, FastAPI | Dropped |
  | `config/`, `model/domain/`, `service/`, `repository/`, `tests/` layers, coverage gate script | Kept as the skill prescribes |

- **Rationale**: Constitution IV says the worker has no HTTP API; Constitution VII says it runs as
  a CronJob and exits non-zero on failure. A CLI is the smallest thing that satisfies both and that
  later jobs (fundamentals, prices, scoring) plug into as `run <job-name>`.
- **Alternatives considered**: a long-running FastAPI service with an internal scheduler — adds an
  HTTP surface, a scheduler and a pod that is always on (Principle VIII). Rejected. One image per
  job — more repos and pipelines for no benefit; the job name is an argument. Rejected.
- **Python version**: 3.15 (the skill's default image `python:3.15-slim-trixie`), which satisfies
  the constitution's 3.12+.

## R-014: Job registry and thresholds

- **Decision**: A `jobs` reference table, created and seeded **by the backend's Flyway
  migration**, holds one row per job: `id` (UUID, the API's identifier, Constitution IX), `name`
  (`heartbeat`, the worker's key), `display_name`, `stale_after`
  (`48 hours`), `max_duration` (`1 hour`), `registered_at`. `job_runs.job_name` references it.
  The worker refuses to run a job name that has no row. The CronJob schedule itself is chart
  configuration (`0 6 * * *`, `timeZone: Etc/UTC`); `stale_after` is kept at 2 × that interval by
  convention and changed by a new migration if the schedule changes.
- **Rationale**: The backend needs the thresholds to say "stale" (FR-028) and needs to know which
  jobs exist to say "no runs yet" (FR-029) before the worker ever ran; `registered_at` gives the
  "stale since first deployed" clock the spec's edge case asks for. Putting them in a migrated
  table keeps one versioned source both services read, and the worker writes no DDL and no
  reference data (Constitution IV).
- **Alternatives considered**: thresholds as backend environment variables — the backend would
  have no "registered at" time and the list of jobs would live in two places. Rejected. The worker
  upserting its own job definitions — makes the worker the writer of configuration the backend
  interprets, and "no runs yet" would be impossible before the first run. Rejected.

## R-015: CronJob, overlap prevention and interruption

- **Decision**:
  - Chart template `templates/worker.yaml`: a CronJob built with `hl-common.build` +
    `hl-common.podSpec` (chart-recipes §8), `concurrencyPolicy: Forbid`, `startingDeadlineSeconds:
    600`, `successfulJobsHistoryLimit: 3`, `failedJobsHistoryLimit: 3`; job `backoffLimit: 0`,
    `activeDeadlineSeconds: 3600` (= `max_duration`), `restartPolicy: Never`,
    `terminationGracePeriodSeconds: 30`. No ports; probes overridden with `exec: ["true"]` as the
    recipe requires. Memory limit 256Mi.
  - Inside the worker, a **Postgres session advisory lock** per job name
    (`pg_try_advisory_lock(hashtextextended('job:' || name, 0))`) is taken before the run row is
    written and held for the whole run. If it is not acquired, the worker logs
    `skipped: heartbeat already running`, writes nothing and exits 0.
  - While holding the lock, the worker first marks any older `RUNNING` row of the same job as
    `FAILED` with reason "Interrupted before finishing" — with the lock held, such a row can only
    be an orphan of a killed run.
  - SIGTERM/SIGINT cancel the run's task; the worker records `FAILED` ("Stopped by the platform")
    and exits within the 30 s grace period.
  - The backend, when reading, reports a `RUNNING` row older than `max_duration` as `TIMED_OUT`
    (derived; the backend never writes `job_runs`).
- **Rationale**: `Forbid` stops the scheduler from overlapping runs, but an operator's
  `kubectl create job --from=cronjob/...` bypasses it (US6-AS6); the advisory lock covers both and
  is released automatically if the process dies. Three layers (lock, orphan sweep, read-time
  timeout) guarantee a run never shows "running" forever (spec edge case, SC-006).
  `backoffLimit: 0` keeps one attempt per scheduled time; a retry would be a new run row anyway.
- **Alternatives considered**: a partial unique index on `RUNNING` rows — a crashed run would block
  the job until someone edits the database. Rejected. `restartPolicy: OnFailure` (the recipe's
  example) — retries silently inside one Job and hides failures. Rejected.

## R-016: Worker tests against the real schema

- **Decision**: The worker repo carries a copy of the backend's migrations in
  `schema/migrations/*.sql`, refreshed by `make sync-schema` (copies from
  `../hl-invest-backend/src/main/resources/db/migration`). Integration tests start Testcontainers
  `postgres:17.7-alpine` and apply that folder with the `flyway/flyway` container (pinned) before
  the session. CI in the worker repo fails if `schema/migrations` differs from the backend's
  `main` (a checkout of `hl-invest-backend` at `main`, then `diff -r`).
- **Rationale**: Constitution VI (v1.1.0): worker integration tests run against the schema built
  by the backend's Flyway migrations, never a hand-written copy or SQLite. Copying the SQL files is
  the same pattern the frontend uses for `contracts/api.yaml`, and the CI diff catches drift.
- **Data-ownership test**: an integration test asserts the worker's repository layer only
  references `job_runs` (and reads `jobs`), as a guard for "never writes user data".
- **Alternatives considered**: running the backend image to migrate — pulls a JVM into Python
  tests and couples them to a built image. Rejected. Hand-written `CREATE TABLE` fixtures —
  forbidden by the constitution.

## R-017: Worker version, logs and exit codes

- **Decision**: Version: env `WORKER_VERSION`, set by the chart template from the image tag
  (`<run_number>-<sha7>`), recorded on each run; `dev` locally. Logs: JSON lines to stdout, one
  final summary line per run: `{"event":"job_run_finished","job":"heartbeat","outcome":
  "SUCCEEDED","fetched":0,"rejected":0,"written":0,"durationMs":…,"runId":"…"}`. Exit codes:
  `0` succeeded or skipped (already running), `1` the run failed, `2` invalid configuration or
  unknown job (named in the message, FR-032), `143` after SIGTERM.
- **Rationale**: FR-025/FR-032 and Constitution VII (summary log; non-zero on failure). The image
  tag is already pinned by the release workflow, so no build argument is needed.

## R-018: Data status API

- **Decision**: Two read operations, both authenticated:
  - `GET /api/v1/jobs?page=0&size=20` → `JobStatusPage` with `items[]` (`id`, `name`, `displayName`,
    `staleAfter`, `stale`, `latestRun`, `lastSuccessfulRun`) and pagination metadata (`size` cap 50).
  - `GET /api/v1/jobs/{jobId}/runs?page=0&size=20` → `JobRunPage`, newest first, `size` cap 20
    (FR-027); unknown id → 404 problem, malformed id → 400. The path uses the job's UUID, not its
    name, because Principle IX makes identifiers opaque UUIDs.
  - `JobRun`: `id` (UUID), `status` (`RUNNING | SUCCEEDED | FAILED | TIMED_OUT`), `startedAt`,
    `finishedAt` (nullable), `durationMs` (nullable), `counts {fetched, rejected, written}`,
    `failureReason` (nullable), `workerVersion`.
  - `stale` = no `SUCCEEDED` run with `finishedAt` within `staleAfter` of now, measured from
    `registeredAt` when there has never been a success.
- **Rationale**: Principle IX: plural resources, one level of nesting, paginated collections,
  ISO-8601 UTC times, `UPPER_SNAKE_CASE` enums, job name as a stable string key. The page needs one
  call (`/jobs` carries latest and last-success) plus one per job for history.
  Status is computed in the backend from stored rows (thresholds, `TIMED_OUT`); this is
  operational bookkeeping, not a financial calculation, so the architecture rule "all financial
  calculations live in the worker" does not apply.
- **Contract compatibility**: new API, `v1`.

## R-019: Times on the Data status page

- **Decision**: The backend returns UTC ISO timestamps; a small client component `<LocalTime>`
  formats them with `Intl.DateTimeFormat` in the browser's time zone and appends the zone name
  (e.g. "6 Dec 2026, 01:00 EST"). The server render shows the UTC value with "UTC" until hydration.
  Durations are shown as "4 s" / "1 min 12 s".
- **Rationale**: FR-029 asks for the viewer's local time zone; a server component cannot know it,
  and a cookie-based zone adds state for no gain.

## R-020: Testing strategy per success criterion

| Criterion | Where it is proven |
|---|---|
| SC-001, SC-007 | Playwright `sign-in.spec.ts`, `data-status.spec.ts` on a local stack with an Auth0 test-tenant user; timings measured on the deployed app in quickstart |
| SC-002 | Backend `UserProvisioningIT` (parallel PUTs, one row) |
| SC-003 | Backend `SecurityIT` (every rejection path on `/users/me`, `/jobs`, `/jobs/{jobId}/runs`; no row created); Playwright `protected-routes.spec.ts` for `/home` and `/data-status` |
| SC-004 | `homelab:hl-deploy-status` after each hl-helm merge; quickstart deploy checks |
| SC-005 | Quickstart: a 7-day observation after deploy (CronJob history + Data status page) |
| SC-006 | Worker integration tests (database down → exit 1; forced error → `FAILED` row; SIGTERM → `FAILED` row; orphan sweep; lock held → skip); backend `JobStatusIT` (timed-out derivation, stale with and without runs); Playwright `data-status.spec.ts` (failed, stale, running, no-runs states via seeded rows) |
| SC-008 | Playwright `failures.spec.ts` |
| SC-009 | Backend `ReadinessIT` |
| SC-010 | Quickstart local section on a clean checkout; gitleaks in CI on all three repos |

Gates: backend `./gradlew check`; frontend `pnpm typecheck && pnpm lint && pnpm test` (+ build and
Playwright in CI); worker `make check`.
