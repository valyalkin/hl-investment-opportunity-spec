---

description: "Task list for 003-prices-fx"
---

# Tasks: Prices and FX

**Input**: Design documents from `/specs/003-prices-fx/`

**Prerequisites**: plan.md, spec.md, research.md (R-201 … R-224), data-model.md, contracts/
(openapi.yaml, worker-cli.md, rule-files.md, web-routes.md, deployment.md), quickstart.md

**Tests**: REQUIRED. Constitution VI ("tests ship with the code", NON-NEGOTIABLE). Within each
story, write the tests with the code and see each new test fail before the code that satisfies
it exists. Every formula (drawdown, 52-week high, ADTV, split factors, market cap, EV, universe
size and liquidity rules, primary rule, per-class diluted shares, FX cross rates) gets **golden
tests** with hand-checked expected values (contracts/rule-files.md "Golden tests").

**Organization**: Tasks are grouped by user story (spec.md US1 … US5) so each story can be built
and checked on its own. Deployment has its own phase after the stories.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story the task belongs to (US1 … US5)
- Every task ends with `· skill: <name>`. Load that skill before starting; its definition of done
  is part of the task's done (plan.md "Skills that drive the implementation"). Where a skill and
  the constitution (v1.1.0) disagree, the constitution wins.

## Path Conventions

All paths are relative to the spec repo root
`/Users/valyalkin/Documents/Projects/hl-investment-opportunity-spec/`.

- `hl-invest-backend/`: worktree of `valyalkin/hl-invest-backend`, branch `003-prices-fx`.
  Main code `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/` (written `BE/`), tests
  `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/` (`BE-T/`), migrations
  `hl-invest-backend/src/main/resources/db/migration/` (`MIG/`).
- `hl-invest-worker/`: worktree, same branch. Import root `hl-invest-worker/src/`; tests in
  `hl-invest-worker/tests/` (`unit/` mirrors `src/`; `integration/` runs on the Flyway schema).
  Written `W/` and `W-T/`.
- `hl-invest-frontend/`: worktree, same branch. Unit tests sit next to the file; Playwright
  specs in `hl-invest-frontend/e2e/`. Written `FE/`.
- `hl-helm/`: worktree of the chart repo, same branch; chart `hl-helm/charts/apps/hl-invest/`.
- Commit inside the service repos, Conventional Commits, after each task or logical group.
  Merging to `main` in a service repo releases it: only after its gate is green and the user
  agrees.
- **Never** call EODHD, Frankfurter or the SEC from tests or local runs. Only the recording
  scripts (operator tasks) and the deployed worker (`*_MODE=live`) do. `EODHD_API_TOKEN` and
  `SEC_USER_AGENT` are secrets: never commit, log or print them.
- Amounts, prices, ratios and counts are `numeric` / `Decimal` / `BigDecimal`. Never a float.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: The provider facts the design depends on are confirmed, and every repo is on a fresh
`003-prices-fx` branch from an up-to-date `main`.

- [x] T001 Operator step (ask the user, wait): Phase 0 EODHD coverage check (docs/roadmap.md "Before starting 003", quickstart §0). In `../hl-investmetment-advice/phase0/src/phase0/eodhd_check.py`, add checks for every row of the quickstart §0 table: history from 2007-01-01 for KO, AAPL, JPM; AAPL close on 2020-08-28 vs 2020-08-31 (raw or split-adjusted OHLC); one `eod-bulk-last-day/US` call and its cost, measured with `/api/user` `apiRequests` before and after; bulk `type=splits` and `type=dividends` for 2020-08-31; whether `/api/user` is free; `exchange-symbol-list/US` `Type` strings for GOOG, GOOGL, BRK-A, BRK-B, FOX, FOXA, NWS, NWSA, JPM-PC, AMJB. The script must never print or write the token. The user runs it with `EODHD_API_TOKEN` in their shell (~30 calls). Copy the report to `docs/reports/eodhd-coverage-<date>.md`. Then update every **[verify P0]** item in `specs/003-prices-fx/research.md` (R-201, R-202, R-204, R-205), `listings.security_types` in `contracts/rule-files.md`, and plan.md "Recurring cost" with the plan's monthly price. Stop and report if history before 2009 is missing, or if bulk is absent **and** per-listing daily would exceed 5,000 calls · skill: none
  - Done 2026-12-21: `phase0/src/phase0/eodhd_003_check.py` (306 calls, as bulk costs 100 each, not ~30); report `docs/reports/eodhd-coverage-2026-12-21.md`; all items confirmed, no fallback. plan.md recurring cost recorded: US$20/month.
- [x] T002 Operator step (ask the user, wait): the spec-repo worktrees are on finished branches: `hl-invest-backend` on `docs/fact-guide-rules-1.2`, `hl-invest-worker` on `feat/rules-1.2`, `hl-invest-frontend` on `fix/protect-metrics` (1 uncommitted change), `hl-helm` on `002-us-universe-fundamentals`. For each, show `git -C <repo> log --oneline origin/main..HEAD` and `git status --short`, and ask whether that work is merged or should be kept. Do not discard anything without the user's answer · skill: none
- [x] T003 After T002: in each of `hl-invest-backend`, `hl-invest-worker`, `hl-invest-frontend`, `hl-helm` run `git fetch origin && git switch -c 003-prices-fx origin/main`. Check that `git branch --show-current` prints `003-prices-fx` and that the tree is clean apart from known untracked files · skill: none
- [x] T004 Check preconditions (quickstart §2) on the new branches **before** any 003 change: `./gradlew check` (backend), `make sync-schema && make check` (worker), `pnpm install && pnpm typecheck && pnpm lint && pnpm test` (frontend), `helm template charts/apps/hl-invest -f charts/apps/hl-invest/ci/default-values.yaml` (hl-helm). Stop and report if any fails · skill: none
  - Done 2026-12-21: the old worktree branches were all merged into main (no commits ahead); only the `next dev`-generated `AGENTS.md` is untracked in the frontend. New `003-prices-fx` branches from origin/main (no upstream). All four checks pass. `make sync-schema` refreshed the worker's stale copy of `R__fact_definitions.sql` (Metrics-guide text from 002 only).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, contract plumbing, the market rule file, the EODHD client with its budget
guard, fixtures and the split-factor domain that every story needs.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

### Backend: schema (lands first; the worker syncs from it)

- [x] T005 Extend `BE-T/repository/SchemaValidationIT.kt` with failing checks for data-model.md:
  - every new table and column exists;
  - `price_bars` PK `(listing_id, trade_date)`, and `price_bars.source` rejects anything but `'EODHD'`;
  - `corporate_actions.kind` rejects `'SPIN_OFF'`; a `SPLIT` row needs `ratio_numerator` and `ratio_denominator` "> 0", and a `CASH_DIVIDEND` row needs `amount` and `currency`; unique `(listing_id, kind, effective_date)`;
  - `listing_market_measures.high_window_kind` accepts only `FULL`, `SINCE_LISTING`;
  - `company_market_measures`: `CHECK ((enterprise_value IS NOT NULL) = (ev_status = 'VALUE'))` and `CHECK ((ev_reason IS NULL) = (ev_status = 'VALUE'))`; `ev_status` accepts only `VALUE`, `UNAVAILABLE`, `NOT_MEANINGFUL`;
  - `fx_rates.rate` "> 0", `fx_rates.base` must be `EUR`, `fx_rates.source` must be `ECB`;
  - `companies.size_measure` accepts only `MARKET_CAP`, `PUBLIC_FLOAT` (default `PUBLIC_FLOAT`); `companies.inactive_reason` accepts `BELOW_LIQUIDITY_THRESHOLD`;
  - `listings.primary_reason` accepts only `SEC_FIRST_LISTED`, `MOST_TRADED`, `ONLY_LISTING`, and `uq_listings_one_primary` still holds;
  - `universe_run_changes.kind` accepts only `ADMITTED`, `NOT_ADMITTED`, `KEPT_BELOW_SIZE`, `KEPT_BELOW_LIQUIDITY`, `DROPPED`, `REACTIVATED`, `PRIMARY_CHANGED`;
  - `class_share_counts.shares` "> 0", unique `(company_id, accession_number, class_member)`;
  - `fact_definitions.statement_group` accepts `MARKET`, and `unit_kind` accepts `PRICE` and `RATIO`;
  - `job_runs.outcome_detail` accepts only `BUDGET_REACHED`, `NO_PROVIDER_KEY` and only when `status = 'SUCCEEDED'`; `job_runs.provider_calls` ">= 0";
  - `jobs` has `prices-daily` (stale_after 4 days, max_duration 2 hours) and `fx-daily` (4 days, 15 minutes), and `fundamentals-refresh` has max_duration 2 hours

  · skill: backend-developer
- [x] T006 Create `MIG/V6__create_market_data.sql` with `trading_days`, `price_bars`, `price_bar_revisions`, `corporate_actions`, `listing_market_measures`, `company_market_measures`, `company_market_latest`, `price_coverage` and `fx_rates`, exactly as data-model.md. Include the indexes `price_bars (trade_date)`, `company_market_latest (drawdown)`, `(market_cap DESC)` and `(enterprise_value DESC)`. Comment each table with its writer and research reference (R-202, R-206, R-209, R-210, R-215) · skill: backend-developer
- [x] T007 Create `MIG/V7__extend_universe_for_market_data.sql` with:
  - new `companies` columns (`size_measure`, `size_below_since`, `liquidity_below_since`, `share_class_basis`, `class_facts_loaded_at`), with `inactive_reason` widened to add `BELOW_LIQUIDITY_THRESHOLD`;
  - new `listings` columns (`security_type` default `COMMON_STOCK`, `share_class_member`, `share_class_label`, `provider_symbol`, `history_loaded_at`, `primary_reason` default `SEC_FIRST_LISTED`);
  - tables `listing_primary_changes`, `class_share_counts` and `universe_run_changes`, with index `(job_run_id, kind)`;
  - `financial_facts.share_class_basis varchar(96) NULL`;
  - `fact_definitions` CHECKs widened (`MARKET`; `PRICE`, `RATIO`)

  · skill: backend-developer
