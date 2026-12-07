# Implementation Plan: Platform Foundation

**Branch**: `001-platform-foundation` | **Date**: 2026-12-06 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-platform-foundation/spec.md`

## Summary

Deliver the HL Invest skeleton: three services in three repositories, wired to one Postgres
database, Auth0 and the homelab. A Next.js web app (`/`) and a Kotlin/Spring Boot API (`/api`)
share the private hostname `invest.<domain>`. The web app keeps the Auth0 session in an encrypted
HttpOnly cookie and calls the API from the server. The API validates the JWT, upserts one
`users` row per Auth0 `sub` (base currency `USD`, `CAD` allowed later) and serves job status
from `jobs` + `job_runs`. A Python worker, run daily by a Kubernetes CronJob, executes a no-op
`heartbeat` job that records each run (start, finish, outcome, counts, version) under an advisory
lock. The Data status page shows the latest run, the last success, a stale flag and the last 20
runs. The backend owns every table through Flyway; the worker runs no DDL and tests against the
backend's migrations. All three meet the homelab contract and ship through release workflow →
ghcr → hl-helm PR → Argo CD. No investment logic and no data-provider calls.

The frontend and backend halves reuse the design hl-budget proved in production
(`../hl-budget-spec/specs/001-platform-foundation/`); the new parts are the worker, job runs and
the Data status page.

## Technical Context

**Language/Version**: Backend Kotlin 2.3 on Java 21; frontend TypeScript 5.9 (strict) on Node 22;
worker Python 3.15

**Primary Dependencies**: Backend: Spring Boot 4.x (web, security OAuth2 resource server, data-jpa,
validation, actuator, flyway), springdoc-openapi 3.1, PostgreSQL JDBC. Frontend: Next.js 16 (App
Router), React 19, `@auth0/nextjs-auth0` 4.32, Tailwind 4, Zod 4, openapi-typescript 7. Worker:
pydantic 2 + pydantic-settings, SQLAlchemy 2 (asyncio) + asyncpg; no FastAPI, no Alembic
(research R-013)

**Storage**: PostgreSQL 17.7 (platform CloudNativePG), database `hl_invest`; tables `users`,
`jobs`, `job_runs`; schema owned by backend Flyway (`ddl-auto: validate`)

**Testing**: Backend: JUnit 5, MockK, AssertJ, Testcontainers Postgres 17.7, WireMock (JWKS), Kover
80/75 + 75 per package, `./gradlew check`. Frontend: Vitest + RTL + MSW, Playwright against an
Auth0 test tenant, `pnpm typecheck && pnpm lint && pnpm test`. Worker: pytest + pytest-asyncio,
Testcontainers Postgres 17.7 migrated by the `flyway/flyway` container from the backend's
migrations, ruff, `mypy --strict`, coverage 90% line+branch + 80% per package, `make check`

**Target Platform**: Single-node k3s homelab (Traefik TLS ingress, Vault + VSO, CloudNativePG,
Argo CD); images for the node's architecture

**Project Type**: Web application + scheduled worker: three services in three repositories

**Performance Goals**: Home and Data status pages < 2 s on the home network (SC-007); sign-in
journey < 30 s (SC-001); a finished run visible within 1 min (SC-005); readiness flips within 30 s
(SC-009)

**Constraints**: Private network/VPN only; tokens never reach browser JS; session 7 d / 30 d;
hardened containers (UID 10001, read-only root, no capabilities); SIGTERM exit < 30 s; no secrets in
Git, images, Helm values or logs; worker runs never overlap; no paid services

**Scale/Scope**: A handful of users; 1 replica each for web and API; 1 CronJob; 3 API operations;
3 pages + not-found; 3 tables

All unknowns are resolved in [research.md](./research.md) (R-001 … R-020). No
`NEEDS CLARIFICATION` remains.

## Skills that drive the implementation

Every implementation task in `tasks.md` names the skill that owns it; that skill's definition of
done is part of the task's done. Where a skill and the constitution disagree, the constitution
wins.

| Skill | Owns | Used in |
|---|---|---|
| `backend-developer` | Everything in `hl-invest-backend`: package layout, problem+json errors, Auth0 resource server, typed config, Flyway V1/V2, Testcontainers/WireMock tests, `contracts/api.yaml` export, `./gradlew check` | US1, US2, US3 (API), US5, US6 (health), US7 |
| `frontend-developer` | Everything in `hl-invest-frontend`: `app/` layout, `proxy.ts` gating, `app/lib/*`, generated API types, metadata/robots, error/not-found boundaries, Vitest/MSW/Playwright, pnpm gates | US1–US5, US7 |
| `python-backend-developer` | Everything in `hl-invest-worker`: uv/pyproject, `src/` layers, settings, async SQLAlchemy, error tree, image, `make check`. **Minus** the HTTP layer and Alembic (constitution v1.1.0; mapping in research R-013) | US3 (worker), US6, US7 |
| `homelab:hl-containerize` | Each repo's Dockerfile + `.dockerignore` and the hardened-run proof | US6 |
| `homelab:hl-onboard-service` | `homelab.yaml`, release workflow, chart `charts/apps/hl-invest` (backend → frontend → worker CronJob), Postgres entry, onboarding PRs | US6 |
| `homelab:hl-service-config` | Later chart changes (TLS secret, schedule, env) | US6 follow-ups |
| `homelab:hl-deploy-status` | Read-only verification after each hl-helm merge | US6, SC-004 |

Reconciliations recorded in research: health paths vs `/actuator` (R-006, R-008), datasource env
vs homelab keys (R-007), Postgres 17.7 vs the skills' 18 (R-007), the worker's departures from
`python-backend-developer` (R-013, R-016), CronJob `restartPolicy` vs the chart recipe (R-015).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.* Constitution v1.1.0.

| Principle | Requirement | Plan | Status |
|---|---|---|---|
| I. Spec-driven, foundation-first | Backend, frontend, runnable worker skeleton, Auth0 end to end; no scoring/valuation/screening | Exactly that; heartbeat job is a no-op; FR-036 exclusions honoured | PASS |
| II. Decision support, not advice | No orders/brokerage; explainable results; notice on ranking screens; versioned rule sets | Nothing ranks or values yet; landing states "not financial advice"; `rule_set_version` deferred to the first computing feature (data-model) | PASS (n/a this feature) |
| III. Trustworthy, point-in-time data | Source, period, retrieval time; no look-ahead; flag gaps; idempotent ingestion; recorded responses | No market data stored. Job runs record their own outcome honestly: failures and staleness are surfaced, never hidden (R-015, FR-028); no live provider calls | PASS |
| IV. Separate services, contract-first | Three repos; backend owns user data + contract; worker no HTTP API, writes only its tables, no DDL; Flyway sole schema owner; frontend no DB/rules, types generated; RFC 9457 | R-001 three repos; worker is a CLI (R-013); `jobs`/`job_runs` created by backend V2, worker writes only `job_runs` (R-014, R-016 test); frontend `generate:api`; backend error package with `urn:problem:hl-invest:*` | PASS |
| V. Secure by default | Auth0; HttpOnly session; tokens server-side; JWT iss/aud/signature on every request except health; user data scoped to `sub`; secrets via Vault env only; authed routes noindex | R-005 (incl. job endpoints), R-009; profile has no id input; Vault paths in deployment.md, worker DB password via Vault-synced env; `/home`, `/data-status` noindex | PASS |
| VI. Tests and quality gates | Tests ship with code; TS strict; Playwright per flow; Kotlin warnings as errors, Testcontainers, 80/75/75; worker `make check` with 90% + 80% per package, tests on the Flyway-built schema; golden tests for formulas | Test map R-020; worker tests apply backend migrations via Flyway container (R-016); no formulas yet, so no golden tests needed | PASS |
| VII. Homelab-ready operations | Hardened images; `/healthz` `/readyz`; worker CronJob, non-zero exit on failure, `Forbid`, summary log, outcome recorded; web `/` + API `/api`; env-only config; SIGTERM 30 s; Flyway validate; release → ghcr → hl-helm → Argo CD | deployment.md; worker exit codes and summary log (R-017, worker-cli.md); `Forbid` + advisory lock (R-015) | PASS |
| VIII. Simplicity at personal scale | No queues/caches/extra services; costs stated; AI after rules | Three services as the constitution mandates; no queue, cache, scheduler service or cert-manager; one shared DB role (R-007); recurring cost **$0** | PASS |
| IX. Versioned, consistent API | `/api/v1`; plural resources, ≤1 nesting; method semantics; precise codes; camelCase, UTC ISO, UUIDs; enums UPPER_SNAKE; paginated collections with cap; documented with examples incl. errors | `PUT /api/v1/users/me` (R-002), `GET /api/v1/jobs`, `GET /api/v1/jobs/{jobId}/runs` (R-018; jobs get a UUID `id`) with `items` + `page`, caps 50/20; full examples in [contracts/openapi.yaml](./contracts/openapi.yaml). Contract change: **new API v1, no compatibility concern** | PASS |
| Tech & platform constraints | Listed stack; no float money | Exactly the listed stack (worker Python 3.15 ≥ 3.12); no money amounts; base currency is an ISO 4217 code | PASS |

**Post-design re-check (after Phase 1)**: PASS. The design adds no service, queue, cache or store
beyond the constitution's stack. Notes, not violations:

- **Job status is computed in the backend** (stale, timed out). Architecture §1 puts *financial*
  calculations in the worker; these are operational read-time rules on stored rows (R-018).
- **`jobs` is reference data written by migrations**, not by the worker. Architecture §2 lists
  operations data as worker-written; `job_runs` is, `jobs` is configuration (R-014).
- **Trusted TLS certificate** and **Auth0 tenant configuration** are one-time operator steps
  (R-012, quickstart §1), as in hl-budget.
- **The spec repo is not yet a git repository**; `git init` is a prerequisite for the branch and
  worktrees (R-001).

## Project Structure

### Documentation (this feature)

```text
specs/001-platform-foundation/
├── plan.md              # This file
├── research.md          # Phase 0: decisions R-001 … R-020
├── data-model.md        # Phase 1: users, jobs, job_runs; run state machine; derived values
├── quickstart.md        # Phase 1: local, gates, worker checks, containers, deploy, 7-day watch
├── contracts/
│   ├── openapi.yaml     # PUT /api/v1/users/me, GET /api/v1/jobs, GET /api/v1/jobs/{jobId}/runs, health, Problem
│   ├── web-routes.md    # Pages, Data status display rules, SDK routes, gating, backend calls
│   ├── worker-cli.md    # Command, lifecycle, exit codes, logs, env, DB access
│   └── deployment.md    # homelab.yaml, chart shape incl. CronJob, env vars, Vault paths
├── checklists/requirements.md
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code

Three service repositories, each a git worktree on branch `001-platform-foundation` inside this
repo (gitignored here; main clones in `~/Documents/Projects/`), plus the existing
`~/Documents/Projects/hl-helm`. Layouts follow the skills' reference projects.

```text
hl-invest-backend/                                 # backend-developer
├── build.gradle.kts, settings.gradle.kts, gradle/libs.versions.toml, detekt.yml, .editorconfig
├── compose.yaml (postgres:17.7-alpine), Dockerfile, .dockerignore, homelab.yaml
├── .github/workflows/{release,ci}.yaml, .env.example, README.md
├── auth0/post-login-profile-claims.js
├── contracts/api.yaml                             # exported by OpenApiExportIT
└── src/
    ├── main/kotlin/<pkg>/hlinvest/
    │   ├── HlInvestApplication.kt
    │   ├── config/      SecurityConfig, InvestProperties, RequestIdFilter, JacksonConfig,
    │   │                OpenApiConfig, VerifiedIdentityResolver, ClockConfig
    │   ├── controller/  UserController, JobController
    │   ├── dto/         UserProfileResponse, JobStatusResponse, JobRunResponse, PageResponse
    │   ├── model/       User, VerifiedIdentity, BaseCurrency, Job, JobRun, JobRunStatus, JobStatus
    │   ├── repository/  UserEntity/Repository (native upsert), JobEntity/Repository,
    │   │                JobRunEntity/Repository (read-only)
    │   ├── service/     UserService, JobStatusService (stale + timed-out rules, Clock)
    │   └── error/       problem+json package per skill
    ├── main/resources/  application.yaml, application-local.yaml,
    │                    db/migration/V1__create_users.sql, V2__create_jobs_and_job_runs.sql
    └── test/kotlin/<pkg>/hlinvest/
        ├── support/     AbstractIntegrationTest, JwtTestTokens, JobRunFixtures
        ├── service/     UserServiceTest, JobStatusServiceTest
        ├── controller/  UserControllerIT, UserProvisioningIT, JobControllerIT
        ├── config/      SecurityIT, OpenApiExportIT, ReadinessIT, HealthIT, ApiDocsDisabledIT
        ├── error/       GlobalExceptionHandlerIT
        └── repository/  SchemaValidationIT

hl-invest-frontend/                                # frontend-developer
├── package.json, tsconfig.json, next.config.ts (standalone), eslint/prettier/vitest/playwright configs
├── Dockerfile, .dockerignore, homelab.yaml, .github/workflows/{release,ci}.yaml, .env.example
├── contracts/api.yaml                             # copied from hl-invest-backend
├── proxy.ts, instrumentation.ts
├── app/
│   ├── layout.tsx, page.tsx (landing), not-found.tsx, global-error.tsx, robots.ts, sitemap.ts
│   ├── healthz/route.ts, readyz/route.ts
│   ├── (protected)/                               # route group: URLs /home, /data-status
│   │   ├── layout.tsx                             # nav + sign out
│   │   ├── home/          page.tsx, loading.tsx, error.tsx
│   │   └── data-status/   page.tsx, loading.tsx, error.tsx
│   ├── ui/
│   │   ├── landing/   sign-in-notice.tsx, landing-actions.tsx
│   │   ├── home/      profile-card.tsx, avatar.tsx
│   │   ├── data-status/ job-panel.tsx, run-status-badge.tsx, stale-badge.tsx, runs-table.tsx
│   │   ├── nav.tsx, local-time.tsx (client), skeletons.tsx, fonts.ts
│   └── lib/           env.ts, api.ts, auth0.ts, auth.ts, data.ts, definitions.ts, format.ts,
│                      safe-return-to.ts, api-schema.d.ts (generated)
├── app/**/*.test.ts(x)
└── e2e/ sign-in, protected-routes, sign-out, failures, not-found, data-status (.spec.ts)

