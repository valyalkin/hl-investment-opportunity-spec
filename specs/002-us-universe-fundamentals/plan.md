# Implementation Plan: US Universe and Fundamentals

**Branch**: `002-us-universe-fundamentals` | **Date**: 2026-12-10 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-us-universe-fundamentals/spec.md`

## Summary

Load the US company universe and 10+ years of annual financial facts from SEC EDGAR, and show
them with full provenance. Two new weekly worker jobs:

- **`universe-refresh`** reads the SEC tickers file (NYSE/Nasdaq), 8 quarterly
  `EntityPublicFloat` frames (size ≥ US$2B in ~8 requests for the whole market) and `submissions`
  for size candidates (form 10-K, SIC exclusions, operating entity). It upserts `companies` and
  `listings`, keeps ticker history, marks drop-outs inactive with a reason, and classifies each
  company by SIC into `GENERAL`/`BANK`/`INSURANCE`/`REIT` plus a cyclical flag.
- **`fundamentals-refresh`** fetches `companyfacts` only for companies with a new annual filing
  or a new rule version. It maps us-gaap/dei concepts to the ~35 facts in docs/metrics.md through
  a versioned rule file with ordered fallbacks, and derives fiscal years from period ends (not
  EDGAR's `fy`). It inserts only new or changed values, keeping restatements and the
  point-in-time history; validates values; records gaps with reasons; and writes per-company
  coverage.

The backend adds Flyway V3–V5 and a repeatable `R__fact_definitions.sql` (the Metrics guide
text). It also adds read-only endpoints for companies, point-in-time facts (`asOf`), metrics and
coverage. The frontend adds Companies, Company and Metrics guide pages and a Coverage section on
Data status, with the "not financial advice" notice. hl-helm moves to one CronJob per job and
adds the `SEC_USER_AGENT` secret. All tests and local runs replay recorded EDGAR responses; the
recurring cost stays **$0**.

## Technical Context

**Language/Version**: Unchanged from 001: Kotlin 2.3 / Java 21; TypeScript 5.9 / Node 22; Python
3.15

**Primary Dependencies**: As 001. Worker adds `httpx` (async EDGAR client) and `pyyaml` (rule
files) (R-121). Backend and frontend add none.

**Storage**: PostgreSQL 17.7, database `hl_invest`. New tables: `companies`, `listings`,
`listing_ticker_history`, `fact_definitions`, `filings`, `financial_facts`, `fact_gaps`,
`company_coverage`. `job_runs` gains `rule_set_version`, and `jobs` gains two rows. The backend's
Flyway owns all of it ([data-model.md](./data-model.md)).

**Testing**: As 001. Additionally: recorded EDGAR fixtures and synthetic edge-case fixtures
served by a replay transport (R-108); golden tests for mapping, fiscal-year derivation, checks,
gaps and classification ([rule-files.md](./contracts/rule-files.md)); backend ITs on a seeded
dataset for point-in-time reads and coverage; Playwright specs for the four flows.

**Target Platform**: Unchanged homelab k3s (Argo CD, Vault + VSO, CloudNativePG).

**Project Type**: Web application + scheduled worker (three service repos + hl-helm chart).

**Performance Goals**: Full weekly refresh < 1 h per job (SC-007; ≈ 8 min of requests on first
load). Companies list and company page < 2 s, search < 1 s (SC-009). Run visible within 1 min
(SC-008).

**Constraints**: ≤ 10 requests/s to the SEC (worker runs at 8, R-104), with a contact
User-Agent from Vault. No live provider calls in development or tests. Facts are append-only and
re-runs are idempotent. No floats for amounts (`numeric`, `Decimal`, `BigDecimal`). Containers
are hardened as in 001, and the worker's memory goes up to 768Mi for the largest `companyfacts`
files.

**Scale/Scope**: ≈ 1,500 active companies, ≈ 0.8 M fact rows on first load; 6 new API operations
(plus 1 additive field); 3 new pages + 1 extended; 2 new jobs; 5 new migrations (4 versioned, 1
repeatable).

All unknowns are resolved in [research.md](./research.md) (R-101 … R-122). The EDGAR endpoints
were checked live on 2026-12-11 (R-102): frames cover `EntityPublicFloat` (1,371 listed
companies ≥ US$2B). The check changed two decisions: one listing per company in 002 (R-106) and
a BDC exclusion marker still to be chosen before the rule file is written (R-105). No
`NEEDS CLARIFICATION` remains.

## Skills that drive the implementation

Each task in `tasks.md` names its skill; that skill's definition of done is part of the task's.

| Skill | Owns | Used in |
|---|---|---|
| `backend-developer` | Migrations V3–V5 + `R__fact_definitions.sql`; company, facts, metrics, coverage controllers, services, repositories (native SQL for the as-of query), DTOs, problem types, ITs, `contracts/api.yaml` export | US1–US4 |
| `python-backend-developer` | EDGAR client (rate limiter, retries, replay transport), rule-file models, universe and fundamentals services, repositories, jobs in the registry, fixtures and golden tests, `make check` (no HTTP layer, no Alembic) | US1–US3 |
| `frontend-developer` | `/companies`, `/companies/[companyId]`, `/metrics`, Data status coverage, `NotAdviceNotice`, facts table, tooltip, generated types, unit + Playwright tests | US1–US4 |
| `homelab:hl-service-config` | Chart change to a `worker.jobs` list, Vault secret reference (release workflow unchanged) | Deploy |
| `homelab:hl-deploy-status` | Verification after each hl-helm merge and the first manual runs | Deploy, SC-007/008 |

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.* Constitution v1.1.0.

| Principle | Requirement | Plan | Status |
|---|---|---|---|
| I. Spec-driven, foundation-first | Independently deployable, user-visible increment on the foundation | Builds on 001's services, job runner, Data status; four user stories, each testable alone | PASS |
| II. Decision support, not advice | Explainable data; notice on screens with securities; rules as named, versioned config | Every value shows concept, filing and filed date (R-116); `NotAdviceNotice` on companies pages (web-routes); `universe-rules.yaml` and `fact-rules.yaml` with versions recorded on each run and row (R-112). No scores or rankings | PASS |
| III. Trustworthy, point-in-time data | Source, period, filed/retrieved; no look-ahead; flagged gaps; idempotent; provider terms; recorded responses; reproducible | Append-only facts with `filed_on` and as-of reads (R-110, R-116); gaps with reasons, never zero (R-111); `ON CONFLICT DO NOTHING` + per-company transactions (R-110, R-120); 8 req/s + User-Agent (R-104); replay fixtures (R-108); staleness per data type (R-115) | PASS |
| IV. Separate services, contract-first | Worker writes only its tables, no DDL; Flyway sole owner; frontend no rules, generated types; problem+json | New tables via backend migrations; worker table-access test extended (worker-cli); frontend joins keys to definitions only for display; contract additions in [openapi.yaml](./contracts/openapi.yaml) using 001's problem URNs | PASS |
| V. Secure by default | Auth on every endpoint; shared data read-only to users; secrets from Vault only | All new endpoints authenticated `GET`s; no user writes; `SEC_USER_AGENT` from Vault, `SecretStr`, never logged (worker-cli) | PASS |
| VI. Tests and quality gates | Gates per repo; worker tests on Flyway schema; golden tests for formulas | Golden tests for mapping, fiscal year, checks, gaps, classification (rule-files.md); test map R-122; all four gates in quickstart §2 | PASS |
| VII. Homelab-ready operations | CronJob, `Forbid`, non-zero exit, summary log, recorded outcome; env-only config; Flyway immutability | One CronJob per job (R-119); summary log events (worker-cli); the repeatable migration is Flyway's mechanism for changing reference data; versioned migrations stay immutable (R-113) | PASS |
| VIII. Simplicity at personal scale | No extra services; costs stated | No new service, queue or cache; EDGAR is free; recurring cost **$0**; bulk download rejected as unnecessary (R-102) | PASS |
| IX. Versioned, consistent API | `/api/v1`; plural nouns, ≤ 1 nesting; paginated collections with caps; Money objects; MIC + ticker; enums UPPER_SNAKE; documented with examples | `/api/v1/companies`, `/companies/{id}/facts`, `/metrics`, `/coverage`, `/coverage/companies`; all collections paged (max 100); `Money` for float; `{exchange, ticker}`; examples for each operation. **Contract change: additive, backward compatible, stays v1** (R-117) | PASS |
| Tech & platform constraints | Listed stack; exact decimals | `httpx` is in the listed stack; `pyyaml` is a small parsing dependency; `numeric`/`Decimal`/`BigDecimal`, decimal strings in JSON | PASS |

**Post-design re-check (after Phase 1)**: PASS. Notes, not violations:

- **Coverage is computed by the worker and staleness by the backend.** The core-fact rules live
  with the worker's other rules (architecture §1); "stale today" is a read-time date comparison
  like 001's job staleness (R-115).
- **`fact_gaps` and `company_coverage` are replaced, not appended.** Both are derived from the
  append-only facts plus a recorded rule version, so the point-in-time guarantee rests on
  `financial_facts` (R-111).
- **Public float stands in for market cap and liquidity** until 003 (spec departures).
- **Public float source**: frames coverage of `dei:EntityPublicFloat` was confirmed live on
  2026-12-11 (R-102); the recording script re-prints the counts so a change is noticed.

## Project Structure

### Documentation (this feature)

```text
specs/002-us-universe-fundamentals/
├── plan.md              # This file
├── research.md          # Phase 0: decisions R-101 … R-122
├── data-model.md        # Phase 1: tables, state transitions, derived values
├── quickstart.md        # Phase 1: gates, local replay run, fixture recording, deploy checks
├── contracts/
│   ├── openapi.yaml     # Additions to API v1 (companies, facts, metrics, coverage, JobRun field)
│   ├── worker-cli.md    # universe-refresh, fundamentals-refresh: steps, env, counts, logs
│   ├── rule-files.md    # universe-rules.yaml, fact-rules.yaml: shape, validation, golden tests
│   ├── web-routes.md    # /companies, /companies/[id], /metrics, Data status coverage
│   └── deployment.md    # worker.jobs list, Vault secret, rollout order
├── checklists/requirements.md
└── tasks.md             # Phase 2 (/speckit-tasks)
```

### Source Code (new and changed paths)

```text
hl-invest-backend/                                     # backend-developer
├── src/main/resources/db/migration/
│   ├── V3__create_companies_and_listings.sql
│   ├── V4__create_fact_tables.sql                    # fact_definitions (table), filings, financial_facts, fact_gaps, company_coverage
│   ├── V5__add_data_jobs.sql                         # jobs rows + job_runs.rule_set_version
│   └── R__fact_definitions.sql                       # Metrics guide text (from docs/metrics.md)
├── src/main/kotlin/<pkg>/hlinvest/
│   ├── controller/  CompanyController, MetricController, CoverageController (+ JobController field)
│   ├── dto/         CompanySummaryResponse, CompanyDetailResponse, FactTableResponse, MetricResponse,
│   │                CoverageSummaryResponse, CoverageCompanyResponse, mappings
│   ├── model/       Company, Listing, ScorecardModel, CompanyStatus, InactiveReason, FactValue,
│   │                FactGap, FactTable, FactTableAssembler (pure), CoverageIssue
│   ├── repository/  CompanyRepository, ListingRepository, FactRepository (native as-of SQL),
│   │                FactDefinitionRepository, CoverageRepository
│   └── service/     CompanyService, FactService, MetricService, CoverageService
└── src/test/kotlin/…  CompanyControllerIT, FactControllerIT (as-of, restatement, gaps),
                       MetricControllerIT, CoverageControllerIT, FactTableAssemblerTest,
                       support/FundamentalsFixtures (seeded dataset), SchemaValidationIT (extended)

