# Implementation Plan: Prices and FX

**Branch**: `003-prices-fx` | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/003-prices-fx/spec.md`

## Summary

Bring market data into the app and build on it:

- **`prices-daily`** (new, Tue–Sat 01:30 UTC) loads EODHD end-of-day bars for every listing:
  per-listing history from 2007 on the first load, then the US bulk "last day" endpoint (with a
  5-day re-read to catch corrections). It stores **as-traded** prices, splits and dividends. It
  computes and stores, for every trading day, each listing's 52-week high, drawdown and median
  traded value, and each company's market cap (all share classes) and enterprise value. It
  stays inside the operator's **10,000 calls/day** with a budget guard (~700 calls on a normal
  day, ~5,100 for the first load) and resumes where it stopped.
- **`fx-daily`** (new) stores ECB reference rates from Frankfurter, one request a day.
- **`universe-refresh`** moves to universe-rules **2.0.0**: market-cap size rule (US$2B in,
  12 months below US$1B out), liquidity rule (US$10M median ADTV in, 3 months below out), every
  common share class as a listing, the most-traded class as primary (10% margin), and a review
  list of every change on Data status.
- **`fundamentals-refresh`** gains a class-facts step. It streams the XBRL instance of selected
  10-Ks to get per-class share counts (for market cap) and Visa's and Berkshire's diluted shares.

The backend adds `V6`–`V8` and read-only endpoints for market measures as of a date, price
series, coverage and the universe review, plus `PATCH /users/me` for the base currency. It
converts the header and list amounts to CAD and puts share facts on one split basis; both are
display conversions of stored values. The frontend adds the price section with an SVG chart,
new list columns (the default sort stays name), a Settings page and Data status sections.
Everything runs on recorded responses in development and tests.

## Technical Context

**Language/Version**: Unchanged: Kotlin 2.3 / Java 21; TypeScript 5.9 / Node 22; Python 3.15.

**Primary Dependencies**: As 002. **No new libraries**: EODHD and Frankfurter use the existing
`httpx` client pattern; XBRL instances are parsed with the standard library's
`xml.etree.ElementTree.iterparse` (R-211); the chart is inline SVG (R-218).

**Storage**: PostgreSQL 17.7, `hl_invest`. New: `trading_days`, `price_bars`,
`price_bar_revisions`, `corporate_actions`, `listing_market_measures`,
`company_market_measures`, `company_market_latest`, `price_coverage`, `fx_rates`,
`class_share_counts`, `listing_primary_changes`, `universe_run_changes`; columns on
`companies`, `listings`, `financial_facts`, `job_runs` ([data-model.md](./data-model.md)). About
**2.5 GB** after the first load (R-203), with a volume check before it.

**Testing**: As 002, plus recorded EODHD and Frankfurter fixtures, synthetic price series
(split, reverse split, crash, halt, bad tick, correction, young listing, close multi-class
pair), XBRL instance fixtures (Visa, Berkshire, Alphabet), golden tests listed in
[rule-files.md](./contracts/rule-files.md), budget and resume tests, and backend golden tests
for FX cross rates and split basis (R-223).

**Target Platform**: Unchanged homelab k3s (Argo CD, Vault + VSO, CloudNativePG).

**Project Type**: Web application + scheduled worker (three service repos + hl-helm chart).

**Performance Goals**: Prices by 06:00 UTC on ≥ 95% of trading days (SC-009); company page with
chart < 2 s, drawdown sort < 1 s (SC-010); first load within the 2-hour deadline (~10 min of
calls at 10/s, plus ~15 min of inserts and measure backfill).

**Constraints**: ≤ 10,000 EODHD calls a day, ≤ 5,000 on a normal day (SC-012); SEC ≤ 10 req/s
(unchanged limiter); no provider calls in development or tests; the EODHD key never in logs or
fixtures (R-222); exact decimals throughout; stored measures never recomputed (spec
clarification); worker memory 768Mi.

**Scale/Scope**: ~1,350 companies, ~1,700 listings, ~20 M market-data rows on the first load;
6 new API operations plus additive fields; 1 new page and 3 changed; 2 new jobs and 2 changed; 3
versioned migrations and 1 edited repeatable migration.

**Recurring cost**: US$20/month, the operator's existing EODHD subscription (10,000
calls/day; confirmed 2026-12-21). Nothing new is bought for this feature. Frankfurter and the
SEC are free. Without the key, the feature degrades as FR-026 requires.

**Phase 0 EODHD check**: done 2026-12-21 (task T001,
`docs/reports/eodhd-coverage-2026-12-21.md`). Every documented fact was confirmed on the
operator's plan, so no fallback applies. No `NEEDS CLARIFICATION` remains.

## Skills that drive the implementation

| Skill | Owns | Used in |
|---|---|---|
| `backend-developer` | V6–V8, `R__fact_definitions.sql` (MARKET group), market-measures, prices, universe-changes and coverage endpoints, `PATCH /users/me`, `FxConversionService` and `SplitBasisService` (pure, golden-tested), list sorts on `company_market_latest`, ITs, `contracts/api.yaml` export | US1–US5 |
| `python-backend-developer` | EODHD client (budget, throttle, replay, key redaction), Frankfurter client, market rule models, `prices-daily` and `fx-daily` jobs, measures engine (pure), universe 2.0.0, class-facts step (instance parser), repositories, fixtures, `make check` | US1–US3, US5 |
| `frontend-developer` | Price section, `<PriceChart>`, listings panel, list columns and sorts, Settings page with server action, Data status sections, generated types, unit and Playwright tests | US1–US5 |
| `homelab:hl-service-config` | Two CronJobs, env, Vault key, deadline change | Deploy |
| `homelab:hl-deploy-status` | Volume check, first runs, verification | Deploy, SC-001, SC-009 |

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.* Constitution v1.1.0.

| Principle | Requirement | Plan | Status |
|---|---|---|---|
| I. Spec-driven, foundation-first | Independently deployable, user-visible increment | Five stories on 002's pages and jobs; each works on recorded data alone | PASS |
| II. Decision support, not advice | Explainable values; notice; ranges for estimates; versioned rules | Every measure shows inputs, source, date and rule version; the drawdown note and name as default sort (spec review); no ranking or flagging; `market-rules.yaml`, universe-rules 2.0.0, fact-rules 1.3.0 versioned and recorded per run and row (R-221). Market cap and EV are observed values, not estimates | PASS |
| III. Trustworthy, point-in-time data | Source, period, retrieved; no look-ahead; flagged gaps; idempotent; provider terms; recordings; reproducible | As-traded bars + dated split factors (R-202); measures stored per date, never recomputed (R-206, R-209); corrections kept in `price_bar_revisions`; failed bars flagged, gaps counted against a real calendar (R-207, R-208); EV unavailable, never zero (R-210); budget guard within EODHD's limit (R-204); replay fixtures (R-223). Prices before the first load are "known by trading date", stated in the spec | PASS |
| IV. Separate services, contract-first | Worker writes only its tables; Flyway owner; generated types; problem+json; backend does not recompute | New tables via backend migrations; table-access test extended; additive contract (R-217); all measures computed in the worker. **Note**: the backend applies split factors and FX rates to stored values (R-212, R-216); see the post-design notes | PASS |
| V. Secure by default | Auth on all endpoints; user data scoped; secrets from Vault, never logged | New `GET`s authenticated; `PATCH /users/me` changes only the caller's own row (by `sub`); `EODHD_API_TOKEN` from Vault as `SecretStr`, redacted from logs and fixtures, with a test (R-222); `/settings` noindex | PASS |
| VI. Tests and quality gates | Gates per repo; golden tests for formulas | Golden tests for drawdown, ADTV, split factors, market cap, EV, universe and primary rules, per-class diluted shares, FX (rule-files.md); Playwright per new flow; all gates in quickstart §2 | PASS |
| VII. Homelab-ready operations | CronJob, Forbid, non-zero exit on failure, summary log, recorded outcome | Two new CronJobs (R-220); `BUDGET_REACHED` / `NO_PROVIDER_KEY` are recorded successful outcomes, and provider failures exit 1 (R-219); `jobs.max_duration` equals deadlines; volume check before the first load | PASS |
| VIII. Simplicity at personal scale | No extra services; costs stated; degraded mode | No new service, queue, cache or library; cost stated (EODHD subscription, amount after P0); works without the key (FR-026); bulk calls rather than more infrastructure | PASS |
| IX. Versioned, consistent API | `/api/v1`, plural nouns, ≤ 1 nesting, Money objects with FX source and date, ratios as decimal strings, MIC + ticker, documented | `/companies/{id}/market-measures`, `/listings/{id}/prices`, `/universe-changes`, `/coverage/listings`; `PATCH /users/me`; `Money` + `ConvertedMoney` (rate, date, source); `Ratio` strings; examples given. **Contract change: additive, backward compatible, stays v1 (1.2.0)** (R-217) | PASS |
| Tech & platform constraints | Listed stack; money not float | No new dependency; `numeric`, `Decimal`, `BigDecimal`; data sources EODHD and ECB/Frankfurter are the constitution's | PASS |

**Post-design re-check (after Phase 1)**: PASS. Notes, not violations:

- **The backend applies split factors and FX rates.** Architecture §1 lets the backend "convert
  currency for display" and forbids recomputing financial results. A split adjustment is the
  same kind of operation: a stored value multiplied by stored, dated factors, with no rule set
  or judgment. Doing it in the worker would need a stored copy for every possible as-of date
  (R-212). Drawdown, ADTV, market cap and EV, which carry rule versions, are computed only in
  the worker.
- **The price series is one bounded resource, not a paginated collection** (Principle IX's
  pagination rule). `GET /listings/{id}/prices` returns one chart's points: they have no
  identity of their own, and the `range` parameter caps them at ~5,000 (OpenAPI `maxItems:
  6000`). This is the same reading as 002's facts table. Real collections (companies, coverage
  lists, universe changes) are paginated with `size ≤ 100` (analysis C3, 2026-12-18).
- **`price_bars` is updated in place** on a provider correction, but only together with a
  revision row in the same transaction, so every version is kept (R-206). This differs on
  purpose from 002's append-only facts and is enforced by a repository test.
- **`stale_after` for the daily jobs is 4 days, not 2 × interval**, because they skip weekends
  (R-220). The migration comment says so.
- **Prices before the first load** cannot be "as received". The spec states that, for prices,
  "as known on" means the trading date (clarified 2026-12-18).
- **Market cap uses annual share counts** until quarterly facts arrive (006), as stated in the
  spec.

## Project Structure

### Documentation (this feature)

```text
specs/003-prices-fx/
├── plan.md              # This file
├── research.md          # Phase 0: decisions R-201 … R-224
├── data-model.md        # Phase 1: tables, columns, state transitions, read paths
├── quickstart.md        # Phase 1: P0 check, gates, local replay run, recording, deploy checks
├── contracts/
│   ├── openapi.yaml     # Additions to API v1 (1.2.0)
│   ├── worker-cli.md    # prices-daily, fx-daily, universe and fundamentals changes, env, budget
│   ├── rule-files.md    # market-rules 1.0.0, universe-rules 2.0.0, fact-rules 1.3.0, golden tests
│   ├── web-routes.md    # price section, chart, list columns, settings, Data status
│   └── deployment.md    # CronJobs, Vault key, storage check, rollout order
├── checklists/requirements.md
└── tasks.md             # Phase 2 (/speckit-tasks)
```

### Source Code (new and changed paths)

```text
hl-invest-backend/                                     # backend-developer
├── src/main/resources/db/migration/
│   ├── V6__create_market_data.sql
│   ├── V7__extend_universe_for_market_data.sql
│   ├── V8__add_market_jobs.sql
│   └── R__fact_definitions.sql                       # + MARKET group
├── src/main/kotlin/<pkg>/hlinvest/
│   ├── controller/  MarketController (market-measures, prices), UniverseChangeController,
│   │                CoverageController (+ listings), UserController (+ PATCH)
│   ├── dto/         MarketSnapshot, CompanyMarketMeasuresResponse, PriceSeriesResponse,
│   │                ConvertedMoney, EnterpriseValueDto, UniverseChangeResponse, CoverageListingResponse
│   ├── model/       SplitFactor, FxRate, PriceBasis, EvStatus, UniverseChangeKind
│   ├── repository/  MarketMeasureRepository, PriceBarRepository, CorporateActionRepository,
│   │                FxRateRepository, UniverseChangeRepository, PriceCoverageRepository
│   └── service/     FxConversionService (pure), SplitBasisService (pure), MarketService,
│                    PriceSeriesService, CompanyService (+ market join, sorts), FactService (+ adjustedValue)
└── src/test/kotlin/…  FxConversionServiceTest, SplitBasisServiceTest (golden), MarketControllerIT
                       (asOf, stale, partial, EV statuses), PriceSeriesIT (basis, range, failed bars),
                       UserSettingsIT (PATCH, 422, scoping), CompanyListSortIT, UniverseChangeIT

