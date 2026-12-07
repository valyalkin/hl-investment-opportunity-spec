<!--
Sync Impact Report
- Version change: 1.0.1 → 1.1.0 (MINOR: worker runtime guidance named and its quality gate
  materially tightened to match the Python skill; resolves TODO(PYTHON_SKILL_NAME))
- History: (unfilled template) → 1.0.0 (2026-12-04); 1.0.0 → 1.0.1 (2026-12-04, PATCH)
- Modified principles:
  - IV. Separate Services, Contract-First API: no title change; states that the worker runs no
    schema-migration tool of its own (no Alembic)
  - VI. Tests and Quality Gates: no title change; Worker gate now `make check` with 90% overall
    line+branch and 80% line per package (was 80% line); integration tests run against the
    schema built by the backend's Flyway migrations
- Modified sections: Technology & Platform Constraints (Worker line names
  `python-backend-developer`, lists what the worker adopts and what it leaves out);
  Governance (runtime guidance names `python-backend-developer`)
- Added sections: none
- Removed sections: none
- Templates: plan/spec/tasks templates read the constitution at runtime; not modified here.
- Deferred TODOs: none
-->

# HL Investment Opportunity Constitution

## Core Principles

### I. Spec-Driven, Foundation-First Delivery

- Every feature MUST start as a Spec Kit specification (`/speckit-specify`), followed by a plan
  and tasks, before code is written.
- The first feature MUST deliver the platform foundation only: a running backend, a running
  frontend, a runnable worker skeleton, and Auth0 login wired end to end. It MUST NOT contain
  scoring, valuation or screening logic.
- Each later feature MUST be an independently deployable, user-visible increment that builds on
  a working foundation.

Rationale: proving the skeleton (build, auth, deploy, scheduled job) first keeps later
investment features small and stops infrastructure problems from hiding inside domain work.

### II. Decision Support, Not Advice

- The application narrows and explains candidates; the buy, sell and sizing decision is always
  the user's. It MUST NOT place orders, connect to a brokerage account, or hold brokerage
  credentials.
- Every candidate, score or valuation shown MUST be explainable: the user MUST be able to see the
  inputs, the formula or rule applied, and the as-of date of each input.
- Every screen that ranks or values securities MUST carry a visible "not financial advice"
  notice.
- Estimates (intrinsic value, margin of safety, expected returns) MUST be presented as ranges or
  with their key assumptions, never as a single unqualified number.
- Thresholds and weights used for scoring MUST be stored as named, versioned configuration, not
  scattered literals, so that a result can be traced to the rule set that produced it.

Rationale: a tool that influences real money decisions must make its reasoning inspectable,
so the user can disagree with it, and must never act on the user's behalf.

### III. Trustworthy, Point-in-Time Data

- Every stored market or fundamental datum MUST record its source (e.g. `EDGAR`, `EODHD`,
  `FRED`), the period it describes, and when it was retrieved or filed.
- Calculations MUST use only data that was available at the evaluated date (no look-ahead).
  Backtests and historical views MUST respect filing/publication dates, not period-end dates.
- Missing, stale or failed-validation data MUST be surfaced (flagged in the result and on screen),
  never silently filled, guessed or defaulted to zero. Staleness thresholds MUST be defined per
  data type.
- Ingestion MUST be idempotent and re-runnable: re-ingesting the same period MUST NOT create
  duplicates or change results for unchanged inputs.
- Data providers' terms and rate limits MUST be respected (e.g. SEC's contact User-Agent and
  request rate). Development and tests MUST use recorded/replayed responses, not live providers.
- Results MUST be reproducible: the same inputs and rule-set version MUST yield the same scores.

Rationale: an investment signal is only as good as its data; look-ahead bias and silently
patched gaps produce confident, wrong answers.

### IV. Separate Services, Contract-First API

- The system consists of separately deployable services, one service per repository: a
  **frontend** (Next.js App Router, TypeScript), a **backend** (Kotlin, Spring Boot) and a
  **worker** (Python) that ingests data and computes scores on a schedule.
- The backend owns user data, business rules exposed to users, and the HTTP contract. It renders
  no UI and holds no session.