- [x] T008 Create `MIG/V8__add_market_jobs.sql`:
  - `jobs` rows `prices-daily` (`stale_after interval '4 days'`, `max_duration interval '2 hours'`) and `fx-daily` (`interval '4 days'`, `interval '15 minutes'`), with fixed UUIDs and a comment that 4 days is the trading-week exception to 2 × interval (R-220);
  - `UPDATE jobs SET max_duration = interval '2 hours' WHERE name = 'fundamentals-refresh'`;
  - `job_runs.outcome_detail varchar(24) NULL CHECK (outcome_detail IN ('BUDGET_REACHED','NO_PROVIDER_KEY','OVER_HALF_BUDGET'))` with `CHECK (outcome_detail IS NULL OR status = 'SUCCEEDED')`;
  - `job_runs.provider_calls integer NULL CHECK (provider_calls >= 0)`

  · skill: backend-developer
- [x] T009 Edit `MIG/R__fact_definitions.sql` to add the `MARKET` group:
  - add `latest_close`, `high_52w`, `drawdown`, `market_cap`, `enterprise_value`, `adtv` (named "typical daily traded value": median of close × volume over 63 trading days, analysis A1) and `split_adjustment`, each with name, `short_meaning` (≤ 200 chars), explanation, `feeds`, scorecards and `unit_kind`;
  - the `drawdown` entry says "shows how far the price fell from a recent peak, not whether the stock is cheap" (FR-023), and that spin-offs and special dividends are not adjusted for and can overstate the fall (analysis G3);
  - the `enterprise_value` entry says it excludes operating leases, preferred equity and minority interests, and is not meaningful for banks and insurers (FR-008a);
  - add the same entries to a new "Market measures" section in `docs/metrics.md`, with the same wording

  · skill: backend-developer