hl-invest-worker/                                      # python-backend-developer
├── rules/  market-rules.yaml (new), universe-rules.yaml (2.0.0), fact-rules.yaml (1.3.0), VERSIONS.lock
├── scripts/record_eodhd.py, record_frankfurter.py, record_edgar.py (+ --instances)
├── src/
│   ├── config/  eodhd.py, fx.py, settings.py (+ EODHD_*, FX_*)
│   ├── client/eodhd/      eodhd_client.py, call_budget.py, redaction.py, replay_transport.py, payloads.py
│   ├── client/frankfurter/ frankfurter_client.py, payloads.py
│   ├── client/edgar/      + archive_client.py (filing index, instance download)
│   ├── model/rules/       market_rules.py; universe_rules.py, fact_rules.py (extended)
│   ├── model/domain/      price_bar.py, corporate_action.py, split_factor.py, market_measure.py, fx_rate.py
│   ├── service/prices/    prices_job.py, bulk_loader.py, backfill_loader.py, bar_checks.py,
│   │                      corrections.py, calendar.py, coverage.py
│   ├── service/measures/  listing_measures.py (deque max, median ADTV), company_measures.py (cap, EV),
│   │                      share_counts.py
│   ├── service/fx/        fx_job.py
│   ├── service/universe/  + market_size.py, liquidity.py, listing_classes.py, primary_rule.py, review_list.py
│   ├── service/fundamentals/ + class_facts.py, xbrl_instance.py (iterparse)
│   ├── repository/        price_bar/, corporate_action/, measures/, fx/, universe_change/, class_share/
│   └── runner/registry.py # + prices-daily, fx-daily
└── tests/
    ├── fixtures/eodhd/, frankfurter/, edgar/instances/, synthetic/prices/
    ├── unit/   client/eodhd/ (budget, redaction), service/measures/ (golden), service/prices/,
    │           service/universe/ (2.0.0 golden), service/fundamentals/test_class_facts.py
    └── integration/  test_prices_first_load.py, test_prices_daily_idempotent.py,
                      test_prices_budget_resume.py, test_price_correction.py, test_fx_run.py,
                      test_universe_2_0.py, test_class_facts_run.py, test_no_token.py,
                      test_table_access.py (extended)

