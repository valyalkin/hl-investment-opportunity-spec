---

description: "Task list for 001-platform-foundation"
---

# Tasks: Platform Foundation

**Input**: Design documents from `/specs/001-platform-foundation/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (openapi.yaml,
web-routes.md, worker-cli.md, deployment.md), quickstart.md

**Tests**: REQUIRED. Constitution VI ("tests ship with the code", NON-NEGOTIABLE) and research
R-020 map every success criterion to a test. Within each story, write the tests with the code and
see each new test fail before the code that satisfies it exists.

**Organization**: Tasks are grouped by user story (spec.md US1 … US7) so each story can be built
and checked on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story the task belongs to (US1 … US7)
- Every task ends with `· skill: <name>`. Load that skill before starting; its definition of done
  is part of the task's done (plan.md "Skills that drive the implementation"). Where a skill and
  the constitution (v1.1.0) disagree, the constitution wins (research R-006, R-007, R-013, R-016).

## Path Conventions

All paths are relative to the spec repo root
`/Users/valyalkin/Documents/Projects/hl-investment-opportunity-spec/` unless they start with `~`.

- `hl-invest-backend/` — worktree of `valyalkin/hl-invest-backend`, branch
  `001-platform-foundation`. Kotlin package `com.valyalkin.hlinvest`: main code under
  `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/`, tests under `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/`.
- `hl-invest-frontend/` — worktree of `valyalkin/hl-invest-frontend`, same branch.
- `hl-invest-worker/` — worktree of `valyalkin/hl-invest-worker`, same branch. Import root
  `hl-invest-worker/src/`; tests in `hl-invest-worker/tests/`.
- `~/Documents/Projects/hl-helm/` — the existing homelab chart repo.
- Commit inside the service repos (the spec repo ignores them), Conventional Commits, after each
  task or logical group. Merging to `main` in a service repo releases it: only after its gate is
  green and the user agrees.
- The frontend and backend tasks mirror hl-budget's implemented tasks
  (`../hl-budget-spec/specs/001-platform-foundation/tasks.md`); its code in
  `../hl-budget-spec/hl-budget-{backend,frontend}/` is a working reference — adapt names
  (`hlbudget` → `hlinvest`, `hl-budget` → `hl-invest`, `HLBUDGET_` → `INVEST_`), never copy secrets.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: The three service repos exist, build, lint and test (empty) green locally and in CI.

- [X] T001 Operator step (ask the user, wait): `git init` this spec repo (`/Users/valyalkin/Documents/Projects/hl-investment-opportunity-spec`) on branch `main`, commit the existing `docs/`, `.specify/`, `.claude/` and `specs/`, then create branch `001-platform-foundation`; create empty GitHub repos `valyalkin/hl-invest-backend`, `valyalkin/hl-invest-frontend`, `valyalkin/hl-invest-worker` (each with an initial commit on `main`) and clone them to `~/Documents/Projects/<repo>` · skill: none
- [X] T002 Create `.gitignore` in the spec repo root ignoring `/hl-invest-backend/`, `/hl-invest-frontend/`, `/hl-invest-worker/`, `/hl-helm/` (with the comment "Service and platform repositories, checked out here as git worktrees (branch per spec)"), and `.ignore` re-including them for code search; then `git -C ~/Documents/Projects/<repo> worktree add <spec-repo>/<repo> -b 001-platform-foundation` for each of the three repos (research R-001) · skill: none
- [X] T003 Check preconditions: each worktree prints `001-platform-foundation` for `git branch --show-current` and is empty apart from `.git`; `~/Documents/Projects/hl-helm` is on a clean `main`; Docker, JDK 21, Node 22 + pnpm 10, Python 3.15 + `uv` and `make` are installed (quickstart §0). Stop and report if any check fails · skill: none

### Backend scaffold

- [X] T004 Scaffold the backend Gradle project from the skill's `assets/example/`: `hl-invest-backend/settings.gradle.kts` (rootProject `hl-invest-backend`), `hl-invest-backend/build.gradle.kts`, `hl-invest-backend/gradle/libs.versions.toml`, Gradle wrapper, `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/HlInvestApplication.kt` with `@ConfigurationPropertiesScan`. Kotlin 2.3, Java 21 toolchain, Spring Boot 4.x (web, security, oauth2-resource-server, data-jpa, validation, actuator, flyway + `flyway-database-postgresql`), springdoc-openapi 3.1, PostgreSQL JDBC, `spring-boot-docker-compose` `developmentOnly`; tests JUnit 5, MockK, AssertJ, Testcontainers `postgresql`, `spring-boot-testcontainers`, WireMock, Awaitility. Kotlin `allWarningsAsErrors = true` · skill: backend-developer
- [X] T005 [P] Add backend gates in `hl-invest-backend/build.gradle.kts`, `hl-invest-backend/detekt.yml`, `hl-invest-backend/.editorconfig`: ktlint, detekt, Kover verify — overall line ≥ 80 %, branch ≥ 75 %, every package line ≥ 75 %; `./gradlew check` runs all of them · skill: backend-developer
- [X] T006 [P] Add backend base config: `hl-invest-backend/compose.yaml` (service `postgres`, image `postgres:17.7-alpine`, db/user/password `hl_invest`/`hl_invest`/`hl_invest`, **no fixed host port**); `hl-invest-backend/src/main/resources/application.yaml` with `server.port: ${PORT:8080}`, `server.shutdown: graceful`, `spring.lifecycle.timeout-per-shutdown-phase: 20s`, `spring.jpa.hibernate.ddl-auto: validate`, `spring.jpa.open-in-view: false`, Hikari `connection-timeout: 2000`, `validation-timeout: 1000`, springdoc `api-docs.path: /api/v3/api-docs`, `swagger-ui.enabled: false` (research R-006), and **no `spring.datasource` block** (research R-007); `hl-invest-backend/src/main/resources/application-local.yaml` enabling docker-compose support · skill: backend-developer
- [X] T007 [P] Add `hl-invest-backend/.github/workflows/ci.yaml` (JDK 21 + Gradle cache, `./gradlew check` with Docker, gitleaks job) and `hl-invest-backend/.gitignore` (`build/`, `.gradle/`, `.env*` except `.env.example`) · skill: backend-developer

### Frontend scaffold

- [X] T008 Scaffold the frontend from the skill's `assets/example/`: `hl-invest-frontend/package.json` (`packageManager: pnpm@10`, `engines.node: 22`; scripts `dev`, `build`, `start`, `typecheck` = `tsc --noEmit`, `lint`, `test` = `vitest run`, `e2e` = `playwright test`, `generate:api` = `openapi-typescript contracts/api.yaml -o app/lib/api-schema.d.ts`); deps Next.js 16, React 19, `@auth0/nextjs-auth0` ~4.32, Tailwind 4, Zod 4, `server-only`; dev deps TypeScript ~5.9, openapi-typescript 7, Vitest, RTL, MSW, Playwright; `hl-invest-frontend/tsconfig.json` (`strict: true`, alias `@/*`); `hl-invest-frontend/next.config.ts` (`output: 'standalone'`); `hl-invest-frontend/app/globals.css` (Tailwind 4); commit `pnpm-lock.yaml` · skill: frontend-developer
- [X] T009 [P] Add `hl-invest-frontend/eslint.config.mjs` (Next core-web-vitals, `jsx-a11y`, `@typescript-eslint/no-explicit-any: error`, ban `@ts-ignore`) and `hl-invest-frontend/.prettierrc` · skill: frontend-developer
- [X] T010 [P] Add `hl-invest-frontend/vitest.config.ts` (jsdom, colocated `app/**/*.test.ts(x)`, `@/` alias), `hl-invest-frontend/vitest.setup.ts` (jest-dom, MSW `setupServer` with `onUnhandledRequest: 'error'`), `hl-invest-frontend/playwright.config.ts` (`baseURL` from `APP_BASE_URL`, default `http://localhost:3000`; specs in `e2e/`) · skill: frontend-developer
- [X] T011 [P] Add `hl-invest-frontend/.github/workflows/ci.yaml` (`pnpm install --frozen-lockfile`, typecheck, lint, test, build, `pnpm generate:api && git diff --exit-code app/lib/api-schema.d.ts`, gitleaks, and an `e2e` job using Auth0 test-tenant repo secrets that brings up the real stack before Playwright: check out `valyalkin/hl-invest-backend` at `main` into `backend/`, run `./gradlew bootRun --args='--spring.profiles.active=local'` in the background there (compose Postgres, Flyway V1/V2), wait for `/readyz` = 200 within 3 min, then `pnpm build && pnpm start` and `pnpm e2e` with `BACKEND_DIR=backend`; upload the Playwright report on failure) and `hl-invest-frontend/.gitignore` (`.next/`, `node_modules/`, `test-results/`, `playwright-report/`, `.env*` except `.env.example`) · skill: frontend-developer

### Worker scaffold