- The worker has no HTTP API for users. It writes only to the ingestion and analytics tables the
  plan assigns to it and MUST NOT write user-owned data (watchlists, journal, settings).
- The database schema has a single owner: Flyway migrations in the backend repository. The
  worker MUST NOT run its own DDL and MUST NOT carry a migration tool of its own (no Alembic).
  A table the worker needs is added by a backend migration first.
- The frontend renders UI and calls the backend from the server. It MUST NOT contain a database
  client, ORM, SQL, or business rules, and it is not a proxy/aggregation BFF. It MUST NOT call
  data providers directly.
- The backend's published OpenAPI document is the single contract. Frontend API types MUST be
  generated from it, never hand-written.
- Every backend error MUST be an RFC 9457 `application/problem+json` response with a stable
  `type` URN and a `traceId`; a 5xx MUST NOT leak internals.
- The shape of the contract (versioning, resources, methods, payloads) is governed by
  Principle IX.

Rationale: a generated contract prevents silent drift between services, and a single owner per
table and per schema keeps rules in one place.

### V. Secure by Default (Auth0)

- Authentication MUST use Auth0. The frontend keeps the session in an encrypted HttpOnly cookie;
  access tokens MUST stay server-side and never reach browser JavaScript.
- The backend MUST validate the Auth0 JWT (issuer, audience, signature) on every request except
  the health endpoints, and MUST trust nothing else from the caller.
- Every piece of user data (watchlists, journal entries, positions, settings) MUST be scoped to
  the authenticated user (Auth0 `sub`); a request MUST NOT be able to read or change another
  user's data. Shared market data is read-only to users.
- Secrets, including data-provider API keys and AI API keys, MUST arrive only as environment
  variables synced from Vault. No secret may be committed, baked into an image, passed as a build
  arg, written to logs, or placed in Helm values.
- Authenticated routes MUST be excluded from indexing (`robots: noindex`, not in the sitemap).

Rationale: personal portfolio intentions and paid API keys are reachable over the network;
token custody and per-user scoping are the minimum bar.

### VI. Tests and Quality Gates (NON-NEGOTIABLE)

- Tests ship with the code. A change without tests is not done.
- Frontend: TypeScript `strict`, no `any`/`@ts-ignore`; unit tests for components, utils and data
  functions; a Playwright spec for every new user-visible flow. Gate:
  `pnpm typecheck && pnpm lint && pnpm test`.
- Backend: Kotlin with warnings as errors; unit and integration tests against real Postgres via
  Testcontainers (no H2); coverage floor of 80% line / 75% branch overall and 75% line per
  package. Gate: `./gradlew check`.
- Worker: Python managed with `uv`; `ruff` (lint + format) and `mypy --strict` clean; unit and
  integration tests on `pytest`, the integration tests against real Postgres via Testcontainers
  with the schema built by the backend's Flyway migrations (never a hand-written copy, never
  SQLite) and with recorded provider responses; coverage floor of 90% line+branch overall and
  80% line per package. Gate: `make check` (ruff check, ruff format --check, mypy --strict,
  pytest, coverage gates).
- Every scoring, valuation or screening formula MUST have golden tests: fixed, hand-checked
  inputs with expected outputs, including edge cases (missing data, negative earnings, currency
  mismatch).
- The gate for each touched service MUST pass locally and in CI before work is reported finished
  or merged.

Rationale: a single developer has no reviewer safety net; automated gates are the reviewer, and
a silently wrong formula is the costliest bug this system can have.

### VII. Homelab-Ready Operations

Every service MUST satisfy the homelab service contract from day one:

- Container: multi-stage Dockerfile, pinned base images (never `latest`), runs as UID/GID 10001
  non-root, read-only root filesystem with writes only to declared tmp dirs, no capabilities.
- HTTP services: one port above 1024 (8080 by default, honouring `PORT`); `GET /healthz`
  (liveness, no dependency checks) and `GET /readyz` (fails while a required dependency such as
  Postgres is unreachable).
- Worker: runs as a Kubernetes CronJob (or a Job triggered by one); exits non-zero on failure;
  `concurrencyPolicy: Forbid` so runs never overlap; each run logs a summary (records fetched,
  rejected, scored) and records its outcome so the dashboard can show the last successful run.