hl-invest-worker/                                      # python-backend-developer
├── rules/  universe-rules.yaml, fact-rules.yaml, VERSIONS.lock
├── scripts/record_edgar.py
├── src/
│   ├── config/settings.py                            # + EDGAR_* settings, SEC_USER_AGENT (SecretStr), RULES_DIR
│   ├── client/edgar/   edgar_client.py, rate_limiter.py, retry.py, replay_transport.py, payloads.py
│   ├── model/rules/    universe_rules.py, fact_rules.py      # pydantic models + loaders
│   ├── model/domain/   company.py, listing.py, fact.py, gap.py, coverage.py, period.py
│   ├── service/universe/      universe_job.py, membership.py, classification.py, listings_reconciler.py
│   ├── service/fundamentals/  fundamentals_job.py, fact_mapper.py, periods.py, checks.py,
│   │                          gaps.py, coverage.py
│   ├── repository/company/, listing/, fact/, coverage/
│   └── runner/registry.py                            # + universe-refresh, fundamentals-refresh
└── tests/
    ├── fixtures/edgar/  tickers, frames, submissions/, companyfacts/, synthetic/
    ├── unit/   client/edgar/, model/rules/, service/universe/, service/fundamentals/ (golden)
    └── integration/  test_universe_run.py, test_fundamentals_run.py, test_idempotency.py,
                      test_restatement_as_of.py, test_partial_failure.py,
                      test_rules_match_definitions.py, test_table_access.py (extended)