- [X] T012 Scaffold the worker from the skill's `assets/example/`, applying research R-013: `hl-invest-worker/pyproject.toml` (`requires-python = ">=3.15"`, `[tool.uv] package = false`; deps `pydantic`, `pydantic-settings`, `sqlalchemy[asyncio]`, `asyncpg`; dev deps `pytest`, `pytest-asyncio`, `pytest-cov`, `mypy`, `ruff`, `testcontainers[postgres]`; **no** `fastapi`, `uvicorn`, `alembic`, `pyjwt`, `httpx` in this feature; ruff, mypy `strict = true` and pytest pointed at `src/`; coverage `concurrency = ["greenlet", "thread"]`, `branch = true`, `fail_under = 90`), `uv.lock`, empty `hl-invest-worker/src/main.py`, and the package folders `src/config/`, `src/runner/`, `src/model/domain/`, `src/service/`, `src/repository/`, `src/error/`, `tests/unit/`, `tests/integration/`, `tests/support/` with `__init__.py` files. Do **not** create `src/controller/`, `src/migrations/` or `alembic.ini` · skill: python-backend-developer
- [X] T013 [P] Add `hl-invest-worker/Makefile` (targets `check` = `ruff check` + `ruff format --check` + `mypy` + `pytest` with coverage + `scripts/coverage_gate.py`; `test`; `fmt`; `run` = `cd src && uv run python -m main run $(JOB)`; `sync-schema` = copy `../hl-invest-backend/src/main/resources/db/migration/*.sql` to `schema/migrations/`, overridable with `BACKEND_DIR`) and `hl-invest-worker/scripts/coverage_gate.py` from the skill (every package ≥ 80 % line) · skill: python-backend-developer
- [X] T014 [P] Add `hl-invest-worker/.github/workflows/ci.yaml` (uv setup, Python 3.15, `make check` with Docker for Testcontainers; a `schema-drift` job that checks out `valyalkin/hl-invest-backend` at `main` and runs `diff -r schema/migrations <backend>/src/main/resources/db/migration`, research R-016; gitleaks), `hl-invest-worker/.gitignore` (`.venv/`, `__pycache__/`, `.coverage*`, `.env*` except `.env.example`) and `hl-invest-worker/githooks/pre-commit` from the skill · skill: python-backend-developer

**Checkpoint**: `./gradlew check`, `pnpm typecheck && pnpm lint && pnpm test` and `make check` all pass on empty projects.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Backend error/security/config core, frontend env/Auth0/proxy/API client and protected
layout, worker settings/database/error/logging core. Every story uses these.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

### Backend core