hl-invest-frontend/                                    # frontend-developer
├── contracts/api.yaml
├── app/(protected)/
│   ├── companies/page.tsx                  # + market columns, sorts
│   ├── companies/[companyId]/page.tsx      # + price section, listings panel
│   ├── settings/ page.tsx, actions.ts      # new
│   └── data-status/page.tsx                # + prices, FX, universe review
├── app/ui/
│   ├── market/  price-section.tsx, price-chart.tsx, price-chart-hover.tsx, drawdown.tsx,
│   │            market-cap.tsx, enterprise-value.tsx, converted-amount.tsx, listings-panel.tsx
│   ├── settings/ base-currency-form.tsx
│   └── data-status/ price-coverage.tsx, universe-review.tsx
├── app/lib/  data.ts (+ market, prices, settings, coverage, universe), format.ts (+ ratio, compact)
└── e2e/  company-prices.spec.ts, companies-market-columns.spec.ts, settings-base-currency.spec.ts,
          data-status-prices.spec.ts

hl-helm/charts/apps/hl-invest/                         # hl-service-config
└── values.yaml, ci/default-values.yaml             # two jobs, env, secret key, deadline
```

**Structure Decision**: Same three service repositories and chart (Constitution IV), each on a
`003-prices-fx` branch. In the worker, the measures engine is its own pure package
(`service/measures`) taking plain series and returning measures, so every formula is
golden-tested without I/O. Provider clients sit under `client/` with one replay transport each,
as in 002.

## Delivery order

0. **Phase 0 EODHD check** (quickstart §0). Update research.md and plan.md with its results.
1. **Backend schema and contract**: V6–V8, MARKET guide entries, endpoints, FX and split-basis
   services, ITs, `contracts/api.yaml`.
2. **Worker**: `sync-schema`; rules; EODHD and Frankfurter clients with budget and redaction;
   fixtures; `fx-daily`; `prices-daily` (loads, then measures, then coverage) (US1, US5); class
   facts (US3); universe 2.0.0 (US2); `make check`.
3. **Frontend**: `generate:api`; price section and chart (US1); list columns; listings panel
   (US2); facts split basis (US3); Settings and conversions (US4); Data status (US5).
4. **Deploy**: storage check, Vault key, chart, first runs in the documented order, quickstart
   §5, then the 4-week watch.

## Complexity Tracking

No constitution violations. Nothing to justify.