hl-invest-frontend/                                    # frontend-developer
├── contracts/api.yaml                                # re-copied from backend
├── app/(protected)/
│   ├── companies/            page.tsx, loading.tsx, error.tsx
│   ├── companies/[companyId]/ page.tsx, loading.tsx, error.tsx, not-found.tsx
│   ├── metrics/              page.tsx, loading.tsx
│   └── data-status/          page.tsx (+ coverage section)
├── app/ui/
│   ├── companies/  company-filters.tsx, companies-table.tsx, company-header.tsx, as-of-picker.tsx,
│   │               facts-table.tsx, fact-cell.tsx, fact-name-tooltip.tsx, format-amount.ts
│   ├── metrics/    metric-entry.tsx
│   ├── data-status/ coverage-summary.tsx, coverage-list.tsx
│   └── not-advice-notice.tsx, nav-links.tsx (+ Companies, Metrics guide)
├── app/lib/  data.ts (+ companies, facts, metrics, coverage), definitions.ts, format.ts (compact numbers)
└── e2e/  companies.spec.ts, company-facts.spec.ts, metrics-guide.spec.ts, data-coverage.spec.ts

hl-helm/charts/apps/hl-invest/                         # hl-service-config
├── values.yaml, values.schema.json, ci/default-values.yaml   # worker: shared settings + worker.jobs list
└── templates/worker.yaml                              # range over workers
```

**Structure Decision**: Same three service repositories and chart as 001 (Constitution IV), each
on a `002-us-universe-fundamentals` worktree branch. Inside the worker, a new `client/` layer
holds the EDGAR client, and the rules get their own `model/rules/` package, so the pure mapping
and classification logic in `service/` can be golden-tested without I/O.

## Delivery order

1. **Backend schema and contract** (`backend-developer`): V3–V5, `R__fact_definitions.sql` (all
   keys from docs/metrics.md), endpoints, ITs on a seeded dataset, `contracts/api.yaml` export.
   Schema and contract land first.
2. **Worker** (`python-backend-developer`): `sync-schema`; rule models and files; EDGAR client
   (limiter, retry, replay); fixtures (record with `scripts/record_edgar.py`, which re-prints
   the frame counts, R-102); universe job (US1); fundamentals job (US2), then coverage (US3);
   golden and integration tests; `make check`.
3. **Frontend** (`frontend-developer`): `generate:api`; Companies (US1), company page and facts
   table (US2), Data status coverage (US3), Metrics guide and tooltips (US4); unit + Playwright.
4. **Deploy** (`hl-service-config`, `hl-deploy-status`): Vault secret, chart `worker.jobs` list,
   rollout order in deployment.md, first manual runs, quickstart §5 checks, then the 4-week watch
   (§6).

## Complexity Tracking

No constitution violations. Nothing to justify.