- [X] T015 Create the error package in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/error/`: `ProblemCodes.kt` (URNs exactly `urn:problem:hl-invest:unauthenticated`, `access-denied`, `bad-request`, `not-found`, `conflict`, `unprocessable-entity`, `internal-error`, `service-unavailable`), `BusinessException.kt` tree (incl. `NotFoundException`), `SystemException.kt`, `FieldViolation.kt` (`pointer`, `field`, `code`, `message`), `ViolationExtractor.kt` (incl. `@RequestParam` constraint violations → `#/<param>` pointers), `ProblemDetailFactory.kt` (`instance`, `timestamp` ISO UTC, `traceId`; every 5xx detail fixed "An unexpected error occurred", 503 "The service is temporarily unavailable"), `GlobalExceptionHandler.kt`, `ProblemErrorController.kt` — shape per contracts/openapi.yaml `Problem` · skill: backend-developer
- [X] T016 [P] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/config/RequestIdFilter.kt` (order `-110`, reuse or generate a 16-hex id, MDC `traceId`, `X-Request-Id` response header), `config/JacksonConfig.kt` (ignore unknown properties, ISO-8601 UTC, `Duration` as ISO-8601 string e.g. `PT48H`), and `config/ClockConfig.kt` (a `Clock` bean, UTC, replaceable in tests) · skill: backend-developer
- [X] T017 [P] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/config/InvestProperties.kt`: `@ConfigurationProperties("invest")` + `@Validated`, nested `auth` with `issuer`, `audience`, `jwkSetUri`, `claimsNamespace`, each `@NotBlank` (env `INVEST_AUTH_ISSUER`, `INVEST_AUTH_AUDIENCE`, `INVEST_AUTH_JWKSETURI`, `INVEST_AUTH_CLAIMSNAMESPACE`); keys in `application.yaml` with no defaults so startup fails naming the missing one · skill: backend-developer
- [X] T018 Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/config/SecurityConfig.kt` (after T015–T017): stateless resource server; `NimbusJwtDecoder.withJwkSetUri`; issuer + timestamp validators **and** an explicit null-safe audience validator (research R-005); CSRF off; `permitAll` only for `/healthz`, `/readyz` and the internal `DispatcherType.ERROR` dispatch (not a direct request to `/error`); everything else — all `/api/v1/**`, `/api/v3/api-docs/**` and a direct `/error` — authenticated (Constitution V, research R-006); 401/403 written as UTF-8 problem+json with `WWW-Authenticate: Bearer` and `traceId` · skill: backend-developer
- [X] T019 [P] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/config/OpenApiConfig.kt`: title "HL Invest API", version `1.0.0`, description from contracts/openapi.yaml, server `/`, global `bearerAuth`, `Problem` + `FieldViolation` schemas, tags `Users`, `Jobs`, `Operations` · skill: backend-developer
- [X] T020 Create test support in `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/support/`: `AbstractIntegrationTest.kt` (`@SpringBootTest(RANDOM_PORT)`, shared `postgres:17.7-alpine` container with `@ServiceConnection`, WireMock JWKS at `/.well-known/jwks.json`, `@DynamicPropertySource` for `invest.auth.*`, `jdbcTemplate` helper, truncation of `users` and `job_runs` between tests — never of `jobs`) and `JwtTestTokens.kt` (RSA key + JWKS; valid token with `sub` and the three `https://hl-invest/` claims; expired, wrong issuer, wrong audience, missing `aud`, blank `sub`, unknown key, malformed) · skill: backend-developer
- [X] T021 Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/error/GlobalExceptionHandlerIT.kt`: unknown path → problem+json with `traceId` == `X-Request-Id`; unauthenticated → `urn:problem:hl-invest:unauthenticated`; forced exception (test-only controller) → 500 `internal-error`, fixed detail, no exception text; supplied `X-Request-Id` echoed · skill: backend-developer

### Frontend core

- [X] T022 [P] Create `hl-invest-frontend/app/lib/env.ts` (`server-only`; Zod: `APP_BASE_URL` url, `API_BASE_URL` url, `API_TIMEOUT_MS` coerced positive int default `5000`, `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`, `AUTH0_SECRET`, `AUTH0_AUDIENCE` non-empty; one error naming every missing/invalid variable, never its value) and `hl-invest-frontend/app/lib/env.test.ts` · skill: frontend-developer
- [X] T023 Create `hl-invest-frontend/app/lib/auth0.ts` (after T022): `Auth0Client` from env; `authorizationParameters: { scope: 'openid profile email offline_access', audience }`; `session: { rolling: true, inactivityDuration: 60*60*24*7, absoluteDuration: 60*60*24*30 }`; routes `/auth/login`, `/auth/callback`, `/auth/logout`; access-token and profile endpoints disabled; and `hl-invest-frontend/app/lib/auth.ts` (`server-only`; `getSession()`, `getAccessToken()`) · skill: frontend-developer
- [X] T024 Create `hl-invest-frontend/proxy.ts` (after T023): `auth0.middleware(request)`; `/auth/*` → SDK response; `PROTECTED_PREFIXES = ['/home', '/data-status']` without a session → `302 /auth/login?returnTo=<encoded path+query>`, empty body; protected pass-through returns the SDK response with `Cache-Control: private, no-cache, no-store`; matcher excludes `_next/static`, `_next/image`, `favicon.ico`, `robots.txt`, `sitemap.xml`, `healthz`, `readyz` · skill: frontend-developer
- [X] T025 [P] Create `hl-invest-frontend/app/lib/api.ts` (`server-only`): `apiFetch(path, init)` requiring a path starting `/api/v1/`, `AbortSignal.timeout(API_TIMEOUT_MS)`, `cache: 'no-store'`; `authedFetch` adding the bearer token; non-2xx → `ApiError { status, type, traceId }`, 401 → `UnauthenticatedError`, timeout/network → `ApiUnavailableError`; error classes in `hl-invest-frontend/app/lib/definitions.ts`; `hl-invest-frontend/app/lib/api.test.ts` (MSW: 2xx JSON, 401, 500 problem with `traceId`, timeout, bearer header) · skill: frontend-developer
- [X] T026 [P] Create `hl-invest-frontend/app/layout.tsx` (`<html lang="en">`, metadata `title: { default: 'HL Invest', template: '%s · HL Invest' }`, `metadataBase` from `APP_BASE_URL`), `hl-invest-frontend/app/ui/fonts.ts`, and security headers in `hl-invest-frontend/next.config.ts` `headers()` per contracts/web-routes.md "Security headers" · skill: frontend-developer
- [X] T027 [P] Create `hl-invest-frontend/instrumentation.ts` (`onRequestError` → one JSON line to stdout: path, method, digest, message; **never headers or cookies**), `hl-invest-frontend/app/lib/observability.ts`, `hl-invest-frontend/app/lib/observability.test.ts` · skill: frontend-developer
- [X] T028 Create the protected route group: `hl-invest-frontend/app/(protected)/layout.tsx` rendering `hl-invest-frontend/app/ui/nav.tsx` (app name "HL Invest", links **Home** → `/home` and **Data status** → `/data-status` with `aria-current` on the active one, and a **Sign out** slot filled in US4) and the page content; `hl-invest-frontend/app/ui/nav.test.tsx` (both links present, active link marked) — FR-009 · skill: frontend-developer

### Worker core

- [X] T029 [P] Create worker settings in `hl-invest-worker/src/config/` (the only place the environment is read; pydantic-settings, one class per file, own env prefix): `database.py` (`DATABASE_HOST`, `DATABASE_PORT` default 5432, `DATABASE_NAME`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` as `SecretStr`; builds the asyncpg URL without ever exposing the password in `repr`), `app.py` (`WORKER_VERSION` default `dev`, `HEARTBEAT_DELAY_SECONDS` int default 0, `0 ≤ value ≤ 300`), `logging.py` (`LOG_LEVEL` default `INFO`), `settings.py` (aggregate); invalid or missing values raise one error naming each variable (contracts/worker-cli.md "Environment"); tests in `hl-invest-worker/tests/unit/config/test_settings.py` (valid env; each missing required variable named; password never in `str()`/`repr()`; delay above 300 rejected) · skill: python-backend-developer
- [X] T030 [P] Create `hl-invest-worker/src/error/exceptions.py` and `hl-invest-worker/src/error/codes.py` from the skill's exception tree (`BusinessException`, `SystemException`; message + optional scalar `details`), **without** any HTTP handler, problem builder or request-id code (research R-013); each exception exposes a `safe_message` used as a run's failure reason; tests in `hl-invest-worker/tests/unit/error/test_exceptions.py` · skill: python-backend-developer
- [X] T031 [P] Create `hl-invest-worker/src/runner/logging_setup.py`: JSON-lines logging to stdout (`timestamp` UTC ISO, `level`, `event`, extra fields), level from settings; test in `hl-invest-worker/tests/unit/runner/test_logging_setup.py` asserting one JSON object per line and that a `SecretStr` value never appears · skill: python-backend-developer
- [X] T032 Create `hl-invest-worker/src/repository/database/` from the skill (`engine.py` async engine from settings with a 5 s connect timeout, `unit_of_work.py`, `base.py` declarative base, `errors.py` mapping connection failures to a `DatabaseUnavailableError(SystemException)`), leaving out any Alembic or `create_all` code · skill: python-backend-developer
- [X] T033 Create worker test support in `hl-invest-worker/tests/support/`: `containers.py` (session-scoped Testcontainers `postgres:17.7-alpine`, then a pinned `flyway/flyway` container on the same network running `migrate` with `hl-invest-worker/schema/migrations` mounted — research R-016; never a hand-written schema), `settings.py` (`make_settings(**overrides)`), and `hl-invest-worker/tests/integration/conftest.py` (session engine, `TRUNCATE job_runs` before each test, never `jobs`) · skill: python-backend-developer

**Checkpoint**: All three gates green (backend incl. `GlobalExceptionHandlerIT`). User stories can start.

---

## Phase 3: User Story 1 — Sign in and see my own profile (Priority: P1) 🎯 MVP

**Goal**: A visitor signs in through Auth0 and `/home` shows name, email, avatar and base currency
returned by `PUT /api/v1/users/me`, which creates exactly one `users` row per `sub` with
`base_currency` `USD`.

**Independent Test**: Signed out → Sign in → `/home` shows the correct name, email, avatar and
"Base currency: USD". Sign in again: one row for that `sub`, `last_seen_at` advanced.

### Tests for User Story 1 ⚠️ (write first, see them fail)

- [X] T034 [P] [US1] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/repository/SchemaValidationIT.kt`: context starts with `ddl-auto: validate` against Flyway; `users` has the columns and constraints of data-model.md; inserting a blank `auth0_subject` fails; inserting `base_currency = 'EUR'` fails (`CHECK (base_currency IN ('USD','CAD'))`); a row inserted without `base_currency` gets `'USD'` · skill: backend-developer
- [X] T035 [P] [US1] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/VerifiedIdentityResolverTest.kt` (unit): blank/missing `sub` rejected; `name` trimmed, blank → null, truncated to 255; `email` trimmed, blank or without `@` or longer than 320 → null; `picture` not an absolute `https` URL or longer than 2048 → null; claims read under the configured namespace only · skill: backend-developer
- [X] T036 [P] [US1] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/service/UserServiceTest.kt` (MockK): `ensureProfile` passes the identity to the upsert and returns the `User` and `created` flag unchanged · skill: backend-developer
- [X] T037 [P] [US1] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/controller/UserControllerIT.kt`: first `PUT /api/v1/users/me` → 201, `Location: /api/v1/users/me`, body exactly `id`, `displayName`, `email`, `avatarUrl`, `baseCurrency` (`"USD"`), `firstSeenAt`, `lastSeenAt`, `firstSeenAt == lastSeenAt`; second → 200, same `id`, later `lastSeenAt`; changed claims update name/email on the same row; with `base_currency` set to `CAD` directly in the DB, a `PUT` returns `"CAD"` and leaves it unchanged; missing claims → `null`; timestamps end in `Z` · skill: backend-developer
- [X] T038 [P] [US1] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/controller/UserProvisioningIT.kt` (SC-002, R-004): 10 parallel `PUT`s with one new `sub` → all 2xx, exactly one 201, one row · skill: backend-developer

### Backend implementation for User Story 1

- [X] T039 [US1] Create `hl-invest-backend/src/main/resources/db/migration/V1__create_users.sql`: table `users` — `id uuid not null default gen_random_uuid()`, `auth0_subject varchar(255) not null`, `display_name varchar(255) null`, `email varchar(320) null`, `avatar_url varchar(2048) null`, `base_currency char(3) not null default 'USD'`, `first_seen_at timestamptz not null default now()`, `last_seen_at timestamptz not null default now()`, `version bigint not null default 0`; constraints `pk_users` (`id`), `uq_users_auth0_subject` unique (`auth0_subject`), `ck_users_auth0_subject_not_blank` `length(trim(auth0_subject)) > 0`, `ck_users_base_currency` `CHECK (base_currency IN ('USD','CAD'))` · skill: backend-developer
- [X] T040 [P] [US1] Create in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/model/`: `BaseCurrency.kt` (enum `USD`, `CAD`), `User.kt` (`id: UUID`, `subject`, `displayName?`, `email?`, `avatarUrl?`, `baseCurrency: BaseCurrency`, `firstSeenAt: Instant`, `lastSeenAt: Instant`), `VerifiedIdentity.kt` (`subject`, `displayName?`, `email?`, `avatarUrl?`) · skill: backend-developer
- [X] T041 [US1] Create in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/repository/`: `UserEntity.kt` (`@Version`), `UserRepository.kt` with one native `INSERT INTO users (auth0_subject, display_name, email, avatar_url) VALUES (…) ON CONFLICT (auth0_subject) DO UPDATE SET display_name = EXCLUDED.display_name, email = EXCLUDED.email, avatar_url = EXCLUDED.avatar_url, last_seen_at = now(), version = users.version + 1 RETURNING *, (xmax = 0) AS inserted` → `UpsertResult(user, created)` (`base_currency` and `first_seen_at` never in the update set), and `UserMappings.kt` · skill: backend-developer
- [X] T042 [US1] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/config/VerifiedIdentityResolver.kt` (Jwt → `VerifiedIdentity` with the rules tested in T035; invalid email logged at WARN without the value) exposed as a `HandlerMethodArgumentResolver` so no user id can come from the request · skill: backend-developer
- [X] T043 [US1] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/service/UserService.kt` (`@Transactional fun ensureProfile(identity): UpsertResult`) · skill: backend-developer
- [X] T044 [P] [US1] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/dto/UserProfileResponse.kt` (`id`, `displayName`, `email`, `avatarUrl`, `baseCurrency`, `firstSeenAt`, `lastSeenAt`; nulls serialised) and `User.toResponse()` · skill: backend-developer
- [X] T045 [US1] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/controller/UserController.kt`: `PUT /api/v1/users/me`, no body or identifier; 201 + `Location` when created, else 200; springdoc annotations matching contracts/openapi.yaml (`operationId = "ensureMyProfile"`, tag `Users`, examples `ProfileFirstVisit`/`ProfileReturning`, 401/500/503 problems, `X-Request-Id` and `Location` headers, `BaseCurrency` enum schema) · skill: backend-developer
- [X] T046 [US1] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/OpenApiExportIT.kt`: fetch `/api/v3/api-docs.yaml` with a valid test token (the docs require one, research R-006), assert every path in contracts/openapi.yaml that exists so far with its status codes and schema fields, write it to `hl-invest-backend/contracts/api.yaml` and commit it. Fix drift in annotations, not in the file. (Extended in US3 for `/jobs`.) · skill: backend-developer
- [X] T047 [P] [US1] Create `hl-invest-backend/auth0/post-login-profile-claims.js`: `onExecutePostLogin` sets `https://hl-invest/name`, `/email`, `/picture` access-token claims when present, with a deploy comment (research R-003) · skill: backend-developer
- [X] T048 [US1] Operator step (ask the user, wait): configure the Auth0 **dev/test** tenant per quickstart §1 (API audience RS256; Regular Web App with `http://localhost:3000` callback/logout/origin; refresh-token rotation 30 d absolute / 7 d inactivity; database connection with **Disable Sign Ups** + Google; the T047 Action on the Login flow; one seeded test user). Record non-secret values for `.env` files · skill: none

### Frontend implementation for User Story 1

- [X] T049 [US1] Copy `hl-invest-backend/contracts/api.yaml` to `hl-invest-frontend/contracts/api.yaml`, run `pnpm generate:api`, commit `hl-invest-frontend/app/lib/api-schema.d.ts` (never hand-edited) · skill: frontend-developer
- [X] T050 [P] [US1] Create `hl-invest-frontend/app/lib/format.ts` + `format.test.ts`: `greeting(profile)` → "Hello, {displayName}" / "Hello, {email}" / "Welcome"; `initials(profile)` from `displayName`, else `email`, else `null` (data-model.md "UI fallbacks"); `currencyLabel(code)` → "US dollar (USD)" / "Canadian dollar (CAD)" · skill: frontend-developer
- [X] T051 [US1] Create `hl-invest-frontend/app/lib/data.ts` (`server-only`): `ensureMyProfile()` → `authedFetch('/api/v1/users/me', { method: 'PUT' })`, returns the generated `UserProfile`, 200 = 201; `hl-invest-frontend/app/lib/data.test.ts` (MSW: both statuses, `PUT`, bearer) · skill: frontend-developer
- [X] T052 [P] [US1] Create `hl-invest-frontend/app/ui/home/avatar.tsx` (`'use client'` leaf: `<img>` with `alt`, `referrerPolicy="no-referrer"`; null URL or `onError` → initials, else neutral icon) + `avatar.test.tsx` · skill: frontend-developer
- [X] T053 [P] [US1] Create `hl-invest-frontend/app/ui/home/profile-card.tsx` (greeting, email, avatar, "Base currency: {currencyLabel}") + `profile-card.test.tsx` (all fallback rows, USD label) and `hl-invest-frontend/app/ui/skeletons.tsx` (`ProfileCardSkeleton`) · skill: frontend-developer
- [X] T054 [US1] Create `hl-invest-frontend/app/(protected)/home/page.tsx` (metadata `title: 'Home'`, `robots: { index: false, follow: false }`; async `Profile` calling `ensureMyProfile()` inside `<Suspense fallback={<ProfileCardSkeleton/>}>`) and `hl-invest-frontend/app/(protected)/home/loading.tsx` · skill: frontend-developer
- [X] T055 [US1] Create `hl-invest-frontend/app/page.tsx` (title "HL Invest", indexable; heading "HL Invest", description "Finds wonderful companies when they go on sale. Decision support, not financial advice.", no user data) and `hl-invest-frontend/app/ui/landing/landing-actions.tsx` (no session: **Sign in** `<a href="/auth/login">`; session: **Open the app** → `/home`) + `landing-actions.test.tsx` · skill: frontend-developer
- [X] T056 [US1] Write `hl-invest-frontend/e2e/sign-in.spec.ts` (local stack, dev-tenant user from env): landing content; Sign in → `/home` shows greeting, email, avatar, "Base currency: US dollar (USD)" (SC-001 loose timing); two contexts signing in at once both reach `/home` (SC-002) · skill: frontend-developer

**Checkpoint**: quickstart §2 journey up to `/home` passes locally; backend and frontend gates green. MVP.

---

## Phase 4: User Story 2 — Protected pages and data require sign-in (Priority: P1)

**Goal**: Signed-out visitors are sent to sign in and returned (same origin only); every
`/api/v1/**` operation refuses invalid credentials and creates nothing.

**Independent Test**: Signed out, `/home?x=1` and `/data-status` → login → back on the asked page.
Each API operation with no/invalid token → 401, no row created.

### Tests for User Story 2 ⚠️

- [X] T057 [P] [US2] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/SecurityIT.kt` (SC-003): for `PUT /api/v1/users/me`, `GET /api/v1/jobs` and `GET /api/v1/jobs/3f6c1a9e-2b47-4d8a-9e15-7c0b2d4f6a18/runs` — no token, malformed, expired, wrong issuer, wrong audience, missing `aud`, unknown key, blank `sub` → 401 problem+json `urn:problem:hl-invest:unauthenticated`, `WWW-Authenticate`, `traceId` == `X-Request-Id`, `users` stays empty; valid token → 2xx; `/healthz`, `/readyz` open without a token; `/api/v3/api-docs` and a direct `GET /error` without a token → 401; `/api/swagger-ui.html` → 404. (The `/jobs` cases go green once US3's controller exists; until then they must return 401, not 404, for invalid tokens.) · skill: backend-developer
- [X] T058 [P] [US2] Write `hl-invest-frontend/app/lib/safe-return-to.test.ts`: accepts `/home`, `/home?x=1`, `/data-status`; rejects `https://example.com`, `//evil.example`, `/\evil.example`, `\\evil.example`, `javascript:alert(1)`, empty, missing → `/home` · skill: frontend-developer
- [X] T059 [P] [US2] Write `hl-invest-frontend/proxy.test.ts` (mock `auth0`): no session on `/home?x=1` and `/data-status` → 302 to `/auth/login?returnTo=…` with empty body; session → pass-through with `Cache-Control: private, no-cache, no-store`; `/` passes; matcher excludes `healthz`, `readyz` · skill: frontend-developer

### Implementation for User Story 2

- [X] T060 [US2] Create `hl-invest-frontend/app/lib/safe-return-to.ts` (relative path, single leading `/`, no backslash, same origin as `APP_BASE_URL`, else `/home`) · skill: frontend-developer
- [X] T061 [US2] Add `onCallback` success branch to `hl-invest-frontend/app/lib/auth0.ts`: redirect to `safeReturnTo(context.returnTo)`; leave the error branch for T099 · skill: frontend-developer
- [X] T062 [P] [US2] Create `hl-invest-frontend/app/robots.ts` (allow `/`; disallow `/home`, `/data-status`, `/auth/`) and `hl-invest-frontend/app/sitemap.ts` (only `/`), with `hl-invest-frontend/app/sitemap.test.ts` (FR-008) · skill: frontend-developer
- [X] T063 [US2] Write `hl-invest-frontend/e2e/protected-routes.spec.ts` (SC-003): signed out `/home?x=1` and `/data-status` → login with no content, then back on the asked page; tampered `__session` → login; `returnTo=https://example.com` → `/home`; both pages `noindex` · skill: frontend-developer

**Checkpoint**: US1 + US2 green on their own; `SecurityIT` green for `/users/me`.

---

## Phase 5: User Story 3 — See that the scheduled worker ran (Priority: P1)

**Goal**: The backend's V2 migration registers the `heartbeat` job; the worker runs it and records
each run under an advisory lock; the API reports latest run, last success, stale and history;
`/data-status` shows them.

**Independent Test**: `make run JOB=heartbeat` → `/data-status` shows a new **Succeeded** run with
times in local time and counts 0/0/0; a forced failure shows **Failed** with its reason while
"Last successful run" keeps the earlier success (quickstart §2, §4).

### Backend: schema and tests ⚠️

- [X] T064 [US3] Create `hl-invest-backend/src/main/resources/db/migration/V2__create_jobs_and_job_runs.sql` per data-model.md: table `jobs` (`id uuid` PK, `name varchar(64) not null` UNIQUE with `CHECK (name ~ '^[a-z][a-z0-9-]*$')`, `display_name varchar(255) not null`, `stale_after interval not null CHECK (stale_after > interval '0')`, `max_duration interval not null CHECK (max_duration > interval '0')`, `registered_at timestamptz not null default now()`), seed `('3f6c1a9e-2b47-4d8a-9e15-7c0b2d4f6a18', 'heartbeat', 'Heartbeat', interval '48 hours', interval '1 hour')`; table `job_runs` (`id uuid` PK, `job_name varchar(64) not null` FK → `jobs(name)` (the worker's key; the API uses `jobs.id`), `status varchar(16) not null CHECK (status IN ('RUNNING','SUCCEEDED','FAILED'))`, `started_at timestamptz not null`, `finished_at timestamptz null`, `records_fetched`/`records_rejected`/`records_written integer not null default 0 CHECK (>= 0)`, `failure_reason varchar(500) null`, `worker_version varchar(64) not null`; checks: `finished_at` NULL iff `status = 'RUNNING'`, `finished_at >= started_at`, `failure_reason` NOT NULL iff `status = 'FAILED'`); indexes `ix_job_runs_job_started (job_name, started_at DESC)` and partial `ix_job_runs_job_succeeded (job_name, finished_at DESC) WHERE status = 'SUCCEEDED'`. No `rule_set_version` column · skill: backend-developer
- [X] T065 [P] [US3] Extend `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/repository/SchemaValidationIT.kt`: `jobs` contains exactly the `heartbeat` seed row; each `job_runs` check rejects a bad row (unknown job, `RUNNING` with `finished_at`, `FAILED` without reason, `SUCCEEDED` without `finished_at`, negative count) · skill: backend-developer
- [X] T066 [P] [US3] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/service/JobStatusServiceTest.kt` (unit, fixed `Clock`): `RUNNING` younger than `max_duration` → `RUNNING`; older → `TIMED_OUT` with reason "Timed out"; `stale` false with a success 47 h ago, true at 49 h; never run and registered 1 h ago → not stale, registered 49 h ago → stale; latest failed but success within 48 h → not stale; `durationMs` from start/finish, null while running · skill: backend-developer
- [X] T067 [P] [US3] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/controller/JobControllerIT.kt` using `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/support/JobRunFixtures.kt` (inserts `job_runs` rows via `jdbcTemplate`): `GET /api/v1/jobs` with no runs → one item with `id` `3f6c1a9e-2b47-4d8a-9e15-7c0b2d4f6a18`, `latestRun: null`, `lastSuccessfulRun: null`, `staleAfter: "PT48H"`; with succeeded + failed runs → latest is the failed one, last success the succeeded one; `items` + `page {number,size,totalElements,totalPages}`; `size=51` → 400 problem with `errors[0].pointer == "#/size"`; `GET /api/v1/jobs/3f6c1a9e-2b47-4d8a-9e15-7c0b2d4f6a18/runs` → newest first, default and max `size` 20, `size=21` → 400, 25 rows → 2 pages; unknown job id → 404 `urn:problem:hl-invest:not-found` with `details.jobId`; malformed id (`/api/v1/jobs/heartbeat/runs`) → 400 problem with `errors[0].pointer == "#/jobId"`; enum values `UPPER_SNAKE_CASE` · skill: backend-developer

### Backend: implementation

- [X] T068 [US3] Create in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/model/`: `Job.kt` (`id: UUID`, `name`, `displayName`, `staleAfter: Duration`, `maxDuration: Duration`, `registeredAt: Instant`), `JobRun.kt` (`id`, `jobName`, stored status, `startedAt`, `finishedAt?`, `counts`, `failureReason?`, `workerVersion`), `JobRunStatus.kt` (`RUNNING`, `SUCCEEDED`, `FAILED`, `TIMED_OUT`), `JobStatus.kt` (`job`, `latestRun?`, `lastSuccessfulRun?`, `stale`) · skill: backend-developer
- [X] T069 [US3] Create read-only persistence in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/repository/`: `JobEntity.kt` + `JobRepository.kt` (find all ordered by `name`, paged; find by name), `JobRunEntity.kt` (`@Immutable`) + `JobRunRepository.kt` (latest by `started_at`, latest `SUCCEEDED` by `finished_at`, page by `started_at DESC`) and mappings. No save/delete methods are exposed for jobs or runs (the backend never writes them) · skill: backend-developer
- [X] T070 [US3] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/service/JobStatusService.kt` (`Clock`-based rules from data-model.md "Derived by the backend"; `listJobs(page,size)`, `listRuns(jobId,page,size)` throwing `NotFoundException("Job $jobId was not found", {resource: job, jobId})`) — making T066 pass · skill: backend-developer
- [X] T071 [P] [US3] Create DTOs in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/dto/`: `JobStatusResponse.kt`, `JobRunResponse.kt` (`id`, `status`, `startedAt`, `finishedAt`, `durationMs`, `counts {fetched,rejected,written}`, `failureReason`, `workerVersion`), `PageResponse.kt` (`items`, `page {number,size,totalElements,totalPages}`) and mappings · skill: backend-developer
- [X] T072 [US3] Create `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/controller/JobController.kt`: `GET /api/v1/jobs` (`page ≥ 0` default 0, `1 ≤ size ≤ 50` default 20) and `GET /api/v1/jobs/{jobId}/runs` (`jobId: UUID`, a malformed value → 400 with `#/jobId`, `1 ≤ size ≤ 20` default 20), validated with `@Validated` → 400 with `errors`; springdoc annotations matching contracts/openapi.yaml (`listJobs`, `listJobRuns`, tag `Jobs`, examples `JobsHealthy`, `JobsStaleAfterFailure`, `JobsNoRunsYet`, `HeartbeatRuns`, 400/401/404/500/503) · skill: backend-developer
- [X] T073 [US3] Extend `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/OpenApiExportIT.kt` to assert both `/jobs` paths, `JobStatus`, `JobRun`, `JobRunStatus`, `RunCounts`, `PageMetadata`; re-export and commit `hl-invest-backend/contracts/api.yaml` · skill: backend-developer

### Worker: tests ⚠️

- [X] T074 [US3] Run `make sync-schema` in `hl-invest-worker/` after T064 and commit `hl-invest-worker/schema/migrations/V1__create_users.sql` and `V2__create_jobs_and_job_runs.sql` (byte-identical to the backend's) · skill: python-backend-developer
- [X] T075 [P] [US3] Write `hl-invest-worker/tests/unit/service/job_run/test_job_run_service.py` (fakes for repository, lock and clock): lock not acquired → returns `SKIPPED`, nothing written; orphan `RUNNING` rows are marked `FAILED` "Interrupted before finishing" before the new run is inserted; success → `SUCCEEDED` with counts and `finished_at`; job raising `SystemException` → `FAILED` with its `safe_message`, no traceback text; unexpected exception → `FAILED` "Heartbeat failed: unexpected error"; cancellation → `FAILED` "Stopped by the platform" and re-raised; `failure_reason` truncated to 500 · skill: python-backend-developer
- [X] T076 [P] [US3] Write `hl-invest-worker/tests/unit/runner/test_cli.py`: `run heartbeat` dispatches; unknown job name → exit 2 with "Unknown job" before any DB connection; missing settings → exit 2 naming the variable; outcome → exit code mapping (`SUCCEEDED`/`SKIPPED` 0, `FAILED` 1, cancelled 143) per contracts/worker-cli.md · skill: python-backend-developer
- [X] T077 [P] [US3] Write worker integration tests in `hl-invest-worker/tests/integration/` against the Flyway-built schema: `test_heartbeat_run.py` (one run → one `SUCCEEDED` row, counts 0/0/0, `worker_version` from settings, summary log line `job_run_finished` with all fields); `test_overlap.py` (second run while the lock is held by another connection → `job_run_skipped`, exit 0, still one row); `test_orphans.py` (a pre-inserted `RUNNING` row → `FAILED` "Interrupted before finishing" + `orphan_runs_failed` log); `test_unknown_job_row.py` (CLI job registered but no `jobs` row → exit 2); `test_table_access.py` (statement capture via SQLAlchemy events during a run: only `jobs` read and `job_runs` written — research R-016) · skill: python-backend-developer

### Worker: implementation

- [X] T078 [P] [US3] Create `hl-invest-worker/src/model/domain/job.py` (`Job`: `name`, `display_name`, `stale_after`, `max_duration`) and `hl-invest-worker/src/model/domain/job_run.py` (`JobRunStatus` `RUNNING`/`SUCCEEDED`/`FAILED`, `RunCounts(fetched, rejected, written)` all `≥ 0`, `JobRun`, `RunOutcome` `SUCCEEDED`/`FAILED`/`SKIPPED`/`CANCELLED`), frozen pydantic, no SQLAlchemy · skill: python-backend-developer
- [X] T079 [US3] Create repositories (the only `sqlalchemy` imports): `hl-invest-worker/src/repository/job/job_repository.py` (`get(name) -> Job | None`, read-only), `hl-invest-worker/src/repository/job_run/job_run_entity.py`, `hl-invest-worker/src/repository/job_run/job_run_repository.py` (`fail_orphans(job_name, reason) -> int`, `start(job_name, worker_version) -> JobRun` committed immediately, `succeed(run_id, counts)`, `fail(run_id, reason)`), `hl-invest-worker/src/repository/job_run/advisory_lock.py` (async context manager on a dedicated connection: `pg_try_advisory_lock(hashtextextended('job:' || :name, 0))`, released on exit, `acquired` flag) · skill: python-backend-developer
- [X] T080 [US3] Create `hl-invest-worker/src/service/job_run/job_run_service.py`: `run(job_name, job_callable) -> RunOutcome` implementing contracts/worker-cli.md "Run lifecycle" steps 4–8 (lock → orphan sweep → start → execute → succeed/fail → log `job_run_started`/`job_run_finished`/`job_run_skipped`/`orphan_runs_failed`), and `hl-invest-worker/src/service/heartbeat/heartbeat_job.py` (`HeartbeatJob.__call__` waits `HEARTBEAT_DELAY_SECONDS` then returns `RunCounts(0, 0, 0)`; no external call, no other write) — making T075 and T077 pass · skill: python-backend-developer
- [X] T081 [US3] Create the runner in `hl-invest-worker/src/runner/`: `registry.py` (`{"heartbeat": HeartbeatJob}`), `dependencies.py` (composition root: settings → engine → repositories → services), `exit_codes.py` (0, 1, 2, 143), `cli.py` (`argparse`: `run <job-name>`; validate settings and job name first; check the `jobs` row exists; map outcome to exit code), and `hl-invest-worker/src/main.py` (`asyncio.run(cli.main(sys.argv[1:]))`, `sys.exit(code)`; dispose the engine on exit) — making T076 pass · skill: python-backend-developer
- [X] T082 [US3] Create `hl-invest-worker/.env.example` (exactly the variables in contracts/worker-cli.md "Environment", each with a one-line comment, placeholder values only) and run `make run JOB=heartbeat` against the backend's compose Postgres (after `./gradlew bootRun` applied V1–V2): exit 0 and a `SUCCEEDED` row · skill: python-backend-developer

### Frontend: Data status page

- [X] T083 [US3] Re-copy `hl-invest-backend/contracts/api.yaml` (after T073) to `hl-invest-frontend/contracts/api.yaml`, run `pnpm generate:api`, commit `hl-invest-frontend/app/lib/api-schema.d.ts` · skill: frontend-developer
- [X] T084 [US3] Add to `hl-invest-frontend/app/lib/data.ts`: `fetchJobStatuses()` → `GET /api/v1/jobs?size=50`, `fetchJobRuns(jobId)` → `GET /api/v1/jobs/{jobId}/runs?size=20` (the `id` from `fetchJobStatuses()`), both returning generated types; extend `hl-invest-frontend/app/lib/data.test.ts` (MSW: paths, query, bearer, parsed results) · skill: frontend-developer
- [X] T085 [P] [US3] Add to `hl-invest-frontend/app/lib/format.ts` + tests: `formatDuration(ms)` → "812 ms" / "4 s" / "1 min 12 s"; `staleMessage(staleAfter)` → "No successful run in the last 48 hours" from `PT48H`; `jobDisplayState(job)` implementing the contracts/web-routes.md "Data status: display rules" table exactly (no runs / no runs + stale / running / succeeded / failed / timed out / stale) · skill: frontend-developer
- [X] T086 [P] [US3] Create `hl-invest-frontend/app/ui/local-time.tsx` (`'use client'`; renders `<time dateTime={iso}>` with the UTC value + "UTC" on the server and, after hydration, `Intl.DateTimeFormat` in the browser zone with `timeZoneName: 'short'`, research R-019) + `local-time.test.tsx` (formats in a forced `TZ`, keeps `dateTime`) · skill: frontend-developer
- [X] T087 [P] [US3] Create `hl-invest-frontend/app/ui/data-status/run-status-badge.tsx` (text badges "Running", "Succeeded", "Failed", "Timed out"; colour plus text) and `stale-badge.tsx` ("Stale", never a healthy colour) with tests · skill: frontend-developer
- [X] T088 [P] [US3] Create `hl-invest-frontend/app/ui/data-status/job-panel.tsx` (job name; status/stale badges; latest run start, finish, duration, counts; failure reason; "Last successful run"; "No runs yet"; all times via `LocalTime`) + `job-panel.test.tsx` covering every display-rule row using the openapi examples as fixtures · skill: frontend-developer
- [X] T089 [P] [US3] Create `hl-invest-frontend/app/ui/data-status/runs-table.tsx` (accessible table, caption "Recent runs", newest first: started, finished, duration, status, fetched/rejected/written, reason; empty state "No runs yet") + `runs-table.test.tsx`, and `DataStatusSkeleton` in `hl-invest-frontend/app/ui/skeletons.tsx` · skill: frontend-developer
- [X] T090 [US3] Create `hl-invest-frontend/app/(protected)/data-status/page.tsx` (metadata `title: 'Data status'`, `robots: { index: false, follow: false }`; async section calling `fetchJobStatuses()` then `fetchJobRuns(name)` per job in parallel, inside `<Suspense fallback={<DataStatusSkeleton/>}>`) and `hl-invest-frontend/app/(protected)/data-status/loading.tsx` · skill: frontend-developer
- [X] T091 [US3] Write `hl-invest-frontend/e2e/data-status.spec.ts` (local stack; rows seeded with SQL through `docker compose --project-directory "$BACKEND_DIR" exec -T postgres psql` in a fixture, `BACKEND_DIR` defaulting to `../hl-invest-backend`, cleaned after; runs the same way locally and in the T011 CI job): no runs → "No runs yet"; succeeded run → **Succeeded**, counts 0, time with a zone label; failed latest + older success → **Failed** with reason and "Last successful run"; running → **Running**, no finish; `RUNNING` 2 h old → **Timed out**; success 3 days ago → **Stale**; 25 runs → 20 rows newest first; page loads < 2 s (SC-007 loose) · skill: frontend-developer

**Checkpoint**: US3's independent test passes locally; all three gates green.

---

## Phase 6: User Story 4 — Sign out (Priority: P2)

**Goal**: "Sign out" on every protected page ends the session in the app and Auth0 and lands on `/`.

**Independent Test**: Sign in, sign out → `/`; Back shows nothing protected; `/home` asks to sign
in; Auth0 asks for credentials again.

- [X] T092 [P] [US4] Create `hl-invest-frontend/app/ui/sign-out-link.tsx` (`<a href="/auth/logout">Sign out</a>`) + `sign-out-link.test.tsx` · skill: frontend-developer
- [X] T093 [US4] Fill the Sign out slot in `hl-invest-frontend/app/ui/nav.tsx` with `SignOutLink` so `/home` and `/data-status` both show it (FR-009); update `nav.test.tsx` · skill: frontend-developer
- [X] T094 [US4] In `hl-invest-frontend/app/lib/auth0.ts` make logout end the Auth0 session (OIDC RP-initiated logout) and return to `APP_BASE_URL`; confirm the dev tenant's Allowed Logout URLs (T048) · skill: frontend-developer
- [X] T095 [US4] Write `hl-invest-frontend/e2e/sign-out.spec.ts`: sign out from `/data-status` → `/` with **Sign in**; Back shows no protected content; `/home` → login; sign-in shows the credentials form; protected responses had `Cache-Control: private, no-cache, no-store` · skill: frontend-developer

**Checkpoint**: US4 passes on its own; earlier e2e specs still green.

---

## Phase 7: User Story 5 — Failures are handled gracefully (Priority: P2)

**Goal**: Cancelled sign-in, expired session, API 401, API down/slow and unknown URLs end in a
friendly message or a sign-in redirect on both protected pages.

**Independent Test**: Cancel login → landing notice; stop the backend → "Something went wrong" +
Try again on `/home` and `/data-status`, which recovers; `/nope` → not-found.

### Tests for User Story 5 ⚠️

- [X] T096 [P] [US5] Extend `hl-invest-frontend/app/lib/data.test.ts`: 401 from each function → `redirect('/auth/login?returnTo=/home')` or `…/data-status` (mock `next/navigation`); 500, timeout, connection refused → throws · skill: frontend-developer
- [X] T097 [P] [US5] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/error/ServiceUnavailableIT.kt`: with the database unavailable (repository mock throwing `CannotGetJdbcConnectionException`/`DataAccessResourceFailureException`), `PUT /api/v1/users/me` and `GET /api/v1/jobs` → 503 `service-unavailable`, fixed detail, no internals · skill: backend-developer

### Implementation for User Story 5

- [X] T098 [US5] Map `CannotGetJdbcConnectionException`, `DataAccessResourceFailureException`, `CannotCreateTransactionException` to 503 in `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/error/GlobalExceptionHandler.kt`, logging the cause against `traceId` · skill: backend-developer
- [X] T099 [US5] Add the `onCallback` error branch in `hl-invest-frontend/app/lib/auth0.ts` (any callback error → `/?signin=failed`) with `hl-invest-frontend/app/lib/auth0.test.ts` for both branches · skill: frontend-developer
- [X] T100 [P] [US5] Create `hl-invest-frontend/app/ui/landing/sign-in-notice.tsx` (`role="status"`, `aria-live="polite"`, "Sign-in did not complete. You can try again.") + test; render it from `hl-invest-frontend/app/page.tsx` when `searchParams.signin === 'failed'` · skill: frontend-developer
- [X] T101 [US5] Update `hl-invest-frontend/app/lib/data.ts`: `UnauthenticatedError` → `redirect('/auth/login?returnTo=<page>')` (`/home` for the profile, `/data-status` for job calls); let `ApiError` and `ApiUnavailableError` propagate · skill: frontend-developer
- [X] T102 [P] [US5] Create `hl-invest-frontend/app/ui/error-panel.tsx` (`'use client'`: "Something went wrong", **Try again** → `reset()` + `router.refresh()`, optional "Reference: <digest>", no status or stack) + test, used by `hl-invest-frontend/app/(protected)/home/error.tsx` and `hl-invest-frontend/app/(protected)/data-status/error.tsx` · skill: frontend-developer
- [X] T103 [P] [US5] Create `hl-invest-frontend/app/global-error.tsx` (own `<html>`/`<body>`, same friendly message) · skill: frontend-developer
- [X] T104 [P] [US5] Create `hl-invest-frontend/app/not-found.tsx` (title "Not found", `robots: { index: false }`, link to `/`) + `not-found.test.tsx` · skill: frontend-developer
- [X] T105 [US5] Write `hl-invest-frontend/e2e/failures.spec.ts` (SC-008): `/auth/callback?error=access_denied` → landing notice; backend stopped → both protected pages show "Something went wrong" without stack/status text; backend restored → Try again recovers; expired session → login and back · skill: frontend-developer
- [X] T106 [P] [US5] Write `hl-invest-frontend/e2e/not-found.spec.ts`: `/nope` signed out and in → not-found with a working link, HTTP 404 · skill: frontend-developer

**Checkpoint**: All failure paths covered; US1–US4 still green.

---

## Phase 8: User Story 6 — Operator deploys all three services and sees them healthy (Priority: P2)

**Goal**: Health endpoints, worker stop/failure behaviour, hardened images for all three services,
and onboarding through release workflow → ghcr → hl-helm → Argo CD, with the worker as a CronJob.

**Independent Test**: After the hl-helm merges, Argo CD shows `hl-invest` Synced/Healthy, the app
loads at `https://invest.<domain>/`, a manual job creates a run visible on Data status, and a
second concurrent job is skipped (quickstart §6).

### Tests for User Story 6 ⚠️

- [X] T107 [P] [US6] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/HealthIT.kt` (`/healthz`, `/readyz` → 200 `{"status":"UP"}`, no token, no details) and `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/ReadinessIT.kt` (SC-009: own Postgres container; stop → `/readyz` 503 within 30 s while `/healthz` 200; start → 200 within 30 s, Awaitility) · skill: backend-developer
- [X] T108 [P] [US6] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/ApiDocsDisabledIT.kt`: with `SPRINGDOC_API_DOCS_ENABLED=false` and `SPRINGDOC_SWAGGER_UI_ENABLED=false`, `/api/v3/api-docs` with a valid token → 404 problem (research R-006) · skill: backend-developer
- [X] T109 [P] [US6] Write `hl-invest-frontend/app/healthz/route.test.ts` and `hl-invest-frontend/app/readyz/route.test.ts` (200 `{"status":"UP"}`) · skill: frontend-developer
- [X] T110 [P] [US6] Write worker integration tests: `hl-invest-worker/tests/integration/test_interruption.py` (start a run with `HEARTBEAT_DELAY_SECONDS=30` as a subprocess, send SIGTERM after the `job_run_started` log → exits 143 within 30 s, row `FAILED` "Stopped by the platform"; `kill -9` variant leaves `RUNNING`, next run sweeps it) and `hl-invest-worker/tests/integration/test_db_unavailable.py` (unreachable host → exit 1 within 10 s, a log line naming the failure without the password, no row) · skill: python-backend-developer

### Implementation for User Story 6

- [X] T111 [US6] Configure backend health in `hl-invest-backend/src/main/resources/application.yaml` (research R-008): exposure `health`, probes enabled, `show-details: never`, `show-components: never`, liveness additional path `server:/healthz`, readiness additional path `server:/readyz`, readiness `include: readinessState,db` · skill: backend-developer
- [X] T112 [P] [US6] Create `hl-invest-frontend/app/healthz/route.ts` and `hl-invest-frontend/app/readyz/route.ts` (`Response.json({ status: 'UP' })`, `dynamic = 'force-dynamic'`, no backend call) · skill: frontend-developer
- [X] T113 [US6] Create `hl-invest-worker/src/runner/signals.py`: install SIGTERM/SIGINT handlers on the event loop that cancel the run task; `job_run_service` records `FAILED` "Stopped by the platform" within a 20 s budget and the CLI exits 143 — making T110 pass · skill: python-backend-developer
- [X] T114 [US6] Containerize the backend with `hl-containerize` in `hl-invest-backend/` (`Dockerfile`, `.dockerignore` per hl-budget R-015: pinned `eclipse-temurin:21-jdk` build with `./gradlew bootJar -x check`, pinned `eclipse-temurin:21-jre` runtime by version + digest, `USER 10001:10001`, `EXPOSE 8080`, `JAVA_TOOL_OPTIONS=-Djava.io.tmpdir=/tmp`, exec-form `ENTRYPOINT`). Proof under `--read-only --tmpfs /tmp --user 10001:10001 --cap-drop ALL --security-opt no-new-privileges`: `/healthz` 200, `/readyz` 503 without DB, `docker stop` < 10 s · skill: homelab:hl-containerize
- [X] T115 [P] [US6] Containerize the frontend with `hl-containerize` in `hl-invest-frontend/` (`templates/Dockerfile.node` adapted to pnpm + standalone; pinned `node:22-alpine`; `USER 10001:10001`; `PORT=8080 HOSTNAME=0.0.0.0`; `CMD ["node","server.js"]`). Same proof; tmpDirs `[/tmp, /app/.next/cache]` · skill: homelab:hl-containerize
- [X] T116 [P] [US6] Containerize the worker with `hl-containerize` in `hl-invest-worker/` from the skill's multi-stage Dockerfile (uv builds the venv; pinned `python:3.15-slim-trixie` runtime by version + digest; `USER 10001:10001`; no `EXPOSE`; `WORKDIR /app/src`; `ENTRYPOINT ["python", "-m", "main"]`; no `alembic.ini`, no `.env`). Proof per contracts/deployment.md "Hardened runtime": `… run heartbeat` against local Postgres exits 0 and writes one row; `docker stop` mid-run (delay 60) exits within 30 s leaving a `FAILED` row; tmpDirs `[/tmp]` · skill: homelab:hl-containerize
- [X] T117 [US6] Gate and merge: all three gates green locally and in CI (worker `schema-drift` job green once the backend PR is merged first); open PRs `001-platform-foundation` → `main` in each repo; **ask the user before merging**, backend first · skill: none
- [X] T118 [US6] Onboard the backend with `hl-onboard-service` from `hl-invest-backend/`: app `hl-invest`, service `backend`, image `hl-invest-backend`; writes `hl-invest-backend/homelab.yaml` and the unchanged `hl-invest-backend/.github/workflows/release.yaml`; opens the hl-helm PR creating `~/Documents/Projects/hl-helm/charts/apps/hl-invest/` (`Chart.yaml`, `values.yaml`, `values.schema.json`, `README.md`, `ci/default-values.yaml`, `templates/namespace.yaml`, `templates/backend.yaml`) with the `backend` block from contracts/deployment.md and `- {name: hl_invest, namespace: hl-invest}` in `~/Documents/Projects/hl-helm/bootstrap/values/postgres.yaml` · skill: homelab:hl-onboard-service
- [X] T119 [US6] Onboard the frontend with `hl-onboard-service` from `hl-invest-frontend/`: `frontend` block and `templates/frontend.yaml` per contracts/deployment.md (same host `invest.<domain>` at `/`; secrets `auth0` and `tls`; `ingress.tls.secretName: hl-invest-frontend-tls` on **both** ingresses); writes `hl-invest-frontend/homelab.yaml` and the release workflow · skill: homelab:hl-onboard-service
- [X] T120 [US6] Onboard the worker with `hl-onboard-service` from `hl-invest-worker/`: `worker` block and `~/Documents/Projects/hl-helm/charts/apps/hl-invest/templates/worker.yaml` as a CronJob via `hl-common.build` + `hl-common.podSpec` (chart-recipes §8) with `schedule` `0 6 * * *`, `timeZone: Etc/UTC`, `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 600`, `successfulJobsHistoryLimit: 3`, `failedJobsHistoryLimit: 3`, job `backoffLimit: 0`, `activeDeadlineSeconds: 3600`, `restartPolicy: Never`, `terminationGracePeriodSeconds: 30`, `args: ["run", "heartbeat"]`, env `DATABASE_HOST`/`DATABASE_PORT`/`DATABASE_NAME=hl_invest` and `WORKER_VERSION` from `.Values.worker.workload.image.tag`, Postgres credentials keys `{username: DATABASE_USERNAME, password: DATABASE_PASSWORD}`, exec probes `["true"]`, 256Mi, tmpDirs `[/tmp]`; render with `helm template` and check; bump chart version, `helm-docs`, `scripts/validate.sh`; writes `hl-invest-worker/homelab.yaml` and the release workflow (research R-015) · skill: homelab:hl-onboard-service
- [X] T121 [US6] Operator checklist (ask the user; never write secrets yourself): Auth0 **prod** tenant per quickstart §1 with `https://invest.<domain>` URLs; make the three ghcr packages public; Vault `kv/apps/hl-invest/frontend` and `kv/apps/hl-invest/tls`; merge the hl-helm PRs (backend first); `bootstrap/install.sh --only postgres`; internal DNS for `invest.<domain>` on home and VPN resolvers; `HL_HELM_TOKEN` in all three repos · skill: none — Done 2026-12-09, with one deviation: the owner chose to keep the **dev** tenant (`hl-invest.ca.auth0.com`) for the deployed app; a prod tenant is a later config change through `hl-service-config`. Packages public; Vault `kv/apps/hl-invest/frontend` written; no TLS secret or DNS step (wildcard `*.valyalkin.com`); hl-helm #37–#39 merged; `install.sh --only postgres` run. `HL_HELM_TOKEN` not set yet (optional).
- [X] T122 [US6] Verify with `hl-deploy-status` for `hl-invest/backend`, `hl-invest/frontend`, `hl-invest/worker`, then run quickstart §6 (manual job, concurrent job skipped, readiness, HTTPS, outside-network check) and record results; fix chart issues through `hl-service-config` · skill: homelab:hl-deploy-status

**Checkpoint**: `hl-invest` Synced/Healthy; Data status shows a run from the cluster (SC-004).

---

## Phase 9: User Story 7 — Developer runs everything locally (Priority: P3)

**Goal**: Documented local setup for all three services; every setting documented; no secrets.

**Independent Test**: On a clean checkout, follow the READMEs: sign in locally, run the worker once,
see the run on Data status in under 45 minutes (SC-010); a missing setting fails naming it.

- [X] T123 [P] [US7] Write `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/config/InvestPropertiesTest.kt` (`ApplicationContextRunner`: each missing `invest.auth.*` fails naming it) · skill: backend-developer
- [X] T124 [P] [US7] Create `hl-invest-backend/.env.example` (exactly the backend variables in contracts/deployment.md, commented, placeholders only) · skill: backend-developer
- [X] T125 [P] [US7] Create `hl-invest-frontend/.env.example` (exactly the frontend variables in contracts/deployment.md, commented, placeholders, no `NEXT_PUBLIC_*`) · skill: frontend-developer
- [X] T126 [P] [US7] Write `hl-invest-backend/README.md` (prerequisites, Auth0 dev pointer incl. `auth0/`, `.env`, `./gradlew bootRun --args='--spring.profiles.active=local'`, gate, health/OpenAPI URLs, contract export, "migrations here are the only schema source; the worker copies them") · skill: backend-developer
- [X] T127 [P] [US7] Write `hl-invest-frontend/README.md` (prerequisites, `.env.local`, `AUTH0_SECRET=$(openssl rand -hex 32)`, `pnpm install && pnpm dev`, regenerating types, gates, Playwright against the dev tenant and seeded job rows) · skill: frontend-developer
- [X] T128 [P] [US7] Write `hl-invest-worker/README.md` (prerequisites, no HTTP and no Alembic by design, `make sync-schema`, `.env`, `make run JOB=heartbeat`, exit codes, `make check`, how a new job is added: backend migration row + registry entry) · skill: python-backend-developer
- [X] T129 [US7] Run quickstart §2 and §4 on a clean checkout of all three worktrees, record results, fix README gaps · skill: none

**Checkpoint**: Local setup reproducible; no real secrets in any repo.

---

## Phase 10: Polish & Cross-Cutting Concerns

- [X] T130 [P] Contract freshness: diff `hl-invest-backend/contracts/api.yaml` against `specs/001-platform-foundation/contracts/openapi.yaml` (paths, codes, schemas, enums, examples, URNs); re-copy to `hl-invest-frontend/contracts/api.yaml` and confirm `pnpm generate:api && git diff --exit-code app/lib/api-schema.d.ts` is clean · skill: frontend-developer
- [X] T131 [P] Schema freshness: `diff -r hl-invest-worker/schema/migrations hl-invest-backend/src/main/resources/db/migration` is empty · skill: none
- [X] T132 [P] Scope check (FR-036): grep all three repos for companies, prices, fundamentals, scores, valuations, watchlists, journal, settings pages, provider clients (`EDGAR`, `EODHD`, `FRED`, `Frankfurter`) or FastAPI/Alembic in the worker; remove anything found; confirm the only business endpoints are the three in contracts/openapi.yaml · skill: none
- [X] T133 Run all gates: `./gradlew check`; `pnpm typecheck && pnpm lint && pnpm test && pnpm build && pnpm e2e`; `make check`; gitleaks green in all three CIs · skill: none
- [X] T134 Run quickstart §6 journeys on the deployed app and start the 7-day observation (§7, SC-005); log any failure as a new task before calling the feature done; update `docs/roadmap.md` row 001 status · skill: none — Done 2026-12-09, with one deviation: the owner declared the feature done before the 7-day observation finished. Journeys on the deployed app pass (validation.md). The observation of the daily 06:00 UTC run (SC-005) continues after merge, starting 2026-12-10; a failed run becomes a new task in a later feature.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (1)**: T001 → T002 → T003, then the three scaffold tracks in parallel.
- **Foundational (2)**: after Setup — **blocks all stories**. Backend, frontend and worker core run in parallel.
- **US1 (3)**: after Foundational; backend half (T034–T047) before frontend half (T049–T056); T048 (Auth0 tenant) blocks T056.
- **US2 (4)**: after Foundational; `SecurityIT` (T057) needs T018/T020 and T045; frontend part needs T023/T024; e2e T063 needs `/home` (US1) and `/data-status` (US3) — run it after US3 if US3 is not done yet, else limit it to `/home`.
- **US3 (5)**: after Foundational and US1's T039 (V1 must exist before V2) and T046 (export test to extend). Inside: T064 → T074 (sync) → worker tests/impl; T064 → T066–T073 → T083 → frontend.
- **US4 (6)**: after US1 (nav in Foundational, pages in US1).
- **US5 (7)**: after US1 and US3 (`data.ts` functions) and US2's T061 (for T099).
- **US6 (8)**: health tests/impl (T107–T113) need only Foundational (+ US3 runner for T110/T113); containers after; T117 merge after all P1/P2 stories; onboarding T118 → T119 → T120 → T121 → T122.
- **US7 (9)**: after Foundational; T129 after US1 and US3.
- **Polish (10)**: last.

### User Story Dependencies

```text
Setup ─▶ Foundational ─┬─▶ US1 (P1, MVP) ─┬─▶ US3 (P1) ─┬─▶ US5 (P2)
                       │                  ├─▶ US4 (P2)  │
                       ├─▶ US2 (P1) ──────┘             │
                       ├─▶ US6 health/containers ───────┴─▶ merge (T117) ─▶ onboard ─▶ verify
                       └─▶ US7 (P3)
```

### Within Each User Story

- Tests first, failing; then migration → domain → repository → service → controller → contract
  export → frontend types → data function → UI → e2e. For the worker: schema sync → domain →
  repository → service → runner.
- Files edited by several tasks, in order, never in parallel: `auth0.ts` (T023, T061, T094, T099),
  `app/page.tsx` (T055, T100), `nav.tsx` (T028, T093), `data.ts` (T051, T084, T101),
  `format.ts` (T050, T085), `OpenApiExportIT.kt` (T046, T073), `SchemaValidationIT.kt` (T034, T065),
  `application.yaml` (T006, T017, T111).

### Parallel Opportunities

- Setup: backend (T004–T007), frontend (T008–T011) and worker (T012–T014) tracks in parallel.
- Foundational: T016, T017, T019 together; T022, T025, T026, T027 together; T029, T030, T031 together.
- US1: tests T034–T038 together; T040, T044, T047 together; T050, T052, T053 together.
- US3: T065–T067 together; T075–T077 together; T085–T089 together; backend and worker tracks in parallel after T064/T074.
- US5: T096, T097 together; T100, T102–T104, T106 together.
- US6: T107–T110 together; T114–T116 together.
- US7: T123–T128 all together.

---

## Parallel Example: User Story 3

```bash
# Backend tests, after V2 (T064):
Task: "SchemaValidationIT jobs/job_runs checks in hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/repository/SchemaValidationIT.kt"
Task: "JobStatusServiceTest in hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/service/JobStatusServiceTest.kt"
Task: "JobControllerIT in hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/controller/JobControllerIT.kt"

# Worker tests, after schema sync (T074), alongside the backend:
Task: "test_job_run_service.py in hl-invest-worker/tests/unit/service/job_run/"
Task: "test_cli.py in hl-invest-worker/tests/unit/runner/"
Task: "integration tests in hl-invest-worker/tests/integration/"

# Frontend leaves, after types are regenerated (T083):
Task: "local-time.tsx in hl-invest-frontend/app/ui/"
Task: "run-status-badge.tsx + stale-badge.tsx in hl-invest-frontend/app/ui/data-status/"
Task: "job-panel.tsx in hl-invest-frontend/app/ui/data-status/"
Task: "runs-table.tsx in hl-invest-frontend/app/ui/data-status/"
```

## Parallel Example: User Story 6

```bash
Task: "Containerize hl-invest-backend (hl-containerize)"
Task: "Containerize hl-invest-frontend (hl-containerize)"
Task: "Containerize hl-invest-worker (hl-containerize)"
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. Phase 1 Setup → Phase 2 Foundational.
2. Phase 3 US1: backend contract first, then frontend.
3. **Stop and validate**: sign in locally, see profile with base currency; gates green.

### Incremental Delivery

1. Setup + Foundational → foundation ready.
2. US1 → sign in, see profile (MVP).
3. US2 → protection proven.
4. US3 → worker + Data status: the roadmap's "a no-op job runs and its last run shows" (P1 set complete).
5. US4 + US5 → sign-out and failure paths.
6. US6 → containers, merge, onboard all three, verify on the cluster.
7. US7 → local docs (can run alongside US4–US6).
8. Polish, then the 7-day observation.

Constitution "done" for this feature: P1 + P2 stories, all gates green, hardened containers
proven, Argo CD healthy, the CronJob producing runs (US6).

---

## Notes

- [P] tasks touch different files and depend on nothing unfinished.
- `skill: none` tasks that say "ask the user" are operator steps: stop, ask, wait.
- Never write real secrets; Auth0 test-user credentials for Playwright come from local env and CI
  secrets only.
- Merging to `main` in a service repo releases it. Ask first; backend before worker (the worker's
  schema-drift check reads the backend's `main`).