- [x] T010 [P] Add `outcomeDetail` and `providerCalls` to `BE/model/JobRun.kt`, `BE/repository/JobRunRepository.kt`, `BE/dto/JobRunResponse.kt` and `BE/dto/JobMappings.kt`. Extend `BE-T/controller/JobControllerIT.kt`: a `BUDGET_REACHED` run is shown as succeeded with the detail, and an old run has nulls · skill: backend-developer
- [x] T011 [P] Add problem reasons `listing-not-found` (404) and `unsupported-base-currency` (422, `#/baseCurrency`) under the existing category URNs (002's convention: a client branches on `details.reason`), as exceptions in a new `BE/error/MarketExceptions.kt`, handled by `BE/error/GlobalExceptionHandler.kt`. Tests in `BE-T/error/GlobalExceptionHandlerTest.kt` · skill: backend-developer
- [x] T012 Seed support for ITs: create `BE-T/support/MarketFixtures.kt` with builders for listings (multi-class), bars (as traded), splits, listing and company measures, `company_market_latest`, `fx_rates`, `universe_run_changes` and `price_coverage`, inserted with batched JDBC. Every later backend IT uses it · skill: backend-developer

  - Done 2026-12-21 (backend, uncommitted on `003-prices-fx`): the 003 schema is pinned by a new `MarketSchemaIT` (rather than growing `SchemaValidationIT`, following 002's `FundamentalsSchemaIT`); `FundamentalsSchemaIT`, `JobControllerIT`, `MetricControllerIT` and `OpenApiExportIT` updated for the new columns, jobs and `MARKET` group. `MetricResponse` and the guide's group order gained `MARKET`, `PRICE`, `RATIO`. `JobRun.required` grows to 10 (the two new fields are always present, nullable). `./gradlew check` green.

### Worker: schema, settings, rules, run outcome

- [x] T013 After T006–T009 are committed in the backend: run `make sync-schema` in `hl-invest-worker` and confirm the integration test container applies V6–V8 and the edited repeatable migration · skill: python-backend-developer
- [x] T014 Test first in `W-T/unit/config/test_settings.py`, then add to `W/config/settings.py` and new `W/config/eodhd.py` and `W/config/fx.py`:
  - `EODHD_MODE` (`live`|`replay`, default `replay`), `EODHD_FIXTURES_DIR` (default `tests/fixtures/eodhd`), `EODHD_API_TOKEN` (`SecretStr`, optional);
  - `EODHD_DAILY_CALL_BUDGET` (default 9000; > 10000 → exit 2), `EODHD_CALL_RESERVE` (default 300), `EODHD_MAX_RPS` (default 10);
  - `FX_MODE` (`live`|`replay`, default `replay`), `FX_FIXTURES_DIR` (default `tests/fixtures/frankfurter`);
  - the token never appears in `repr`, logs or validation errors (worker-cli.md)

  · skill: python-backend-developer
- [x] T015 [P] Test first in `W-T/unit/model/rules/test_market_rules.py`, then create `W/model/rules/market_rules.py`: a pydantic model plus `load_market_rules(rules_dir)` for the shape in rule-files.md.
  - `history_start` must be ≤ today − 10 years. `drawdown_window_days`, `adtv_window_trading_days`, `adtv_min_bars`, `correction_window_days`, `bulk_catch_up_max_days`, `stale_trading_days` and `fx_stale_days` must be positive integers, with `adtv_min_bars ≤ adtv_window_trading_days`.
  - Check names are limited to `positive_prices`, `high_low_order`, `close_in_range`, `volume_non_negative`, `max_daily_move`. Tolerances are `Decimal`.
  - `fx_currencies` ⊆ ISO 4217 and must include `USD` and `CAD`.
  - `class_conversions`: `ratio` is a positive `Decimal`, and `converts_to` is a ticker string.

  · skill: python-backend-developer
- [x] T016 Create `hl-invest-worker/rules/market-rules.yaml` (1.0.0), exactly as rule-files.md, with the values confirmed by T001. Leave Visa's `class_conversions` out until T081 fills them from the 10-K. Add its line to `hl-invest-worker/rules/VERSIONS.lock`. `W-T/unit/model/rules/test_versions_lock.py` must pass · skill: python-backend-developer
- [x] T017 [P] Add `outcome_detail` and `provider_calls` to `W/model/domain/job_run.py` and `W/repository/job_run/job_run_entity.py`, and let `W/service/job_run/run_recorder.py` finish a run as `SUCCEEDED` with an outcome detail. The `job_run_finished` log gains `outcomeDetail` and `providerCalls`. Tests in `W-T/unit/service/job_run/test_job_run_service.py` · skill: python-backend-developer

### Worker: EODHD client, budget, fixtures

- [x] T018 [P] Test first in `W-T/unit/client/eodhd/test_payloads.py`, then create `W/client/eodhd/payloads.py` with pydantic models for:
  - `eod` rows (`date`, `open`, `high`, `low`, `close`, `adjusted_close` ignored, `volume`), parsed to `Decimal` from strings or numbers, never through float;
  - bulk last-day rows (`code`, `exchange_short_name`, `date`, OHLCV);
  - splits (`date`, `split` as "4.000000/1.000000" → numerator and denominator);
  - dividends (`date` as ex-date, `value`, `currency`);
  - the symbol list (`Code`, `Name`, `Exchange`, `Type`, `Currency`, `Isin`);
  - `/api/user` (`apiRequests`, `dailyRateLimit`)

  · skill: python-backend-developer
- [x] T019 [P] Test first in `W-T/unit/client/eodhd/test_call_budget.py`, then create `W/client/eodhd/call_budget.py`:
  - `CallBudget(allowed)` with `spend(cost)`, which raises `BudgetReached` **before** a request that would cross `allowed`, and `spent`;
  - `allowed_from(user, reserve, configured)` = `min(dailyRateLimit − apiRequests − reserve, configured)`, floored at 0;
  - cases: 450 remaining → a bulk (100) at 400 spent raises; the reserve is respected; a configured budget of 10001 is rejected

  · skill: python-backend-developer
- [x] T020 [P] Test first in `W-T/unit/client/eodhd/test_redaction.py`, then create `W/client/eodhd/redaction.py`: it removes `api_token` from URLs and query dicts, and the logging filter drops it from any event. A test logs a request through the real logging setup and asserts the token string is absent (R-222) · skill: python-backend-developer
- [x] T021 Test first in `W-T/unit/client/eodhd/test_eodhd_client.py`, then create `W/client/eodhd/replay_transport.py` and `W/client/eodhd/eodhd_client.py`.
  - **Replay transport**: maps request path + sorted query (without `api_token`) to files under `EODHD_FIXTURES_DIR`; an unknown URL returns 404 and never touches the network.
  - **Client**: `httpx.AsyncClient`; the token is added in a request hook; throttled to `EODHD_MAX_RPS`; retries 3 times with backoff on connection errors, 429 and 5xx; every call goes through `CallBudget` with its cost from R-201.
  - **Methods**: `user()`, `eod(symbol, from_, to)`, `splits(symbol)`, `dividends(symbol)`, `bulk_day(date)`, `bulk_splits(date)`, `bulk_dividends(date)`, `symbol_list()`.
  - **Log event** `eodhd_request` (path, symbol or date, cost; never the token).
  - **No token in `live` mode**: raises `NoProviderKey`.

  · skill: python-backend-developer
- [x] T022 Create `hl-invest-worker/scripts/record_eodhd.py` (operator-run, never in CI; needs `EODHD_API_TOKEN`; uses the same client and budget):
  - records `eod` from 2007, `splits` and `div` for the R-223 sample (AAPL, GOOGL, GOOG, BRK-A, BRK-B, V, NVDA, TSLA, WMT, CMG, FOX, FOXA, NWS, NWSA, JPM, KO, plus one thin stock chosen from the symbol list with a 63-day median below US$10M);
  - records `SPY.US` history, bulk last day, splits and dividends for 3 fixed dates (including 2020-08-31), `exchange-symbol-list/US` trimmed to the sample plus JPM-PC and AMJB, and one `/api/user`;
  - strips `api_token` from every stored URL and file name, reduces `/api/user` to its call counter (no name or email stored), and prints the calls used (~960: 9 bulk calls at 100 each, P0 2026-12-21, plus ~60 single calls)

  · skill: python-backend-developer
- [x] T023 Operator step (ask the user, wait): the user exports `EODHD_API_TOKEN` in their shell (never in a file). Run `make record-eodhd` (quickstart §4), review `git diff --stat tests/fixtures/eodhd`, and run `grep -r "api_token" tests/fixtures`, which must print nothing. Add `W-T/unit/client/eodhd/test_fixture_files.py`: every fixture parses with T018's models, and no fixture file or name contains `api_token` · skill: python-backend-developer
- [x] T024 [P] Hand-write synthetic price fixtures in `hl-invest-worker/tests/fixtures/synthetic/prices/` (JSON, documented in a README there):
  - `split_4_1` (a 4:1 split mid-series);
  - `reverse_1_10`;
  - `crash_35` (−35% over 20 days, then recovery);
  - `halted` (no bars for 10 trading days, then resumes);
  - `bad_tick` (+80% for one day);
  - `correction` (a bar that changes between two bulk days);
  - `young_listing` (first bar 120 days ago);
  - `multi_class_close` (two classes with ADTVs 8% and then 12% apart);
  - `thin` (a 63-day median of US$6M)

  · skill: python-backend-developer
- [x] T025 Test first (golden) in `W-T/unit/model/domain/test_split_factor.py`, then create `W/model/domain/price_bar.py`, `W/model/domain/corporate_action.py` and `W/model/domain/split_factor.py`, where `factor(splits, t, d)` = Π(numerator/denominator) over splits with `t < effective_date ≤ d`, as an exact `Fraction`. Golden cases:
  - no split → 1;
  - a 4:1 split between t and d → 4;
  - a split on `t` itself is excluded, and a split on `d` is included;
  - 1:10 reverse → 1/10;
  - two splits (2:1, then 3:1) → 6;
  - adjusted price = price ÷ factor, adjusted shares = shares × factor

  · skill: python-backend-developer

**Checkpoint**: Schema migrated, worker synced, market rules validated, EODHD client replays
fixtures within a budget, and the token cannot leak. User stories can start.

---

## Phase 3: User Story 1 — See a company's price history and how far it has fallen (Priority: P1) 🎯 MVP

**Goal**: `prices-daily` loads bars (first load + daily bulk), keeps corrections, computes daily
listing measures and company market cap / EV; the company page shows the price section and chart;
the Companies list shows price, drawdown, market cap and EV, sortable, default by name.

**Independent Test**: After `make run JOB=prices-daily` on fixtures, open Apple: chart smooth across
2020-08-31 with a "4:1 split" marker, "As traded" shows the step, drawdown = close ÷ 52-week high −
1 by hand, the "a fall in price says nothing about value" note visible; Companies opens by name and
sorts by drawdown.

### Tests for User Story 1 ⚠️ (write first, see them fail)

- [x] T026 [P] [US1] Golden test in `W-T/unit/service/measures/test_listing_measures.py` (rule-files.md):
  - a flat series → drawdown 0;
  - `crash_35` → −0.350000 at the trough;
  - a new high → 0;
  - the window boundary: a high 364 days back is inside, 365 days back is outside;
  - `split_4_1` → no false drop;
  - `reverse_1_10` → no false gain;
  - `young_listing` → `SINCE_LISTING`;
  - no row for days whose window is cut by `history_start`;
  - a failed bar is skipped and the previous valid close carries;
  - ADTV median for odd and even counts, one block trade not moving it, fewer than 21 bars → null;
  - drawdown rounded to 6 decimals, half-even

  · skill: python-backend-developer
- [x] T027 [P] [US1] Golden test in `W-T/unit/service/prices/test_bar_checks.py`, one case passing and one failing for each check:
  - `positive_prices`;
  - `high_low_order`;
  - `close_in_range` (0.5% tolerance);
  - `volume_non_negative`;
  - `max_daily_move` (an +80% tick fails; a ×4 move on a 4:1 split day passes after adjustment)

  · skill: python-backend-developer
- [x] T028 [P] [US1] Unit test in `W-T/unit/service/prices/test_calendar.py`: trading days from the reference symbol's history; a bulk day with fewer than `min_bulk_rows` rows is not a trading day; "missed trading days since the last bulk date" excludes weekends and holidays · skill: python-backend-developer
- [x] T029 [P] [US1] Golden test in `W-T/unit/service/measures/test_company_measures.py` (single class):
  - market cap = `shares_outstanding` (latest filed on or before t) × factor(count date, t) × close;
  - a 4:1 split after the cover date → shares × 4;
  - EV = market cap + `total_debt` − `cash` from facts filed on or before t;
  - no `total_debt` fact → `UNAVAILABLE`/`NO_TOTAL_DEBT`, never computed with 0;
  - no cash → `NO_CASH`;
  - scorecard `BANK` → `NOT_MEANINGFUL`/`BANK`, and `INSURANCE` → `INSURANCE`;
  - no share count → market cap null and EV `NO_MARKET_CAP`

  · skill: python-backend-developer
- [x] T030 [US1] Integration test `W-T/integration/test_prices_first_load.py` on fixtures:
  - run `prices-daily` → `SUCCEEDED`, `rule_set_version = market-rules@1.0.0`;
  - every sample listing has bars from 2007 (or since listing), `history_loaded_at` set, splits stored (AAPL 2020-08-31 4/1), `trading_days` filled;
  - `listing_market_measures` has one row per valid bar day after the first window;
  - `company_market_latest` has one row per company, except a multi-class fixture with `class_facts_loaded_at` null: it has listing measures but **no** company measures; after setting the marker, the next run writes its company measures for every historical day, none partial (analysis I1);
  - `provider_calls` equals the replayed costs

  · skill: python-backend-developer
- [x] T031 [US1] Integration test `W-T/integration/test_prices_daily_idempotent.py`: after the first load, two daily runs on the same bulk fixtures → the second writes 0 rows (SC-008), and no measure row is recomputed (`computed_at` unchanged). The daily run after the first load costs exactly 700 calls (5 trailing bulk days + bulk splits + bulk dividends, R-204) both with 5 and with 50 fixture listings, so a normal day's cost does not grow with the universe (SC-012, analysis G5); a daily run above `EODHD_DAILY_CALL_BUDGET / 2` sets `outcome_detail = OVER_HALF_BUDGET`, which Data status shows as a warning · skill: python-backend-developer
- [x] T032 [US1] Integration test `W-T/integration/test_prices_budget_resume.py`:
  - a fake `/api/user` leaves 450 calls → the run ends `SUCCEEDED` with `outcome_detail = BUDGET_REACHED`, committed listings keep their bars, and the rest keep `history_loaded_at` null;
  - the next run (full budget) completes them, with no duplicate rows and the sum of `provider_calls` as expected (FR-027, SC-012)

  · skill: python-backend-developer
- [x] T033 [US1] Integration test `W-T/integration/test_price_correction.py` with the `correction` fixture: the changed bar → `price_bar_revisions` holds the original with its `received_at`; `price_bars` has the new values with `revision = 1`; the stored measures for earlier dates are unchanged; today's measure uses the corrected bar (FR-006) · skill: python-backend-developer
- [x] T034 [P] [US1] Integration test `W-T/integration/test_no_token.py`: `EODHD_MODE=live` without a token → `prices-daily` ends `SUCCEEDED` with `NO_PROVIDER_KEY` and makes no HTTP request (FR-026) · skill: python-backend-developer

### Worker implementation for User Story 1

- [x] T035 [P] [US1] Implement `W/service/prices/bar_checks.py` (pure: checks from `market-rules.yaml`, returns the first failed check name or None) to pass T027 · skill: python-backend-developer
- [x] T036 [P] [US1] Implement `W/service/prices/calendar.py` (pure) to pass T028 · skill: python-backend-developer
- [x] T037 [US1] Create the repositories:
  - `W/repository/price_bar/` (entity and repository): `insert_new(bars)` with ON CONFLICT DO NOTHING; `replace_with_revision(old, new)` copies the old version to `price_bar_revisions` and updates `price_bars` in one statement group, and is the **only** update path; reading the latest bars by listing and range;
  - `W/repository/corporate_action/`: insert only, ON CONFLICT DO NOTHING; a differing provider value is returned for logging as a `CORPORATE_ACTION_CHANGED` issue;
  - a `trading_days` repository

  · skill: python-backend-developer
- [x] T038 [US1] Implement `W/service/prices/corrections.py` (pure: compare a stored bar with an incoming one, then `UNCHANGED` | `NEW` | `CORRECTED`) and use it in T039/T040 · skill: python-backend-developer
- [x] T039 [US1] Implement `W/service/prices/bulk_loader.py`:
  - dates = the trailing `correction_window_days` trading days ∪ missed trading days, up to `bulk_catch_up_max_days`; beyond that, mark affected listings `history_loaded_at = null`;
  - per date, in one transaction: bulk day → map `code` to `listings.provider_symbol` → checks → insert, or correct with a revision; bulk splits and dividends for unread dates; add the trading day;
  - if bulk is unavailable (T001), use the per-listing fallback of R-204

  · skill: python-backend-developer
- [x] T040 [US1] Implement `W/service/prices/backfill_loader.py`: listings with `history_loaded_at IS NULL`, active companies first by `company_market_latest.market_cap` (else `public_float`) descending; `eod` from `history_start`, `splits`, `div` (3 calls); one transaction per listing; set `history_loaded_at`. On a first run with empty `trading_days`, load the calendar from the reference symbol first · skill: python-backend-developer
- [x] T041 [US1] Implement `W/service/measures/listing_measures.py` (pure: a monotonic deque for the rolling max on split-adjusted closes, the 63-day median ADTV, `Decimal` throughout) to pass T026 · skill: python-backend-developer
- [x] T042 [US1] Implement `W/service/measures/share_counts.py` (single class for now: the `shares_outstanding` fact latest filed on or before t, adjusted by factor) and `W/service/measures/company_measures.py` (market cap and EV with statuses) to pass T029 · skill: python-backend-developer
- [x] T043 [US1] Create the repositories in `W/repository/measures/`:
  - `listing_market_measures`: insert only, ON CONFLICT DO NOTHING;
  - `company_market_measures`: insert only;
  - `company_market_latest`: upsert;
  - input readers for facts (`shares_outstanding`, `total_debt`, `cash`, as of a date) and the company scorecard

  · skill: python-backend-developer
- [x] T044 [US1] Implement `W/service/prices/prices_job.py` following worker-cli.md "prices-daily steps" 1–6 and 8 (coverage is added in US5):
  - budget from `/api/user`; calendar; daily bulk first; then backfill; then listing measures (all dates after a backfill, new dates otherwise) and company measures for every trading day with a listing measure but no company measure yet, **skipping** companies that need per-class counts while `companies.class_facts_loaded_at` is null (analysis I1); upsert latest;
  - `BudgetReached` ends cleanly with `outcome_detail = BUDGET_REACHED`, `NoProviderKey` with `NO_PROVIDER_KEY`;
  - summary log `prices_daily_summary` (bars fetched, rejected, written, corrected, listings backfilled, calls)

  · skill: python-backend-developer
- [x] T045 [US1] Register `prices-daily` in `W/runner/registry.py`. Extend `W-T/integration/test_table_access.py`: `prices-daily` writes only `trading_days`, `price_bars`, `price_bar_revisions`, `corporate_actions`, `listing_market_measures`, `company_market_measures`, `company_market_latest`, `price_coverage`, `listings.history_loaded_at` and `job_runs`, and `price_bars` is updated only via `replace_with_revision`. T030–T034 now pass · skill: python-backend-developer

### Backend for User Story 1

- [x] T046 [P] [US1] Golden test in `BE-T/service/SplitBasisServiceTest.kt`, the same cases as T025 (exact `BigDecimal` with `MathContext.DECIMAL128`; the adjusted price rounded to 6 decimals half-even) · skill: backend-developer
- [x] T047 [P] [US1] IT in `BE-T/controller/MarketControllerIT.kt` (seeded with `MarketFixtures`):
  - `GET /api/v1/companies/{id}/market-measures`: today vs `asOf=2020-03-23` (returns the stored row for the latest trading day ≤ asOf, with the trading-date `note` when past); per-listing rows primary first, each with `rulesVersion` (Constitution IX: computed values carry as-of date and rule version);
  - `stale` true when the last valid bar is > 3 trading days old;
  - `marketCapPartial` with `missingClasses`; EV for each status;
  - `asOf` in the future → 422 `AsOfInFuture`; unknown company → 404; unauthenticated → 401

  · skill: backend-developer
- [x] T048 [P] [US1] IT in `BE-T/controller/PriceSeriesIT.kt`: `GET /api/v1/listings/{id}/prices`:
  - `range` 1Y/5Y/10Y/MAX bounds;
  - `basis=ADJUSTED` puts pre-split closes on the asOf basis (AAPL 2020-08-28 ÷ 4), and `AS_TRADED` leaves them unchanged;
  - a split after `asOf` is not applied; failed bars are excluded and counted in `excludedBars`;
  - at most 6,000 points; `splits` lists the effective splits ≤ asOf;
  - unknown listing → 404 `listing-not-found`

  · skill: backend-developer
- [x] T049 [P] [US1] IT in `BE-T/controller/CompanyListSortIT.kt`: the default order is `name,asc` (never drawdown); `drawdown,asc|desc`, `marketCap,*` and `enterpriseValue,*` sort correctly with null values last; every item has `market` (null when no latest row); a page of 50 answers in < 300 ms with 1,500 seeded companies · skill: backend-developer
- [x] T050 [US1] Implement `BE/service/SplitBasisService.kt` (pure: factor from stored splits; adjusts prices and share counts) to pass T046 · skill: backend-developer
- [x] T051 [US1] Create `BE/repository/MarketMeasureRepository.kt` (native SQL: the company and listing rows at the latest `trade_date ≤ asOf`; latest rows for a page of companies), `BE/repository/PriceBarRepository.kt` (valid bars by listing and range) and `BE/repository/CorporateActionRepository.kt` (splits ≤ date) · skill: backend-developer
- [x] T052 [US1] Implement `BE/service/MarketService.kt` (snapshot as of a date, staleness against `trading_days`) and `BE/service/PriceSeriesService.kt` (range, basis, excluded count) · skill: backend-developer
- [x] T053 [US1] Create the DTOs `BE/dto/MarketResponses.kt` (`MarketSnapshot`, `CompanyMarketMeasures`, `ListingMeasures`, `EnterpriseValue`, `PriceSeries`, `PricePoint`, `SplitEvent`; Money as decimal strings, ratios as decimal strings) and `BE/controller/MarketController.kt` with both endpoints, documented with the examples from contracts/openapi.yaml. T047 and T048 pass · skill: backend-developer
- [x] T054 [US1] Extend `BE/service/CompanyService.kt`, `BE/repository/CompanyRepository.kt`, `BE/dto/CompanySummaryResponse.kt` and `BE/dto/CompanyMappings.kt`: join `company_market_latest`; add `market` to `CompanySummary`; add the new `sort` values with `NULLS LAST`; keep the default `name,asc`. T049 passes · skill: backend-developer
- [x] T055 [US1] Re-export `hl-invest-backend/contracts/api.yaml` via `OpenApiExportIT`. Check that it is additive against 002's export (`info.version 1.2.0`; no removed path, field or enum value) and matches `specs/003-prices-fx/contracts/openapi.yaml` · skill: backend-developer

### Frontend for User Story 1

- [x] T056 [US1] Copy `hl-invest-backend/contracts/api.yaml` to `FE/contracts/api.yaml` and run `pnpm generate:api`. Add `getCompanyMarketMeasures(id, asOf?)` and `getListingPrices(listingId, range, basis, asOf?)` to `FE/app/lib/data.ts`, with tests in `FE/app/lib/data.test.ts` · skill: frontend-developer
- [x] T057 [P] [US1] Add `formatRatioPercent` (`−32.1%` with a real minus sign, 1 decimal) and `formatPrice` (2 decimals, 4 under 1.00) to `FE/app/lib/format.ts`, reusing its compact money format. Tests in `FE/app/lib/format.test.ts` · skill: frontend-developer
- [x] T058 [P] [US1] Create `FE/app/ui/market/drawdown.tsx`, `FE/app/ui/market/market-cap.tsx` and `FE/app/ui/market/enterprise-value.tsx`, with tests next to each file:
  - **drawdown**: percentage, formula tooltip on hover and focus, and the fixed text "A fall in price says nothing about value on its own";
  - **market cap**: input tooltip with the share-count date, and "partial: unlisted class not counted";
  - **enterprise value**: the value with debt, cash and fiscal years; "n/m (bank)" / "n/m (insurer)"; "—" with the reason when unavailable; and the exclusions note

  · skill: frontend-developer
- [x] T059 [US1] Create `FE/app/ui/market/price-chart.tsx`, a server component rendering inline SVG (R-218, web-routes.md):
  - a close polyline, the dashed 52-week high, split markers with the text "N:M split", and Y ticks;
  - range and basis links that keep the other query params;
  - a caption for `AS_TRADED`;
  - a visually hidden summary table;
  - empty states "Price history loading", "Not covered by the price provider" and "Market data unavailable"

  Also create `FE/app/ui/market/price-chart-hover.tsx`, a client island for the pointer read-out and arrow keys. Tests next to each file, including jsx-a11y lint · skill: frontend-developer
- [x] T060 [US1] Create `FE/app/ui/market/price-section.tsx`, showing:
  - close and date; 52-week high and date, or "high since listing (N weeks)";
  - drawdown, market cap, EV and ADTV;
  - a stale badge with the last price date;
  - source and retrieval time;
  - the chart;
  - when `asOf` is past, the note "Prices by trading date; may include later provider corrections"

  Wire it into `FE/app/(protected)/companies/[companyId]/page.tsx`, driven by the existing `?asOf=`, `?range=` and `?basis=`, with `<NotAdviceNotice>` kept. Update `FE/app/(protected)/companies/[companyId]/company-page.test.tsx` · skill: frontend-developer
- [x] T061 [US1] Extend `FE/app/ui/companies/companies-table.tsx`, `FE/app/ui/companies/company-filters.tsx` and `FE/app/lib/company-query.ts`:
  - columns for latest close with date, drawdown, market cap, EV and ADTV;
  - sort options for drawdown, market cap and EV, with the **default still name**;
  - companies without market data shown last with a marker;
  - a banner "Market data unavailable" when no row has `market`

  Tests next to each file · skill: frontend-developer
- [x] T062 [US1] Playwright specs:
  - `FE/e2e/company-prices.spec.ts`: Apple's chart has a split marker and switches between Adjusted and As traded; the drawdown note is visible; `asOf=2020-03-23` ends the chart there and shows the note;
  - `FE/e2e/companies-market-columns.spec.ts`: the default order is by name; sorting by drawdown reorders; the sort is kept in the URL

  · skill: frontend-developer

**Checkpoint**: Prices, drawdown, market cap and EV work end to end on fixtures (US1 alone is a
useful release).

---

## Phase 4: User Story 2 — Universe sized and filtered by the market, with all share classes (Priority: P1)

**Goal**: universe-rules 2.0.0 (market-cap size rule, liquidity rule, per-company fallback), every common class as a listing, most-traded primary with margin, per-class share
counts from full filings for market cap, and the universe review list on Data status.

**Independent Test**: After the fixture sequence in quickstart §3: Alphabet (GOOGL primary "most
traded", GOOG), Berkshire (BRK-A, BRK-B), Fox and News Corp show both classes; JPM has no preferred
listings; the thin fixture is not in Companies and appears in Data status's review list as
`NOT_ADMITTED / LIQUIDITY`.

### Tests for User Story 2 ⚠️

- [x] T063 [P] [US2] Test in `W-T/unit/model/rules/test_universe_rules.py`, extended for the 2.0.0 shape (rule-files.md):
  - `size.admission_usd` ≥ `size.market_cap.retain_usd`;
  - `retain_period_months` and `liquidity.retain_period_months` are positive;
  - `primary_switch_margin` is in [0, 1);
  - `measure_preference` is non-empty with values in {`MARKET_CAP`, `PUBLIC_FLOAT`};
  - 1.2.0's other fields are unchanged

  · skill: python-backend-developer
- [x] T064 [P] [US2] Golden test in `W-T/unit/service/universe/test_market_size.py` (R-214):
  - a market-cap measure within 5 trading days → `MARKET_CAP`, otherwise `PUBLIC_FLOAT` with 002's rule;
  - US$2B admits;
  - below US$1B for 11 months → kept with `size_below_since`, and 12 months → `DROPPED`/`BELOW_SIZE_THRESHOLD`;
  - one run ≥ US$1B resets `size_below_since` to null;
  - on the first 2.0.0 run, a company below US$1B is only `KEPT_BELOW_SIZE` (the period counts runs, so nothing can drop before 12 months)

  · skill: python-backend-developer
- [x] T065 [P] [US2] Golden test in `W-T/unit/service/universe/test_liquidity.py`: ADTV ≥ US$10M admits; below for < 3 months → kept with `liquidity_below_since`, and ≥ 3 months → `BELOW_LIQUIDITY_THRESHOLD`; not applied with < 21 bars; the most-traded listing's ADTV is used · skill: python-backend-developer
- [x] T066 [P] [US2] Unit test in `W-T/unit/service/universe/test_listing_classes.py` (R-205):
  - SEC rows × symbol-list `Type` → listings for GOOGL and GOOG, BRK-A and BRK-B, FOX and FOXA, NWS and NWSA;
  - JPM-PC, AMJB, VYLD, GOOGM and GOOGN are never listings;
  - a common ticker missing from EODHD is not added;
  - a company left with none keeps its 002 listing with `NOT_IN_PRICE_PROVIDER`;
  - ExxonMobil's listing override is still honoured;
  - a listing missing from **both** the symbol list and the SEC tickers file → `delisted_on` = its last bar date and no further price loading; missing from only one → not delisted; a delisted primary hands over to the next listing by the primary rule (analysis G1);
  - `provider_symbol` = `<ticker>.US`
  - a ticker change (FB → META fixture) moves `provider_symbol` to `META.US` in the same run and keeps all bars on the listing; if the symbol list lacks the new ticker, the old symbol stays and a `SYMBOL_PENDING` coverage issue is listed; the old ticker missing is not treated as a delisting (analysis G2);

  · skill: python-backend-developer
- [x] T067 [P] [US2] Golden test in `W-T/unit/service/universe/test_primary_rule.py`: `multi_class_close` at +8% → no switch, and at +12% → switch with a `PRIMARY_CHANGED` row carrying both ADTVs; no ADTV → `SEC_FIRST_LISTED`; one listing → `ONLY_LISTING` · skill: python-backend-developer
- [x] T068 [P] [US2] Unit test in `W-T/unit/service/fundamentals/test_xbrl_instance.py` on recorded instance fixtures (Alphabet's latest 10-K, Berkshire's latest 10-K): streaming extraction of `dei:EntityCommonStockSharesOutstanding`, `dei:TradingSymbol` and `dei:SecurityExchangeName` per `us-gaap:StatementClassOfStockAxis` member, with context dates; peak memory under 100 MB on a 30 MB synthetic instance (`tracemalloc`) · skill: python-backend-developer
- [x] T069 [P] [US2] Golden test in `W-T/unit/service/measures/test_company_measures.py`, extended for multi-class:
  - GOOGL + GOOG + unlisted class B via `class_conversions` (ratio 1, GOOGL close);
  - BRK-A + BRK-B, each at its own close;
  - an unlisted class without a rule → `market_cap_partial` with that member in `missing_classes`;
  - a pre-2019 multi-class company without per-class counts → partial

  · skill: python-backend-developer
- [x] T070 [US2] Integration test `W-T/integration/test_universe_2_0.py` on fixtures:
  - `universe-refresh` after `prices-daily` → `rule_set_version = universe-rules@2.0.0`; listings and primaries as in T066/T067;
  - the thin fixture → a `NOT_ADMITTED`/`LIQUIDITY` change row with measured value and threshold, and **no** `companies` row;
  - a company below US$1B → `KEPT_BELOW_SIZE` with `below_since`;
  - with an empty `company_market_latest`, every company uses `PUBLIC_FLOAT` exactly as in 002;
  - with no EODHD token, the run uses 002's rules and records `NO_PROVIDER_KEY`

  · skill: python-backend-developer
- [x] T071 [US2] Integration test `W-T/integration/test_class_facts_run.py` (share counts part): `fundamentals-refresh` on the Alphabet and Berkshire fixtures inserts `class_share_counts` per member (ticker for listed classes, null for Alphabet class B) and sets `companies.class_facts_loaded_at`; a second run inserts nothing · skill: python-backend-developer

### Worker implementation for User Story 2

- [x] T072 [US2] Update `W/model/rules/universe_rules.py` and `hl-invest-worker/rules/universe-rules.yaml` to **2.0.0** exactly as rule-files.md, with `listings.security_types` as confirmed in T001, and update `rules/VERSIONS.lock`. T063 passes · skill: python-backend-developer
- [x] T073 [US2] Add `shares_outstanding_frames(quarters)` to `W/client/edgar/edgar_client.py` (SEC frames for `dei/EntityCommonStockSharesOutstanding/shares/CY<yyyy>Q<n>I`, as for float). Record its fixtures with `make record-edgar` (operator, as in T023; a `SEC_USER_AGENT` in the shell) · skill: python-backend-developer
- [x] T074 [P] [US2] Implement `W/service/universe/listing_classes.py` and `W/service/universe/primary_rule.py` (pure) to pass T066 and T067 · skill: python-backend-developer
- [x] T075 [P] [US2] Implement `W/service/universe/market_size.py` and `W/service/universe/liquidity.py` (pure) to pass T064 and T065 · skill: python-backend-developer
- [x] T076 [US2] Implement `W/service/universe/review_list.py` and `W/repository/universe_change/` (insert only). Extend `W/repository/company/` and `W/repository/listing/` for the new columns and `listing_primary_changes` · skill: python-backend-developer
- [x] T077 [US2] Extend `W/service/universe/universe_job.py` per worker-cli.md "universe-refresh changes":
  - symbol list (1 call), shares frames, one bulk day (100 calls), candidates = estimate ≥ admission ∪ float ≥ admission ∪ active;
  - candidate `eod` for 90 days (1 call each) for ADTV;
  - per company, in one transaction: size, liquidity, listings, primary and change rows;
  - ticker changes move `provider_symbol` (R-205, analysis G2); delistings by R-205 (both sources missing), with prices for delisted listings no longer selected by `prices-daily`;
  - a 300-call reserve; `NoProviderKey` or `BudgetReached` → 002 rules for the remainder, with `outcome_detail`
  - as built: once the symbol list is in, `BudgetReached` stops only further calls. Listings, the primary rule and size on stored market caps still apply (they cost no calls), and an unmeasured newcomer gets no liquidity rule, as in 002

  T070 passes · skill: python-backend-developer
- [x] T078 [US2] Create `W/client/edgar/archive_client.py` (filing `index.json`, then the instance document: `*_htm.xml` for inline XBRL, else the `.xml` instance; same limiter and User-Agent; replay fixtures under `tests/fixtures/edgar/instances/`) and `W/service/fundamentals/xbrl_instance.py` (`iterparse` with `elem.clear()`; cover-page class facts). T068 passes · skill: python-backend-developer
- [x] T079 [US2] Implement `W/service/fundamentals/class_facts.py` (share counts part) and `W/repository/class_share/` (insert only):
  - selection = companies with more than one common listing, or no non-dimensional shares outstanding filed since `multi_class_since_year` (Visa's only one is from 2009); 10-Ks since `class_facts.multi_class_since_year` (fact-rules) not yet read;
  - hook it into `W/service/fundamentals/fundamentals_job.py` after a company's facts load, in the same transaction;
  - add `class_facts` to `W/model/rules/fact_rules.py` and `rules/fact-rules.yaml` (1.3.0 starts here; lock updated)

  T071 passes · skill: python-backend-developer
- [x] T080 [US2] Extend `W/service/measures/share_counts.py` (multi-class from `class_share_counts`, the latest filed on or before t, split-adjusted per class) and `W/service/measures/company_measures.py` (Σ class shares × class close; conversions; partial). T069 passes · skill: python-backend-developer
- [x] T081 [US2] Operator-assisted: read Visa's latest 10-K "as-converted" table for the class B-1 and C conversion rates (and B-2 if present), with their effective dates. Add them to `class_conversions` in `rules/market-rules.yaml` with `source` quoting the filing, bump to 1.1.0 and update the lock. Show the user the numbers and the filing link before committing · skill: python-backend-developer
- [x] T082 [US2] Extend `W-T/integration/test_table_access.py`: `universe-refresh` also writes `listing_primary_changes` and `universe_run_changes`, and `fundamentals-refresh` also writes `class_share_counts`. Run all US2 tests · skill: python-backend-developer

**As built (T068–T079, on the SEC recording of 2026-12-23)**:
- The archive client is two methods on `EdgarClient` (`filing_index`, `filing_document`), not a
  separate `archive_client.py`: same limiter, User-Agent and replay transport.
- Real cover pages showed two things the plan missed: Berkshire's symbols are `BRK.A`/`BRK.B`
  (stored as `BRK-A`/`BRK-B`, the listings' form), and listed notes carry a symbol but no shares
  (dropped). Visa has classes A, B-1, B-2, B-3 and C, so T081 needs four conversion rates.

### Backend for User Story 2

- [x] T083 [P] [US2] ITs:
  - extend `BE-T/controller/CompanyDetailIT.kt`: Alphabet lists GOOGL (primary, `MOST_TRADED`) and GOOG with `shareClass`, `securityType`, `latestClose`, `adtv` with `adtvAsOf` and `adtvRulesVersion`, `historyStatus` and `primaryHistory` (each entry with `previousSecurity`/`newSecurity` as `{exchange, ticker}` objects, never bare tickers, Constitution IX);
  - extend `BE-T/controller/CompanyControllerIT.kt`: `sizeMeasure`, `liquidityBuffer`, `belowSince`, and inactive `BELOW_LIQUIDITY_THRESHOLD` under `status=INACTIVE`;
  - new `BE-T/controller/UniverseChangeIT.kt`: defaults to the latest succeeded universe run; `kind` filter; paged ≤ 100; never-admitted rows have `companyId` null

  · skill: backend-developer
- [x] T084 [US2] Extend `BE/model/Company.kt`, `BE/dto/CompanyDetailResponse.kt`, `BE/dto/CompanySummaryResponse.kt`, `BE/dto/CompanyMappings.kt`, `BE/repository/CompanyRepository.kt` and `BE/service/CompanyService.kt` for the new listing and company fields, and add `BELOW_LIQUIDITY_THRESHOLD` to the inactive reason enum · skill: backend-developer
- [x] T085 [US2] Create `BE/repository/UniverseChangeRepository.kt`, `BE/service/UniverseChangeService.kt`, `BE/dto/UniverseChangeResponse.kt` and `BE/controller/UniverseChangeController.kt` (`GET /api/v1/universe-changes`). Re-export `contracts/api.yaml` (still additive). T083 passes · skill: backend-developer

### Frontend for User Story 2

- [x] T086 [US2] Copy `api.yaml` and run `pnpm generate:api`. Add `listUniverseChanges` to `FE/app/lib/data.ts`. Create `FE/app/ui/market/listings-panel.tsx`, showing every class with ticker, exchange, latest close, ADTV, the primary marker with its reason ("most traded over the last 63 trading days") and the primary history. Use it on the company page. Tests next to the file. Add Playwright `FE/e2e/company-listings.spec.ts` (Constitution VI, analysis G4): Alphabet's page shows GOOGL (primary, "most traded") and GOOG with ticker, exchange, latest close and traded value, and its primary history names each class as exchange + ticker · skill: frontend-developer
- [x] T087 [US2] Extend `FE/app/ui/companies/companies-table.tsx` with the "Below size threshold (kept)" and "Below liquidity threshold (kept)" notes and since-dates, and the inactive reason label for `BELOW_LIQUIDITY_THRESHOLD`. Tests next to the file · skill: frontend-developer
- [x] T088 [US2] Create `FE/app/ui/data-status/universe-review.tsx`: the latest run's changes grouped by kind with `?changeKind=`, rule, measured value vs threshold and since-date; never-admitted names as plain text; `<NotAdviceNotice>` above it. Add it to `FE/app/(protected)/data-status/page.tsx` with a test. Extend `FE/e2e/data-coverage.spec.ts` (the review list shows the thin fixture as not admitted) · skill: frontend-developer

*As built (T086, T088)*: the Playwright specs `company-listings.spec.ts` and the
`data-coverage.spec.ts` review-list test are written but not yet run against the real stack; they
run together with T062. The data read is `fetchUniverseChanges` (named like the other `fetch…`
reads). The kept-below notes sit in the Companies list's Status cell, so the company name stays the
row's accessible name.

**Checkpoint**: The universe runs on market data with every share class; US1 and US2 together are
the smallest release that meets the roadmap row's P1 goals.

---

## Phase 5: User Story 3 — Share counts and per-share history on one basis (Priority: P2)

**Goal**: Share facts on the current (or as-of) split basis with as-filed values kept; Visa and
Berkshire diluted shares from full filings.

**Independent Test**: NVIDIA diluted shares FY2015–2024 on one basis with the S+ marker; with as
known on 2024-01-01 the old basis returns; Visa shows ≥ 10 years in "Class A equivalents".

- [x] T089 [P] [US3] Golden test in `W-T/unit/service/fundamentals/test_class_facts.py`, diluted part, on instance fixtures:
  - Visa: class A diluted weighted-average shares per fiscal year, from `per_class_diluted` (concept and member);
  - Berkshire 2009–2013: class A average shares;
  - each becomes a `diluted_shares` row with `derived_from = ["<concept>[<member>]"]`, `share_class_basis = "Class A equivalents"`, `is_fallback = false`, `change_kind = ORIGINAL`;
  - a year already covered by a non-fallback reported value is not duplicated

  · skill: python-backend-developer
- [x] T090 [P] [US3] Extend `BE-T/controller/FactControllerIT.kt`:
  - NVIDIA-like seed (10:1 split in 2024): `adjustedValue` for share facts filed before the split = value × 10, `splitsApplied` = [2024-06-10 10:1], and `value` is unchanged (as filed);
  - with `asOf=2024-01-01`, `adjustedValue` is null (no split applies);
  - Berkshire with `share_class_basis` (class A) ignores BRK-B's 2010 split;
  - non-share facts never get `adjustedValue`;
  - `shareClassBasis` is shown for Visa's derived rows

  · skill: backend-developer
- [x] T091 [US3] Add `per_class_diluted` and `share_class_basis` to `W/model/rules/fact_rules.py` and `rules/fact-rules.yaml` (1.3.0, rule-files.md), confirming each member and concept name against the recorded instance fixtures. Update the lock · skill: python-backend-developer
- [x] T092 [US3] Extend `W/service/fundamentals/class_facts.py` (diluted part: all 10-Ks of `per_class_diluted` companies, years bounded by `years` when given) and set `companies.share_class_basis` from `share_class_basis` rules during `fundamentals-refresh`. Extend `W-T/integration/test_class_facts_run.py`: Visa gets ≥ 10 years of `diluted_shares` after the run (SC-004). T089 passes · skill: python-backend-developer
- [x] T093 [US3] Extend `BE/repository/FactRepository.kt` (`share_class_basis`), `BE/service/FactService.kt` (`SplitBasisService` over the basis class's splits in `(filed_on, asOf]` for facts with `unit_kind = SHARES`), `BE/model/FactTable.kt`, `BE/dto/FactTableResponse.kt` and `BE/dto/FactMappings.kt` (`adjustedValue`, `splitsApplied`, `shareClassBasis`). Re-export `api.yaml`. T090 passes · skill: backend-developer
- [x] T094 [US3] Run `pnpm generate:api`, then extend `FE/app/ui/companies/fact-cell.tsx` and `FE/app/ui/companies/facts-table.tsx`:
  - share rows show `adjustedValue` when present, with an **S+** marker and `aria-label` "Adjusted to <date> basis: <splits>";
  - the disclosure shows the as-filed value, the filing and each split applied;
  - "in Class A equivalents" when `shareClassBasis` is set

  Tests next to each file. Extend `FE/e2e/company-facts.spec.ts` (an NVIDIA-like fixture with no ×10 step; asOf before the split restores the old basis) · skill: frontend-developer

**As built (T090, T093, T094)**: the basis listing is resolved in `FactRepository.basisListing`
(the class named by `companies.share_class_basis`, through its latest cover-page symbol in
`class_share_counts`; else the primary listing; an unlisted basis class gets no split). Share
facts are those whose `fact_definitions.unit_kind = 'SHARES'`. The worker recorder gained
`--only-003-diluted` for T089/T091/T092 (all Visa 10-Ks, Berkshire's filed 2010–2014).

**As built (T089, T091, T092, T081; recording of 2026-12-23)**:
- Visa: class A diluted shares (`us-gaap:WeightedAverageNumberOfDilutedSharesOutstanding`,
  `us-gaap:CommonClassAMember`) for FY2009–FY2026, from 16 recorded 10-Ks. Before the 2015 4:1
  split they are on the old class A basis; the backend's split adjustment handles that.
- Berkshire: average shares carry **no** class member (rule `member` omitted). Its FY2011 10-K
  reports them 10^6 times too large; a per-class value above 10× the filing's own cover-page
  share total is rejected and counted (`perClassRejected`). FY2010–FY2013 come from later 10-Ks;
  FY2009 keeps its estimate.
- Per-class values replace estimates (F) for the years they cover, never a reported value. In
  those years they are compared only with per-class rows, and the backend's facts table leaves
  the replaced estimates out.
- fact-rules stays **1.3.0** (unreleased; lock hash updated). market-rules becomes **1.1.0** with
  Visa's rates from each 10-K since FY2019, valid from its filing date.

**Checkpoint**: Per-share history is on one basis; SC-003 and SC-004 can be checked.

---

## Phase 6: User Story 4 — Amounts in my base currency (Priority: P2)

**Goal**: ECB rates loaded daily; the user can choose CAD; header and list amounts show converted
values with rate, source and date; facts, drawdown and charts stay native.

**Independent Test**: Settings → CAD: Apple's header and the list show CAD = USD × the stated
rate for the stated date; the facts table, drawdown and chart are unchanged; back to USD removes
the conversions.

- [x] T095 [P] [US4] Golden test in `BE-T/service/FxConversionServiceTest.kt` (rule-files.md FX row):
  - USD→CAD = EUR→CAD ÷ EUR→USD on the same ECB date, rate rounded to 6 decimals;
  - a Saturday price date uses Friday's rates; a rate more than 5 days older than the amount's date → `NO_RATE_WITHIN_THRESHOLD`;
  - base == native → no conversion;
  - amounts rounded half-even to 2 decimals (4 for prices under 1.00)

  · skill: backend-developer
- [x] T096 [P] [US4] IT in `BE-T/controller/UserSettingsIT.kt`:
  - `PATCH /api/v1/users/me {"baseCurrency":"CAD"}` → 200 with the profile, persisted;
  - `"EUR"` → 422 `unsupported-base-currency`; an empty body → 400; unauthenticated → 401;
  - no user row yet → 404;
  - only the caller's row changes (two subjects)

  · skill: backend-developer
- [x] T097 [P] [US4] Worker tests:
  - `W-T/unit/client/frankfurter/test_payloads.py` and `W-T/unit/client/frankfurter/test_frankfurter_client.py` (replay transport; a time-series response → rows of `(EUR, quote, date, Decimal rate)`);
  - integration `W-T/integration/test_fx_run.py`: the first run loads from `history_start`; the second inserts 0 rows (SC-008); a changed published value logs `fx_rate_changed` and is not written; Frankfurter 5xx → `FAILED`, exit 1

  · skill: python-backend-developer
- [x] T098 [US4] Create `W/client/frankfurter/payloads.py`, `W/client/frankfurter/frankfurter_client.py` (`GET /v1/{from}..{to}?base=EUR&symbols=…`; replay transport) and `hl-invest-worker/scripts/record_frankfurter.py`. Record the fixtures (no key needed; the operator runs it) · skill: python-backend-developer
- [x] T099 [US4] Implement `W/service/fx/fx_job.py` and `W/repository/fx/` (insert only, ON CONFLICT DO NOTHING). Register `fx-daily` in `W/runner/registry.py`, and extend `test_table_access.py` (`fx-daily` writes only `fx_rates` and `job_runs`). T097 passes · skill: python-backend-developer
- [x] T100 [US4] Add `PATCH /api/v1/users/me` to `BE/controller/UserController.kt`, `BE/service/UserService.kt` and `BE/repository/UserRepository.kt` (update `base_currency` by `auth0_subject` only), with a `UserSettingsPatch` DTO validated at the boundary (enum `USD`, `CAD`; errors with JSON Pointer). T096 passes · skill: backend-developer
- [x] T101 [US4] Create `BE/repository/FxRateRepository.kt` and `BE/service/FxConversionService.kt` (pure plus a rate lookup). Add `closeConverted`, `marketCapConverted`, `adtvConverted` and `EnterpriseValue.converted` to the list and market-measures responses, using the caller's `base_currency` (resolved once per request from the token). Never convert in the facts or prices endpoints. Re-export `api.yaml`. T095 passes, and MarketControllerIT and CompanyListSortIT gain the CAD cases · skill: backend-developer
- [x] T102 [US4] Run `pnpm generate:api`, then create the Settings page:
  - `FE/app/(protected)/settings/page.tsx`, `FE/app/(protected)/settings/actions.ts` (server action → `PATCH /api/v1/users/me`, then `revalidatePath('/', 'layout')`) and `FE/app/ui/settings/base-currency-form.tsx` (a radio group with a labelled fieldset);
  - add **Settings** to `FE/app/ui/nav-links.tsx`; add `/settings` to `FE/app/robots.ts` disallow; page metadata `Settings · HL Invest`, noindex;
  - tests next to each file, and update `FE/app/seo.test.ts`

  · skill: frontend-developer
- [x] T103 [US4] Create `FE/app/ui/market/converted-amount.tsx`: "CAD 5.02 T" under the native amount, with the tooltip "@ 1.372370 on 2026-12-17 (ECB)", or "CAD n/a: no rate within 5 days". Use it in `price-section.tsx`, `market-cap.tsx`, `enterprise-value.tsx` and `companies-table.tsx`. Tests next to each file · skill: frontend-developer
- [x] T104 [US4] Playwright `FE/e2e/settings-base-currency.spec.ts`: switch to CAD → the converted amounts appear in the company header and the list, and the facts table and chart are unchanged; switch back → they disappear · skill: frontend-developer

**As built (T095–T103; T104 written, runs with T062)**:
- The ECB recording (`make record-frankfurter`, one public request, no key) holds 5,115 daily
  dates. Frankfurter answers a range that starts on a holiday with the previous working day too
  (2006-12-29 for `2007-01-01..`); the client keeps only dates inside the asked range.
- `fx-daily` starts the day after the oldest quote's last stored date, so a newly added quote
  reloads from `history_start`. A differing published value counts as rejected.
- `ConversionUnavailable` also carries `currency` (additive), so the UI can say "CAD n/a".
- `ListingMeasures` gained optional `closeConverted` and `adtvConverted`: the company header
  reads close and traded value from the primary listing's measures.
- `{}` is a 422 naming `#/baseCurrency`; a missing body is a 400.

**Checkpoint**: Base currency works; SC-007 can be checked.

---

## Phase 7: User Story 5 — See price and FX data health (Priority: P3)

**Goal**: `price_coverage` per listing; Data status shows the new jobs (outcome, calls), price
coverage with issue lists, and FX freshness.

**Independent Test**: With the `halted` and `bad_tick` fixtures loaded, Data status lists the
halted listing under Stale and the bad tick under Failed bars, each linked to its company.

- [x] T105 [P] [US5] Golden test in `W-T/unit/service/prices/test_coverage.py`:
  - `gap_days` counts only trading days between the first and last bar (weekends and holidays are not gaps);
  - `halted` → 10 gap days; `bad_tick` → `failed_bars = 1`;
  - `corrections_30d` from revisions; `years` to 1 decimal;
  - `split_mismatch` when a provider split has no `SPLIT` share fact change within 15 months, and when a `SPLIT` change has no provider split;
  - `history_status` is `LOADING`, `LOADED` or `NOT_IN_PRICE_PROVIDER`

  · skill: python-backend-developer
- [x] T106 [P] [US5] Extend `BE-T/controller/CoverageControllerIT.kt`:
  - `GET /api/v1/coverage` includes `prices` (all counts, `latestTradingDay`) and `fx` (`latestRateDate`, `stale` after 5 days);
  - `GET /api/v1/coverage/listings?issue=` returns each issue (STALE is decided at read time against `trading_days`); a missing issue → 400;
  - paged ≤ 100

  · skill: backend-developer
- [x] T107 [US5] Implement `W/service/prices/coverage.py` (pure) and `W/repository/price_coverage/` (replace per listing). Call it as step 7 of `prices_job.py` for the affected listings. T105 passes, and T030 asserts `price_coverage` rows · skill: python-backend-developer
- [x] T108 [US5] Extend `BE/repository/CoverageRepository.kt`, `BE/service/CoverageService.kt`, `BE/dto/CoverageResponses.kt` and `BE/controller/CoverageController.kt` (the prices and fx blocks; `/coverage/listings`). Re-export `api.yaml`. T106 passes · skill: backend-developer
- [x] T109 [US5] Run `pnpm generate:api`, then:
  - extend `FE/app/ui/data-status/job-panel.tsx` to show `outcomeDetail` ("Stopped at the daily call budget: continues next run" / "No price provider key: market data unavailable") and `providerCalls`;
  - create `FE/app/ui/data-status/price-coverage.tsx` with the counts, latest trading day, FX freshness and `?priceIssue=` tabs listing listings linked to their company;
  - add it to `FE/app/(protected)/data-status/page.tsx`, with tests next to each file

  · skill: frontend-developer
- [x] T110 [US5] Playwright `FE/e2e/data-status-prices.spec.ts`: the two new job panels; a stale listing and a failed bar listed and linked; the budget-reached text for a seeded run · skill: frontend-developer

**As built (T105–T109; T110 written, runs with T062)**:
- Coverage covers every live listing of an active company, with or without a provider symbol, and
  deletes rows of listings no longer covered. It is a fresh picture each run, so its rows are not
  counted as written (the idempotency tests stay at 0).
- `split_mismatch` is judged only once a split's 15 months have passed, only for splits and SPLIT
  changes on or after the first bar, and only for companies with one live listing: a class split
  of a multi-class company (BRK-B 2010) can leave class-A-basis share facts unchanged.
- `tenYearsOrSinceListing` counts `years >= 10` or a first bar after the calendar's first trading
  day (the class started trading after `history_start`), so the backend needs no copy of the
  history start setting.
- FX is stale with no rate at all, or when the latest ECB rate is older than `fx_stale_days` (5).

**Checkpoint**: All five stories work on fixtures.

---

## Phase 8: Deployment

**Purpose**: Release in the order of contracts/deployment.md and prove the success criteria on the
homelab.

- [x] T111 Run quickstart §3 end to end locally (the worker replay sequence and the app, signed in) and tick each expected result. Fix anything that fails before releasing · skill: none
- [x] T112 Operator step (ask the user, wait): storage check (deployment.md) with `homelab:hl-deploy-status` and the homelab KUBECONFIG prefix (memory): the CloudNativePG cluster volume size and free space. Continue only with ≥ 5 GB free. Otherwise propose a later `history_start` (a rule-version bump) and wait for the user's choice · skill: homelab:hl-deploy-status
- [x] T113 [P] In `hl-helm/charts/apps/hl-invest/`:
  - add the `prices-daily` (`30 1 * * 2-6`, 7200 s, 768Mi) and `fx-daily` (`0 17 * * 1-5`, 900 s, 256Mi) entries to `worker.jobs`;
  - set `fundamentals-refresh` `activeDeadlineSeconds: 7200`;
  - add env `EODHD_MODE=live`, `FX_MODE=live` and `EODHD_DAILY_CALL_BUDGET=9000`, and the secret key `eodhd_api_token → EODHD_API_TOKEN` under `worker.secrets.sec`;
  - update `ci/default-values.yaml`; bump the chart to 0.5.0

  `helm template` must render five CronJobs, and `scripts/validate.sh` must pass (quickstart §2) · skill: homelab:hl-service-config
- [x] T114 Operator step (ask the user, wait): the user writes `eodhd_api_token` to Vault at `kv/apps/hl-invest/worker` (homelab KUBECONFIG prefix). Confirm the key exists without printing its value · skill: none
- [ ] T115 Ask the user, then release in order (deployment.md "Rollout order"), each only after its gate is green:
  1. backend PR: check V6–V8 applied and the new endpoints answer 401 unauthenticated;
  2. worker PR;
  3. hl-helm PR (the deploy PRs are opened by hand with `scripts/bump-image.py`, as in 002);
  4. frontend PR, last

  Verify each with `homelab:hl-deploy-status` · skill: homelab:hl-deploy-status
- [ ] T116 Ask the user, then start the first runs by hand in the order of deployment.md step 4 (analysis I1): `fx-daily`; `universe-refresh`; `fundamentals-refresh` (class counts); then `prices-daily`, repeated on following days until Data status shows `historyLoading = 0` (never more than 10,000 calls a day, SC-012). Check that no multi-class company has a partial market cap on any historical day. Record durations, `providerCalls` and Postgres memory and disk after each run · skill: homelab:hl-deploy-status
- [ ] T117 Create `specs/003-prices-fx/validation.md` (002's structure) and record quickstart §5:
  - SC-001 (≥ 98% of listings current, with ≥ 10 years or since listing);
  - SC-002 (30 closes within 0.5% of a public source);
  - SC-003 (5 splits);
  - SC-004 (Visa, Berkshire);
  - SC-005 (multi-class sample);
  - SC-006 (the first 2.0.0 universe run's change list, by kind, with 10 hand-checked);
  - SC-007 (20 conversions);
  - SC-008 (re-runs write 0 rows);
  - SC-010 (page timings);
  - SC-011 (guide entries);
  - SC-012 (calls per day);
  - SC-013 (10 EV values)

  · skill: none
- [ ] T118 Start the 4-week watch (quickstart §6, SC-009). Record in `validation.md`, for each trading day, whether prices and drawdown were in the app by 06:00 UTC, and for each Sunday the universe review. In the first week, also check from each `prices-daily` run's log line `bulk_latest_date` that the 01:30 UTC run received the previous trading day; if any run got an older date, move the CronJob later (up to 04:00 UTC) with an hl-helm PR (analysis G6). Log any failure as a new task · skill: none

**As built (2026-12-23):**
- T062, T104, T110: the full Playwright suite ran against the local stack (backend local profile,
  worker replay runs, the Auth0 dev-tenant user): 56 specs, 2 skipped (`failures.spec.ts` needs a
  second server), the rest pass. Fixed while running: 002 specs that did not expect 003's
  additions (the Market group in the Metrics guide, the second status line and the Price coverage
  region on Data status, `TRUNCATE job_runs CASCADE` for `universe_run_changes`), ambiguous
  locators, two-decimal share counts, a streamed list read before it rendered, and the CAD spec
  seeding bars for its chart. The Metrics-guide hover spec once timed out in Auth0 sign-in and
  passed on rerun.
- T113: chart 0.5.0. `ci/default-values.yaml` needed no change (it holds only ingress hosts).
  Five CronJobs render; `scripts/validate.sh` passes. **The Vault key must exist before this
  merges**: every worker CronJob reads `eodhd_api_token` from the synced secret, so without it
  every job, not only the price jobs, fails to start (T114 before T115 step 3).
- T114 (2026-12-24): the user wrote `eodhd_api_token` to `kv/apps/hl-invest/worker` with `kv patch`
  (the root token and the key passed over stdin, never displayed); confirmed by length only.
- T112 (2026-12-24): passed. `postgres-1` on `alex-thinkcentre-m710q`; the data volume is the
  node disk (`local-path` does not enforce the chart's 5Gi): 233 GB, 28 GB used, **194 GB free**.
  `hl_invest` is 345 MB; the first price load adds ~2.5 GB. `history_start` stays 2007-01-01. The
  chart's 5Gi is left as is: `local-path` cannot expand a volume, so raising it would only leave
  the cluster resource stuck; it is a label here, not a limit.
- T111: the worker replay sequence passed: the repeat `prices-daily` wrote 0 rows (SC-008);
  `EODHD_DAILY_CALL_BUDGET=450` stopped at 400 calls with `BUDGET_REACHED` and the next run
  finished, with no duplicate bars (FR-027). The quickstart's `EODHD_FAKE_REMAINING` was never
  built; the budget variable is the equivalent and the quickstart now says so. **Found:** market
  cap before a multi-class company's first per-class count (fundamentals-refresh reads only the
  latest 10-K's cover page) is the single company-wide total × the primary close, marked partial.
  For Berkshire that total is in class A equivalents, so 2010–Feb 2026 shows US$0.1–0.5B instead
  of hundreds of billions; Alphabet shows no market cap before Feb 2026. Stored measures are never
  recomputed, so this must be settled before the first live `prices-daily`. **Resolved
  (2026-12-24, user's choice "load past 10-Ks"):** `fact-rules.yaml` 1.3.0 reads class counts from
  every 10-K since 2009 (the first XBRL year; pre-2019 instances report shares per class member,
  and a member's ticker comes from a later filing); a day before a company's first class count
  has no market cap, never a total priced as one class; and `prices-daily` uses loaded class
  counts whenever they exist (Visa's 2009 total had switched them off) and treats only a total
  filed since 2019 as making them unneeded. Replay check: Berkshire 2012-06-29 US$206B, 2015
  US$336B, 2020-03-23 US$397B, none partial; Visa before 2019 is class A only, partial, naming
  classes B and C (their conversion rates start in 2019; earlier rates would be a
  `market-rules` addition). Live, about 2 SEC requests per 10-K per multi-class company, once.

---

## Phase 9: Polish & Cross-Cutting Concerns

- [x] T119 [P] Backend performance IT: extend `BE-T/controller/CompanyPerformanceIT.kt` with 1,500 `company_market_latest` rows (the list sorted by drawdown < 300 ms) and a 5,000-bar listing (`MAX` prices < 300 ms; market-measures asOf < 100 ms on 7 M seeded measure rows, or a documented smaller seed with an `EXPLAIN` showing an index-only path) (SC-010) · skill: backend-developer
- [x] T120 [P] Update `hl-invest-worker/README.md` (the new jobs, env vars, call budget, recording scripts, never commit the token) and `hl-invest-worker/.env.example` (no values) · skill: python-backend-developer
- [x] T121 [P] Update the docs:
  - `docs/architecture.md`: §4 "Prices" open question resolved (as traded plus split factors, R-202); §7 schedule rows; §9 rows for 003 marked decided;
  - `docs/roadmap.md`: row 003 status; remove "Before starting 003" once T001 is done;
  - `docs/metrics.md` and `R__fact_definitions.sql` in step

  · skill: none
- [ ] T122 Final gates in all four repos (quickstart §2), a constitution re-check against plan.md's table, and a final `git status` in each repo showing nothing uncommitted · skill: none

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (1)**: T001 can run in parallel with T002 → T003 → T004. T001 must be done before
  T016, T018–T023 and T039 (its results set rule values, payload shapes and the bulk fallback).
- **Foundational (2)**:
  - backend: T005 → T006–T009 → T010–T012;
  - worker: T013 after T006–T009 are committed; T014–T017 after T013; T018–T020 in parallel, then T021 after them, T022 after T021, T023 after T022; T024 at any time; T025 after T013.
- **US1 (3)**: after Foundational.
- **US2 (4)**: after Foundational; worker T077 and T080 need US1's T042–T044 (measures and the
  prices job); backend and frontend halves need only Foundational and US1's T054/T061 (shared
  files).
- **US3 (5)**: T091 and T092 need US2's T078–T079 (instance parser, class-facts step); the
  backend and frontend parts need Foundational and US1's T050 (`SplitBasisService`).
- **US4 (6)**: after Foundational; T101 and T103 touch US1's market DTOs and components, so they
  come after T053 and T058–T061.
- **US5 (7)**: T107 after US1's T044; the backend and frontend parts after Foundational.
- **Deployment (8)**: after all five stories (or after US1 + US2 for a first release; see
  below).
- **Polish (9)**: T119–T121 at any time after the stories; T122 last.

### User Story Dependencies

```text
Setup ─▶ Foundational ─┬─▶ US1 (P1, MVP) ─┬─▶ US2 worker (universe 2.0.0, class counts) ──▶ US3 worker (diluted)
                       │                  ├─▶ US4 conversions on market DTOs/components
                       │                  └─▶ US5 worker (coverage step)
                       ├─▶ US2/US3/US4/US5 backend + frontend tracks (after their shared files)
                       └──────────────────────────────── all ──▶ Deployment ──▶ Polish
```

### Within Each User Story

- Tests first, failing. Worker order: domain → pure services → repositories → job → registry.
  Backend order: repository → service → DTO and controller → contract export. Frontend order:
  contract copy → `generate:api` → `data.ts` → UI leaves → page → e2e.
- Files edited by several tasks, in order, never in parallel:

  | File | Tasks |
  |---|---|
  | `FE/app/lib/data.ts` | T056, T086 |
  | `companies-table.tsx` | T061, T087, T103 |
  | `price-section.tsx` | T060, T103 |
  | `data-status/page.tsx` | T088, T109 |
  | `CompanyService.kt` | T054, T084 |
  | `MarketController`/DTOs | T053, T101 |
  | `fundamentals_job.py` | T079, T092 |
  | `class_facts.py` | T079, T092 |
  | `company_measures.py` | T042, T080 |
  | `universe_job.py` | T077 |
  | `registry.py` | T045, T099 |
  | `test_table_access.py` | T045, T082, T099 |
  | `fact-rules.yaml` | T079, T091 |
  | `market-rules.yaml` | T016, T081 |
  | `hl-invest-backend/contracts/api.yaml` | T055, T085, T093, T101, T108 |

### Parallel Opportunities

- **Setup**: T001 alongside T002–T004.
- **Foundational**: T010, T011 together; T015, T017 together; T018, T019, T020 together; T024
  alongside T021–T023.
- **US1**: T026–T029 and T034 together; T035, T036 together; T046–T049 together; T057, T058
  together. The worker track (T035–T045), the backend track (T050–T055) and the frontend track
  (T056–T062, after T055) run side by side.
- **US2**: T063–T069 together; T074, T075 together; T083 alongside the worker track.
- **US3**: T089, T090 together.
- **US4**: T095, T096, T097 together; the worker (T098–T099) and backend (T100–T101) tracks side
  by side.
- **US5**: T105, T106 together.
- **Deployment**: T113 alongside T111–T112.

---

## Parallel Example: User Story 1

```bash
# Golden and unit tests first, together:
Task: "test_listing_measures.py, test_company_measures.py in hl-invest-worker/tests/unit/service/measures/"
Task: "test_bar_checks.py, test_calendar.py in hl-invest-worker/tests/unit/service/prices/"
Task: "SplitBasisServiceTest.kt, MarketControllerIT.kt, PriceSeriesIT.kt, CompanyListSortIT.kt in hl-invest-backend"

# Then three tracks:
Task: "Worker: bar_checks/calendar → repositories → bulk/backfill loaders → measures → prices_job → registry"
Task: "Backend: SplitBasisService → repositories → MarketService/PriceSeriesService → MarketController → list sorts → api.yaml"
Task: "Frontend (after api.yaml): generate:api → data.ts → drawdown/market-cap/EV → PriceChart → price section → table → e2e"
```

## Parallel Example: User Story 2

```bash
Task: "test_market_size.py, test_liquidity.py, test_listing_classes.py, test_primary_rule.py in hl-invest-worker/tests/unit/service/universe/"
Task: "test_xbrl_instance.py in hl-invest-worker/tests/unit/service/fundamentals/"
Task: "CompanyDetailIT.kt, CompanyControllerIT.kt, UniverseChangeIT.kt in hl-invest-backend"
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. T001 (the Phase 0 EODHD check) and Setup; Foundational, including fixture recording.
2. US1: `prices-daily` + price section + list columns.
3. **Stop and validate**: quickstart §3 for Apple and the synthetic series. Drawdown, the split
   handling and the budget guard are the riskiest parts, and they are proven here first.

### Incremental Delivery

1. US1 → prices and drawdown (a release on its own; market cap is partial for multi-class
   companies until US2).
2. US2 → the universe on market data, with all classes. US1 + US2 cover the roadmap row's P1
   goals.
3. US3 → share facts on one basis, plus Visa and Berkshire.
4. US4 → base currency.
5. US5 → price health on Data status.
6. Deployment once all are green locally (or US1 + US2 first if the user prefers; the Vault key,
   storage check and chart change are needed by the first release).

---

## Notes

- `[P]` = different files, no dependency on an unfinished task.
- Never call EODHD, Frankfurter or the SEC from tests or local runs; only the recording scripts
  (operator tasks T022–T023, T073, T098) and the deployed worker.
- `EODHD_API_TOKEN` and `SEC_USER_AGENT` are secrets: never commit, log or print them. A test
  guards the fixtures (T023).
- `price_bars` changes only through `replace_with_revision`. Every other market table is insert
  only, except `company_market_latest` and `price_coverage` (derived and replaced).
- No flags, rankings or "cheap" signals in this feature. Drawdown always carries its note, and the
  list never defaults to drawdown order.
- Commit after each task or logical group; stop at any checkpoint to validate the story alone.