- When frontend and backend share a hostname, the frontend serves `/` and the backend serves its
  routes under `/api`.
- Configuration via environment variables only; `.env.example` documents them with no real
  values. Logs go to stdout/stderr. Clean shutdown on SIGTERM within 30 seconds.
- Database schema is owned by Flyway migrations (`ddl-auto: validate`); applied migrations are
  immutable.
- Deployment flows through the release workflow → ghcr.io image → hl-helm PR → Argo CD. No manual
  `kubectl apply` for application workloads.

Rationale: meeting the contract while building avoids rework at onboarding and keeps Argo CD's
health status truthful.

### VIII. Simplicity at Personal Scale

- Design for a small number of users on a single homelab cluster. Do not add queues, caches,
  extra services or multi-region concerns until a spec shows a concrete need.
- Any added complexity (a new service, dependency or infrastructure component) MUST be justified
  in the plan's complexity tracking.
- Any recurring cost (paid data tier, AI API usage) MUST be stated in the plan with an expected
  monthly amount, and the feature MUST work, in degraded form, without it.
- AI/LLM components come after the rule-based pipeline works end to end; an AI output MUST NOT be
  the sole basis of a score or ranking.

Rationale: every moving part and every subscription is something one person has to operate
and pay for.

### IX. Versioned, Consistent API Design

**Versioning**

- Every business endpoint MUST carry a major version in its path: `/api/v{N}/...` (starting at
  `/api/v1`). Only the operational endpoints (`/healthz`, `/readyz`) and the OpenAPI/Swagger
  documents are unversioned.
- Within a version, changes MUST be backward compatible: adding optional request fields, new
  response fields, new endpoints or new optional query parameters is allowed.
- A breaking change (removing or renaming a field or endpoint, changing a type, making an
  optional field required, changing status codes or error `type` URNs) MUST ship as a new major
  version (`/api/v{N+1}`). The previous version MUST keep working until the frontend no longer
  calls it.
- A deprecated version or endpoint MUST be marked `deprecated` in OpenAPI and send `Deprecation`
  and `Sunset` response headers.

**Resources and methods**

- URLs name resources, not actions: plural nouns in kebab-case (`/api/v1/companies/{id}`),
  nested at most one level (`/api/v1/companies/{id}/quality-scores`). No verbs in paths; an
  operation that is not CRUD is modelled as a sub-resource.
- HTTP methods MUST follow their semantics: `GET` is safe and never changes state; `PUT` and
  `DELETE` are idempotent; `PATCH` is a partial update; `POST` creates.