hl-invest-worker/                                  # python-backend-developer (no HTTP, no Alembic)
├── pyproject.toml, uv.lock, Makefile (check, run, sync-schema), Dockerfile, .dockerignore
├── homelab.yaml, .github/workflows/{release,ci}.yaml, .env.example, README.md
├── schema/migrations/*.sql                        # copy of the backend's Flyway migrations (R-016)
├── scripts/coverage_gate.py, scripts/dev.py
├── src/
│   ├── main.py                                    # entry: parse args → runner
│   ├── config/        settings.py, app.py, database.py, logging.py
│   ├── runner/        cli.py, registry.py, dependencies.py (composition root), signals.py, exit_codes.py
│   ├── model/domain/  job.py, job_run.py (JobRunStatus, RunCounts, RunOutcome)
│   ├── service/
│   │   ├── job_run/   job_run_service.py          # lock, orphan sweep, start/finish, summary log
│   │   └── heartbeat/ heartbeat_job.py            # the no-op job
│   ├── repository/
│   │   ├── database/  engine, unit of work, errors
│   │   ├── job/       job_repository.py (read)
│   │   └── job_run/   job_run_entity.py, job_run_repository.py, advisory_lock.py
│   └── error/         exceptions.py, codes.py (no HTTP handlers)
└── tests/
    ├── unit/          runner/, service/job_run/, service/heartbeat/, config/
    ├── integration/   test_heartbeat_run.py, test_overlap.py, test_interruption.py,
    │                  test_orphans.py, test_db_unavailable.py, test_table_access.py
    └── support/       containers.py (postgres + flyway), settings.py

hl-helm/ (existing)                                # hl-onboard-service, hl-service-config
├── charts/apps/hl-invest/  Chart.yaml, values.yaml, values.schema.json, README.md,
│                           ci/default-values.yaml,
│                           templates/{namespace,backend,frontend,worker}.yaml
└── bootstrap/values/postgres.yaml                 # + hl_invest
```

**Structure Decision**: Three service repositories as Constitution IV and the homelab's
one-service-per-repo rule require, plus one chart in hl-helm. This spec repo hosts their worktrees
but commits no code. Inside each repo the layout is its skill's; the worker replaces the skill's
`controller/` with `runner/` because its only interface is the command line (R-013).

## Delivery order

1. **Backend skeleton** (`backend-developer`): gates, error package, security, properties, health,
   Flyway V1 (`users` with `base_currency`) and V2 (`jobs` seeded with `heartbeat`, `job_runs`),
   `PUT /api/v1/users/me`, `GET /api/v1/jobs`, `GET /api/v1/jobs/{jobId}/runs`, tests,
   `contracts/api.yaml` export. Contract and schema land first.
2. **Worker skeleton** (`python-backend-developer`): uv project without HTTP/Alembic, settings,
   `sync-schema` from step 1, job-run lifecycle with lock and orphan sweep, heartbeat, signals,
   exit codes, logs, tests on the Flyway-built schema, `make check`.
3. **Frontend skeleton** (`frontend-developer`): tooling + gates, env, api, auth0 + proxy, landing,
   protected layout, `/home`, `/data-status`, error/not-found, health routes, `generate:api` from
   step 1, unit tests, Playwright specs (Data status states seeded through the backend's test
   database or MSW).
4. **Containers** (`hl-containerize`) for all three repos.
5. **Onboard** (`hl-onboard-service`): backend (new app `hl-invest`, Postgres `hl_invest`, `/api`),
   then frontend (`/`, TLS secret), then worker (CronJob template per chart-recipes §8 with the
   settings in deployment.md).
6. **Verify** (`hl-deploy-status`), run quickstart §6, then the 7-day observation (§7).

## Complexity Tracking

No constitution violations. Nothing to justify.