- Status codes MUST be precise: `200` read/update, `201` create with a `Location` header, `204`
  no body, `400` malformed request, `401` missing/invalid token, `403` authenticated but not
  allowed, `404` not found (also for another user's resource, so existence is not leaked),
  `409` conflict, `422` validation or business-rule failure.

**Payloads**

- JSON with `camelCase` field names. Timestamps are ISO 8601 in UTC (`2026-10-25T09:15:00Z`),
  calendar dates are `YYYY-MM-DD`, identifiers are opaque strings (UUIDs), never database
  sequence numbers.
- Money and prices are an object with an exact amount and an ISO 4217 currency, e.g.
  `{ "amount": "182.35", "currency": "USD" }` (amount as a decimal string, never a JSON float).
  Converted amounts MUST state the FX rate source and date used.
- Ratios and percentages are decimal strings expressed as fractions (`"0.35"` for 35%), with the
  unit documented in OpenAPI.
- Securities are identified by exchange and ticker (e.g. `{ "exchange": "XNAS", "ticker": "MSFT" }`,
  exchange as ISO 10383 MIC), never by a bare ticker.
- Any computed value (score, valuation, signal) MUST carry its `asOf` date and the rule-set
  version that produced it.
- Enums are `UPPER_SNAKE_CASE` strings, documented in OpenAPI.
- Collection endpoints MUST be paginated (`page`/`size` or cursor), return the items in a named
  field with pagination metadata, and cap `size`. Filtering and sorting use query parameters
  (`?exchange=XTSE&sort=marginOfSafety,desc`).
- Request bodies MUST be validated at the boundary; every invalid field is reported in the
  problem response's `errors` array with a JSON Pointer.

**Documentation**

- Every endpoint, parameter, request and response (including error responses) MUST be described
  in the OpenAPI document with examples. An undocumented endpoint is a contract violation.

Rationale: path versioning keeps the generated frontend client stable while the API evolves,
and consistent conventions make every new endpoint predictable for both the frontend and tests.

## Technology & Platform Constraints

- **Frontend**: Next.js App Router, TypeScript, Tailwind, pnpm, ESLint (incl. `jsx-a11y`) +
  Prettier, Vitest/Jest + Playwright, Auth0 Next.js SDK.
- **Backend**: Kotlin, Spring Boot 4.x, Java 21, Gradle Kotlin DSL, JPA/Hibernate, Flyway,
  PostgreSQL, springdoc OpenAPI, ktlint + detekt + Kover, Testcontainers + WireMock.
- **Worker**: Python 3.12+ (the skill's default, 3.15, satisfies this), `uv`, pydantic and
  pydantic-settings, async SQLAlchemy 2, httpx, `ruff`, `mypy`, `pytest` + Testcontainers,
  recorded provider responses for tests. The worker follows the `python-backend-developer`
  skill for project setup, package layout, configuration, data access, the container image and
  the quality gates. It MUST NOT adopt the skill's HTTP layer (FastAPI routes, Auth0
  resource-server auth, problem+json responses), because the worker has no HTTP API
  (Principle IV), nor its Alembic migrations, because the schema belongs to the backend's Flyway
  migrations; `alembic check` is therefore not part of the worker gate.
- **Data sources**: SEC EDGAR (fundamentals, insider trades, filings), EODHD (prices), FRED and
  ECB/Frankfurter (macro indicators, FX). Adding or replacing a provider is a plan decision that
  MUST be justified under Principle VIII.
- **Platform**: homelab Kubernetes via hl-helm charts, Argo CD, Traefik ingress (TLS terminated
  at Traefik), Vault for secrets, platform-provisioned Postgres.
- **Money**: monetary amounts and prices MUST NOT be stored or computed as floating point. Use
  `BigDecimal`/`NUMERIC` (Kotlin, SQL) or `decimal.Decimal` (Python) with an explicit currency.
  Statistical calculations MAY use floating point internally, but stored and returned results
  MUST be rounded to a documented precision.
- Deviating from this stack is a constitutional amendment, not a plan decision.

## Development Workflow & Quality Gates

- Work happens on a feature branch per spec; `main` is always deployable.
- Order per feature: specify → clarify (if needed) → plan → tasks → implement → verify gates →
  merge → deploy via hl-helm.
- **Source documents** (the investment approach, strategy notes, research, provider coverage
  reports) live in `docs/` of this repository. Specs MUST cite the `docs/` documents they rely on
  by path; where a spec deliberately departs from one, the spec MUST say so.
- Backend contract changes land first; the frontend regenerates its API types in the same feature.
- Every contract change MUST state in its plan whether it is backward compatible or breaking;
  a breaking change requires a new API major version (Principle IX).
- Before a feature is considered done: all gates green, the service builds and runs under the
  hardened container constraints, and the deployed service reports healthy in Argo CD.
- Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:` …).

## Governance

- This constitution supersedes other practices. Plans MUST include a Constitution Check against
  these principles, and any violation MUST be justified in the plan's complexity tracking or the
  plan changes.
- Amendments are made through `/speckit-constitution`, recorded in the Sync Impact Report, and
  committed with a message describing the version change.
- Versioning follows semantic versioning: MAJOR for removing or redefining a principle, MINOR for
  a new principle or section or materially expanded guidance, PATCH for clarifications.
- Compliance is reviewed at each `/speckit-plan` and `/speckit-analyze` run and before merging a
  feature. Runtime guidance lives in the `frontend-developer`, `backend-developer`,
  `python-backend-developer` (worker, with the exceptions listed under Technology & Platform
  Constraints) and `homelab:*` skills; where they
  conflict with this document, this document wins.

**Version**: 1.1.0 | **Ratified**: 2026-12-04 | **Last Amended**: 2026-12-06
