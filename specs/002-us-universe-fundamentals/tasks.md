---

description: "Task list for 002-us-universe-fundamentals"
---

# Tasks: US Universe and Fundamentals

**Input**: Design documents from `/specs/002-us-universe-fundamentals/`

**Prerequisites**: plan.md, spec.md, research.md (R-101 … R-122), data-model.md, contracts/
(openapi.yaml, worker-cli.md, rule-files.md, web-routes.md, deployment.md), quickstart.md

**Tests**: REQUIRED. Constitution VI ("tests ship with the code", NON-NEGOTIABLE) and research
R-122 map every success criterion to a test. Within each story, write the tests with the code and
see each new test fail before the code that satisfies it exists. Mapping, fiscal-year, check, gap
and classification logic gets **golden tests** with hand-checked expected values.

**Organization**: Tasks are grouped by user story (spec.md US1 … US4) so each story can be built
and checked on its own. Deployment has its own phase after the stories.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story the task belongs to (US1 … US4)
- Every task ends with `· skill: <name>`. Load that skill before starting; its definition of done
  is part of the task's done (plan.md "Skills that drive the implementation"). Where a skill and
  the constitution (v1.1.0) disagree, the constitution wins.

## Path Conventions

All paths are relative to the spec repo root
`/Users/valyalkin/Documents/Projects/hl-investment-opportunity-spec/`.

- `hl-invest-backend/` — worktree of `valyalkin/hl-invest-backend`, branch
  `002-us-universe-fundamentals`. Package `com.valyalkin.hlinvest`: main code under
  `hl-invest-backend/src/main/kotlin/com/valyalkin/hlinvest/` (written below as `BE/`), tests
  under `hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/` (written as `BE-T/`),
  migrations under `hl-invest-backend/src/main/resources/db/migration/` (written as `MIG/`).
- `hl-invest-worker/` — worktree, same branch. Import root `hl-invest-worker/src/`; tests in
  `hl-invest-worker/tests/` (`unit/` mirrors `src/`; `integration/` runs on the Flyway schema).
- `hl-invest-frontend/` — worktree, same branch. Unit tests sit next to the file
  (`*.test.ts(x)`); Playwright specs in `hl-invest-frontend/e2e/`.
- `hl-helm/` — worktree of the homelab chart repo, same branch; chart
  `hl-helm/charts/apps/hl-invest/`.
- Commit inside the service repos (the spec repo ignores them), Conventional Commits, after each
  task or logical group. Merging to `main` in a service repo releases it: only after its gate is
  green and the user agrees.
- The fact keys used everywhere (rule file, migration, API, UI) are the keys in
  `docs/metrics.md`. Never invent a key that is not there.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Every repo is on a fresh `002-us-universe-fundamentals` branch from an up-to-date
`main`, and the worker has its two new dependencies.

- [X] T001 Operator step (ask the user, wait): resolve the open onboarding branches (research R-101): `hl-invest-backend` on `onboard/homelab`, `hl-invest-worker` on `docs/local-run`, `hl-helm` on `onboard/hl-invest-worker`; `hl-invest-frontend` is detached at `origin/main` with an untracked `AGENTS.md`. For each, show `git -C <repo> log --oneline origin/main..HEAD` and `git status --short`, and ask whether to merge (via PR) or abandon. Do not push, merge or delete anything without the user's answer · skill: none
- [X] T002 After T001: in each of `hl-invest-backend`, `hl-invest-worker`, `hl-invest-frontend`, `hl-helm` run `git fetch origin && git switch -c 002-us-universe-fundamentals origin/main` (keeping the untracked `AGENTS.md` untouched in the frontend); check each prints `002-us-universe-fundamentals` for `git branch --show-current` and has a clean tree apart from known untracked files · skill: none
- [X] T003 Check preconditions (quickstart §1–2): on the new branches, `./gradlew check` (backend), `make sync-schema && make check` (worker), `pnpm install && pnpm typecheck && pnpm lint && pnpm test` (frontend) and `helm template charts/apps/hl-invest -f charts/apps/hl-invest/ci/default-values.yaml` (hl-helm) are all green **before** any 002 change. Stop and report if any fails · skill: none
- [X] T004 [P] Add `httpx` and `pyyaml` (plus `types-PyYAML` in the dev group for `mypy --strict`) to `hl-invest-worker/pyproject.toml` with `uv add`, commit the updated `hl-invest-worker/uv.lock`; no `tenacity`, no `pytest-httpx` (research R-121) · skill: python-backend-developer

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, contract plumbing, rule files, the EDGAR client and fixtures that every
story needs.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

### Backend: schema (lands first; the worker syncs from it)

- [X] T005 Extend `BE-T/repository/SchemaValidationIT.kt` with failing checks for the new schema (data-model.md): tables `companies`, `listings`, `listing_ticker_history`, `fact_definitions`, `filings`, `financial_facts`, `fact_gaps`, `company_coverage` exist with their columns; check constraints reject `scorecard_model='OTHER'`, `status='DELETED'`, `exchange_mic='XLON'`, `period_kind='QUARTER'`, `reason='ZERO'`, `fact_definitions.key='Bad-Key'`; `companies.inactive_reason`/`inactive_since` set iff `INACTIVE`; `public_float`/`public_float_as_of`/`public_float_source` all null or all set; `filings.source` and `financial_facts.source` are not null and reject anything but `'EDGAR'` (Constitution III); a second primary listing for the same company (both `delisted_on IS NULL`) fails; `financial_facts` unique key rejects a duplicate `(company_id, fact_key, period_end, period_start, accession_number)` including when `period_start` is null (NULLS NOT DISTINCT); `financial_facts.fact_key` with no definition fails the FK; `job_runs.rule_set_version` exists and is nullable; `jobs` has rows `universe-refresh` and `fundamentals-refresh` with `stale_after = 14 days`, `max_duration = 1 hour`; `fact_definitions` has every key listed in `docs/metrics.md` · skill: backend-developer
- [X] T006 Create `MIG/V3__create_companies_and_listings.sql`: tables `companies`, `listings`, `listing_ticker_history` exactly as data-model.md (types, nullability, every `CHECK`: `reporting_standard IN ('US_GAAP','IFRS')`, `scorecard_model IN ('GENERAL','BANK','INSURANCE','REIT')`, `status IN ('ACTIVE','INACTIVE')`, `inactive_reason IN ('NOT_LISTED','BELOW_SIZE_THRESHOLD','NOT_A_10K_FILER','NO_RECENT_ANNUAL_REPORT','EXCLUDED_TYPE')` set iff `INACTIVE`, `below_retain_count smallint NOT NULL DEFAULT 0 CHECK (below_retain_count >= 0)`, `public_float_source IN ('EDGAR')` with the all-or-none rule for the three float columns, `cik > 0`, `exchange_mic IN ('XNYS','XNAS')`, `valid_to >= valid_from`); indexes `UNIQUE (cik)`, `(status, name)`, `(status, public_float DESC)`, `lower(name)`, partial unique `(company_id) WHERE is_primary AND delisted_on IS NULL`, `UNIQUE (company_id, ticker) WHERE delisted_on IS NULL`, `lower(ticker)` on `listings` and on `listing_ticker_history`; PK `(listing_id, valid_to)` · skill: backend-developer
- [X] T007 Create `MIG/V4__create_fact_tables.sql`: `fact_definitions` (table only, empty; `key` `CHECK (key ~ '^[a-z][a-z0-9_]*$')`, `statement_group IN ('INCOME_STATEMENT','BALANCE_SHEET','CASH_FLOW','SHARES','FINANCIALS','REIT')`, `unit_kind IN ('MONEY','SHARES','PER_SHARE')`, `scorecards varchar(16)[]`), then `filings` (`form IN ('10-K','10-K/A','10-KT','10-KT/A')`, `source varchar(16) NOT NULL CHECK (source IN ('EDGAR'))`, index `(company_id, filed_on DESC)`), `financial_facts` (`period_kind IN ('ANNUAL','TRANSITION')`, `derived_from text[] NULL`, `change_kind varchar(16) NOT NULL CHECK (change_kind IN ('ORIGINAL','RESTATEMENT','SPLIT'))`, `source varchar(16) NOT NULL CHECK (source IN ('EDGAR'))`, `value numeric(28,6)`, `period_end >= period_start`, FKs to `companies`, `fact_definitions`, `filings`; `UNIQUE NULLS NOT DISTINCT (company_id, fact_key, period_end, period_start, accession_number)`; index `(company_id, fact_key, period_end, filed_on DESC)`), `fact_gaps` (`reason IN ('NOT_REPORTED','NO_MAPPED_LINE','FAILED_CHECK')`, `check_name` set iff `FAILED_CHECK`, PK `(company_id, fact_key, fiscal_year)`), `company_coverage` (gap counts `>= 0`, `core_years jsonb`, indexes `(min_core_years)`, `(fundamentals_stale_after)`), all per data-model.md · skill: backend-developer
- [X] T008 Create `MIG/V5__add_data_jobs.sql`: `ALTER TABLE job_runs ADD COLUMN rule_set_version varchar(48) NULL`; insert `jobs` rows `universe-refresh` / "Universe refresh" and `fundamentals-refresh` / "Fundamentals refresh", each `stale_after = interval '14 days'`, `max_duration = interval '1 hour'`, with fixed UUIDs written in the migration (generate two v4 UUIDs once and keep them) · skill: backend-developer
- [X] T009 Create `MIG/R__fact_definitions.sql`: `INSERT … ON CONFLICT (key) DO UPDATE` one row per fact in `docs/metrics.md` (income statement, balance sheet, cash flow, shares/cover, Financials extras, REIT extras), with `name`, `statement_group`, `sort_order` (doc order), `short_meaning` (≤ 200 chars, one line), `explanation` ("In plain words"), `feeds` ("What it feeds"), `scorecards` mirroring `not_applicable` in `fact-rules.yaml` (rule-files.md; research R-114): `net_interest_income`, `credit_loss_provision`, `noninterest_expense` → `{BANK}`; `real_estate_depreciation`, `gain_on_property_sales` → `{REIT}`; `cost_of_revenue`, `gross_profit`, `ppe_net` → `{GENERAL}`; `current_assets`, `current_liabilities`, `capex` → `{GENERAL,REIT}`; `retained_earnings` → `{GENERAL,BANK,INSURANCE}`; `total_debt` → `{GENERAL,INSURANCE,REIT}`; every other key (including optional `stock_based_compensation`) → all three, `unit_kind`, `is_optional` (true only for `stock_based_compensation`, `short_term_borrowings`, `goodwill`, `intangibles`, `goodwill_impairment`, `operating_lease_liabilities`, `preferred_dividends`, `preferred_equity`); include `preferred_dividends` (INCOME_STATEMENT) and `preferred_equity` (BALANCE_SHEET), scorecards all four; `operating_lease_liabilities` (BALANCE_SHEET, scorecards `{GENERAL,INSURANCE,REIT}`) and `goodwill`, `intangibles` (BALANCE_SHEET) and `goodwill_impairment` (INCOME_STATEMENT), scorecards all four; include the new debt keys `short_term_borrowings` and `total_debt` (`total_debt` scorecards `{GENERAL,INSURANCE,REIT}`). No `DELETE` statements. Run T005 green · skill: backend-developer
- [X] T010 Add `ruleSetVersion` (nullable string) to `BE/model/JobRun.kt`, `BE/repository/JobRunRepository.kt` row mapping, `BE/dto/JobRunResponse.kt` and `BE/dto/JobMappings.kt`; extend `BE-T/controller/JobControllerIT.kt` (test first) to assert `/api/v1/jobs` returns three jobs and a run's `ruleSetVersion` (`null` for heartbeat, `universe-rules@1.0.0` when set) · skill: backend-developer
- [X] T011 Create `BE-T/support/FundamentalsFixtures.kt`: a test helper that inserts a small seeded dataset through JDBC (companies: an Apple-like GENERAL, a JPMorgan-like BANK, a Berkshire-like INSURANCE, an inactive company, a company whose single listing has a former ticker; filings; facts including a fallback value, a restated value with two filings on different dates, a TRANSITION period; a company with a missing middle fiscal year; gaps of each reason; coverage rows with one short-history, one stale, one size-unknown company). Used by every 002 backend IT · skill: backend-developer
- [X] T012 Add the 002 problem reasons to `BE/error/` (same generic URNs as 001, `details.reason`): `company-not-found` (404 via a `BusinessException` subclass `CompanyNotFoundException`), `as-of-in-future` (422 via `AsOfInFutureException`); unit tests in `BE-T/error/GlobalExceptionHandlerTest.kt` for both · skill: backend-developer

### Worker: schema, settings, rule files

- [X] T013 After T006–T009 are committed in the backend: `make sync-schema` in `hl-invest-worker` to copy V3–V5 and `R__fact_definitions.sql` into `hl-invest-worker/schema/migrations/`; confirm the integration test container applies them (repeatable migration included) · skill: python-backend-developer
- [X] T014 Test first in `hl-invest-worker/tests/unit/config/test_settings.py`, then add to `hl-invest-worker/src/config/settings.py`: `EDGAR_MODE` (`live`|`replay`, default `replay`), `EDGAR_FIXTURES_DIR` (default `tests/fixtures/edgar`), `SEC_USER_AGENT` (`SecretStr`, required when `live`, must contain `@`), `EDGAR_MAX_RPS` (default 8, must be ≤ 10), `EDGAR_MAX_IN_FLIGHT` (default 4), `RULES_DIR` (default `rules`). Invalid values raise the 001 configuration error → exit `2`, the message names the variable and never prints the user agent (worker-cli.md) · skill: python-backend-developer
- [X] T015 [P] Test first in `hl-invest-worker/tests/unit/model/rules/test_universe_rules.py`, then create `hl-invest-worker/src/model/rules/universe_rules.py`: pydantic model + `load_universe_rules(rules_dir)` for the shape in rule-files.md (`version` semver; `size_threshold_usd` and `retain_threshold_usd` as `Decimal` with `retain_threshold_usd ≤ size_threshold_usd`; `retain_consecutive_reports ≥ 1`; `exchanges` map to MIC in `{XNYS, XNAS}`; `annual_report_forms`; `excluded_sic_codes`; `exclude_missing_sic` (bool); `allowed_entity_types`; `excluded_ticker_patterns` compiled as regex; `primary_listing_rule` enum `{SEC_FIRST_LISTED}`; `classification` list (first match wins, scorecard in `GENERAL|BANK|INSURANCE|REIT`); `classification_exceptions` (each with `cik`, `scorecard`, `name`, `reason`; no duplicate CIKs); `cyclical_sic_ranges`; SIC ranges ordered pairs within 100–9999). Invalid file → configuration error naming the path · skill: python-backend-developer
- [X] T016 [P] Test first in `hl-invest-worker/tests/unit/model/rules/test_fact_rules.py`, then create `hl-invest-worker/src/model/rules/fact_rules.py`: pydantic model + `load_fact_rules(rules_dir)` for the shape in rule-files.md (`period` in `duration|instant|cover`; `unit` in `MONEY|SHARES|PER_SHARE` (must equal the key's `fact_definitions.unit_kind`); ordered `concepts` prefixed `us-gaap:` or `dei:`, no duplicates; optional `fallback_fact` that exists and has no fallback itself; `derive` (`minus: [a, b]` or `sum: {required, optional}` with optional `prefer`; inputs exist and are not derived themselves; derive-only facts allowed); `split_ratios` positive rationals (`n` or `n/m`) without duplicates and `split_ratio_tolerance` in (0, 0.05]; `checks` from the fixed set `UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, POSITIVE, NOT_ABOVE_TOTAL_ASSETS, MAGNITUDE`, and every `MONEY`/`PER_SHARE` fact lists `SINGLE_CURRENCY`; `core_facts`, `not_applicable` per scorecard and `optional_facts` reference defined keys; `annual_duration_days`, `instant_fye_tolerance_days`, `stale_after_months`, `fetch_failure_share` as `Decimal`); `applicable_facts(scorecard)` helper · skill: python-backend-developer
- [X] T017 Create `hl-invest-worker/rules/universe-rules.yaml` (v1.0.0) exactly as rule-files.md and research R-105/R-107, with the **provisional** BDC rule `exclude_missing_sic: true` (finalized in T026 from the exclusion report), and `hl-invest-worker/rules/fact-rules.yaml` (v1.0.0) with **every** key in `docs/metrics.md`: concepts from Phase 0's `../hl-investmetment-advice/phase0/src/phase0/edgar_check.py` (drop `ifrs-full`) extended to the full set, `operating_income.fallback_fact: pretax_income`, preferred dividends and preferred equity (optional), operating lease liabilities (optional, with the non-current + current derivation, not applicable to BANK, never added to `total_debt`), goodwill, intangibles (with the finite + indefinite derivation) and goodwill impairment as optional facts, the debt definitions of research R-109 (`long_term_debt` non-current only with the `LongTermDebt − LongTermDebtCurrent` derivation, `current_debt`, optional `short_term_borrowings`, derive-only `total_debt` not applicable to BANK), `core_facts`/`not_applicable` for GENERAL, BANK, INSURANCE and REIT per research R-114, checks per research R-111 table, `core_facts`/`not_applicable` per research R-114 and FR-021a, `optional_facts: [stock_based_compensation]`, `stale_after_months: 15`, `fetch_failure_share: "0.05"` · skill: python-backend-developer
- [X] T018 Create `hl-invest-worker/rules/VERSIONS.lock` (one line per file: `<file> <version> <sha256>`) and `hl-invest-worker/tests/unit/model/rules/test_versions_lock.py`, which fails when a rule file's content hash changes without a version bump and lock update (rule-files.md) · skill: python-backend-developer
- [X] T019 Integration test `hl-invest-worker/tests/integration/test_rules_match_definitions.py`: every key in `fact-rules.yaml` (facts, core, not_applicable, optional) exists in `fact_definitions` on the Flyway schema, and every `fact_definitions` key has a mapping entry (SC-010 guard, research R-113); and for every key `set(fact_definitions.scorecards) == {GENERAL, BANK, INSURANCE, REIT} − {scorecards whose not_applicable list contains it}` (optional facts count as applicable everywhere), failing with the key and both sides (research R-114) · skill: python-backend-developer
- [X] T020 Record the rule-set version on runs: add `rule_set_version` to `hl-invest-worker/src/model/domain/job_run.py`, `hl-invest-worker/src/repository/job_run/job_run_entity.py`, and let `hl-invest-worker/src/service/job_run/run_recorder.py` accept it; `job_run_finished` log line gains `ruleSetVersion`; tests in `hl-invest-worker/tests/unit/service/job_run/test_job_run_service.py` (heartbeat keeps `None`) · skill: python-backend-developer

### Worker: EDGAR client and fixtures

- [X] T021 [P] Test first in `hl-invest-worker/tests/unit/client/edgar/test_rate_limiter.py` (fake clock: no more than `max_rps` starts in any 1-second window over 100 calls; never more than `max_in_flight` concurrent — SC-007), then `hl-invest-worker/src/client/edgar/rate_limiter.py`: async token bucket shared by all tasks plus an in-flight semaphore · skill: python-backend-developer
- [X] T022 [P] Test first in `hl-invest-worker/tests/unit/client/edgar/test_retry.py`, then `hl-invest-worker/src/client/edgar/retry.py` (in-house, ≈ 40 lines): up to 4 retries, exponential backoff with jitter 1 s → 16 s on connection errors, `429`, `5xx`; `404` not retried; **any** `403` raises `SecRateLimited` (its body was not observed live, so never match on its text; research R-104); emits `edgar_request_retry` log events (worker-cli.md) without the user agent · skill: python-backend-developer
- [X] T023 [P] Test first in `hl-invest-worker/tests/unit/client/edgar/test_payloads.py`, then `hl-invest-worker/src/client/edgar/payloads.py`: pydantic models for the four responses (research R-102): tickers-exchange file (`fields` + `data` rows → `(cik, name, ticker, exchange)` in file order; `exchange` may be null), frames (`data[]` with `cik`, `end`, `val`, `accn`; `val == 0` treated as no float), submissions (`sic` as string, `""` → `None`; `sicDescription`, `entityType`, `fiscalYearEnd`, `formerNames`, `tickers`, `filings.recent` columns → list of `(accessionNumber, form, filingDate, reportDate)`), companyfacts (`facts.{taxonomy}.{concept}.units.{unit}[]`, unit keys kept as reported, e.g. `USD`, `EUR`, `shares`, `USD/shares` with `start`, `end`, `val`, `accn`, `fy`, `fp`, `form`, `filed`); values parsed as `Decimal`, never float · skill: python-backend-developer
- [X] T024 Test first in `hl-invest-worker/tests/unit/client/edgar/test_edgar_client.py`, then `hl-invest-worker/src/client/edgar/replay_transport.py` (an `httpx.AsyncBaseTransport` mapping request URLs to files under `EDGAR_FIXTURES_DIR`; an unknown URL returns `404`, never the network) and `hl-invest-worker/src/client/edgar/edgar_client.py` (`httpx.AsyncClient`, HTTP/1.1, 30 s timeout, `User-Agent` from `SEC_USER_AGENT`, `Accept-Encoding: gzip`; methods `tickers()`, `public_float_frame(year, quarter)`, `submissions(cik)`, `companyfacts(cik)` with 10-digit CIK padding; uses T021–T023). `EDGAR_MODE=replay` builds it with the replay transport; a test proves replay mode never opens a socket · skill: python-backend-developer
- [X] T025 Create `hl-invest-worker/scripts/record_edgar.py` (operator-run, never in CI; needs `SEC_USER_AGENT`; uses the same client and 8 req/s limit): fetches the tickers file and the last 8 `EntityPublicFloat` frames trimmed to fixture CIKs, and `submissions` + `companyfacts` (trimmed to concepts in `fact-rules.yaml`) for the fixture set in research R-108 (AAPL, KO, JNJ, V, JPM, O, BRK, GOOGL, a SPAC, ARCC, FSK, OBDC (BDCs), TSM (20-F filer), a below-threshold company, a company with a known restatement), writing to `hl-invest-worker/tests/fixtures/edgar/{tickers,frames,submissions,companyfacts}/`. It also prints per-quarter frame row counts and the number of listed CIKs with float ≥ US$2B, so a change from the 2026-12-11 live check (1,371) is noticed (R-102). Option `--report-exclusions` (stdout only, never written to a file or committed) fetches `submissions` for every size candidate (≈ 1,371 requests, ≈ 3 minutes at 8 req/s) and prints: the number of candidates with an empty SIC, with ticker and name for each; and for ARCC, FSK and OBDC their `entityType`, SIC, and whether `companyfacts` contains investment-company lines (`us-gaap:InvestmentOwnedAtFairValue`, `dei:EntityInvestmentCompanyType` or similar) (research R-105) · skill: python-backend-developer
- [X] T026 Operator step (ask the user, wait): the user provides a `SEC_USER_AGENT` contact string in their shell (never written to a file); run `uv run python scripts/record_edgar.py` (quickstart §4); compare the printed frame counts with research R-102 (stop and report if the ≥ US$2B count falls outside 800–2,000). Then run `uv run python scripts/record_edgar.py --report-exclusions` and finalize the BDC rule: if every empty-SIC candidate is a fund, BDC or trust, keep `exclude_missing_sic: true`; otherwise replace it with an investment-company-line marker (the universe job then fetches `companyfacts` only for empty-SIC candidates, a few dozen requests) and ask the user before changing the rule contract. Update `universe-rules.yaml` and `rules/VERSIONS.lock`, and record the counts and the decision in research R-105 (closing the open item). Also confirm from the recorded `submissions` that the `classification_exceptions` CIKs (Goldman Sachs 886982, Morgan Stanley 895421, Charles Schwab 316709) are correct and still carry a broker SIC, and that AXP, BRK and CME land in BANK, INSURANCE and GENERAL. Review `git diff --stat tests/fixtures/edgar` and confirm no file contains the user agent · skill: python-backend-developer
- [X] T027 [P] Write synthetic fixtures (hand-written JSON) in `hl-invest-worker/tests/fixtures/edgar/synthetic/`: a fiscal-year-end change (10-KT with a 6-month transition period), a value failing `NON_NEGATIVE` (negative revenue), a unit mismatch (`revenue` in `shares`), a company reporting money facts in `EUR`, a fact reported in both `USD` and `EUR` for the same period, 52/53-week years (one ending 2 Jan), a restatement (same period, two 10-K filings with different values and filed dates), a 1-for-10 reverse split (diluted shares of earlier years ÷ 10 in a later 10-K), a company reporting only `LongTermDebt` and `LongTermDebtCurrent`, a company with a ticker change between two tickers files, a company missing public float, and a `submissions` file whose latest annual form is `20-F`; each with a short `README.md` line explaining what it exercises · skill: python-backend-developer

**Checkpoint**: Schema migrated, worker synced, rule files validated, EDGAR client replays
fixtures. User stories can start.

---

## Phase 3: User Story 1 — Browse the US company universe (Priority: P1) 🎯 MVP

**Goal**: The universe job builds the company list from EDGAR, and a signed-in user can browse,
search, filter and sort it.

**Independent Test**: After `make run JOB=universe-refresh` on fixtures, open Companies: AAPL,
KO and JPM appear once each, JPM with only `JPM` and Alphabet with only `GOOGL`; the SPAC, BDC,
20-F filer and below-threshold company are absent; the notice is visible.

### Tests for User Story 1 ⚠️ (write first, see them fail)

- [X] T028 [P] [US1] Golden test `hl-invest-worker/tests/unit/service/universe/test_membership.py`: rules evaluated in R-105 order with the first failing rule as the reason (`NOT_LISTED`, `BELOW_SIZE_THRESHOLD`, `NOT_A_10K_FILER` for 20-F/40-F, `NO_RECENT_ANNUAL_REPORT` for a 10-K older than 18 months, `EXCLUDED_TYPE` for SIC 6770/6722/6726/6221, for the BDC marker finalized in T026 (one golden row each for ARCC, FSK and OBDC) (ARCC: `entityType: operating`, empty SIC), or entity type not `operating`; empty `sic` parsed as missing); latest public float across 8 frames wins with its quarter-end as `as_of`; retain buffer (R-103): admitted at 2.5B; next float 1.4B → stays `ACTIVE` with `sizeBuffer`; 0.8B → stays `ACTIVE`, `below_retain_count = 1`; the same float seen again in a later run → count unchanged; a second consecutive 0.8B float → `INACTIVE(BELOW_SIZE_THRESHOLD)`; later 2.1B → `ACTIVE`, same id, count 0; a new company at 1.5B is not admitted; no float → not admitted, but an already-active company stays active with `size_unknown = true`; excluded ticker patterns (`-WT`, `-U`, `-P…`) are dropped · skill: python-backend-developer
- [X] T029 [P] [US1] Golden test `hl-invest-worker/tests/unit/service/universe/test_classification.py`: SIC 6798 → REIT; 6021 (JPM) and 6199 (AXP) → BANK; 6311 and 6331 (BRK) → INSURANCE; 6200 (CME) and 6211 (BlackRock-like) → GENERAL; Goldman Sachs (SIC 6211) → BANK through `classification_exceptions`; 3571 → GENERAL; cyclical true for 1311, 2911, 3312, 3711, 4512, 1531, false for 3571 and 6798; result carries the rules version (R-107) · skill: python-backend-developer
- [X] T030 [P] [US1] Unit test `hl-invest-worker/tests/unit/service/universe/test_listings_reconciler.py` (research R-106): first sight creates exactly **one** primary listing from the first NYSE/Nasdaq ticker in SEC order that matches no excluded pattern (JPMorgan rows `JPM, JPM-PC, AMJB, …, VYLD` → only `JPM`; Alphabet `GOOGL, GOOG, GOOGM, GOOGN` → only `GOOGL`; an OTC row before a NYSE row is skipped) (`SEC_FIRST_LISTED`, clarified 2026-12-11); when that first ticker changes, the same listing id gets the new ticker and the old one goes to history with `valid_to`; no NYSE/Nasdaq ticker left → `delisted_on` set; a ticker reused by another CIK never touches this company · skill: python-backend-developer
- [X] T031 [US1] Integration test `hl-invest-worker/tests/integration/test_universe_run.py` on fixtures: run `universe-refresh` → `SUCCEEDED`, `rule_set_version = universe-rules@1.0.0`; every fixture CIK lands in its expected status and reason (SC-001 sample); Alphabet has exactly one listing, `GOOGL`, and JPMorgan exactly one, `JPM`; ARCC, FSK, OBDC (BDCs) and TSM (20-F) are not admitted, and every fixture operating company (AAPL, KO, JNJ, V, JPM, O, BRK, GOOGL) is admitted, so the BDC rule drops no real company; a second run with a fixture where a company's float fell below US$1B keeps it `ACTIVE` with `below_retain_count = 1`; a further run with a second consecutive float below US$1B makes it `INACTIVE(BELOW_SIZE_THRESHOLD, since=today)` and keeps its row; a third run with it back above makes it `ACTIVE` with the same id; `latest_annual_accession` set from `submissions`; counts per worker-cli.md; `universe_summary` log fields · skill: python-backend-developer
- [X] T032 [P] [US1] Integration test `hl-invest-worker/tests/integration/test_universe_partial_failure.py`: replay transport returning `500` for one CIK's `submissions` → that company is skipped, existing rows untouched, `records_rejected = 1`, run `SUCCEEDED`; failures above 5% of candidates → `FAILED` with "N of M companies could not be fetched"; a rate-limit `403` twice → `FAILED` "SEC rate limit reached" (R-104, R-120, FR-019) · skill: python-backend-developer
- [X] T033 [P] [US1] Backend IT `BE-T/controller/CompanyControllerIT.kt` on `FundamentalsFixtures`: `GET /api/v1/companies` defaults to `ACTIVE`, `name,asc`, size 50; `q` matches part of the name, a current ticker and a **former** ticker case-insensitively; filters `exchange`, `scorecardModel`, `cyclical`, `status=INACTIVE` (shows reason and since); sorts `publicFloat,desc`; each company appears once with its single primary ticker; `sizeBuffer` true only for an active company whose float is below US$2B; `yearsAvailable` null for a company without facts, and equal to the number of distinct fiscal years for the seeded companies, including one with a missing middle year (count, not span); `size=101`, `q` longer than 64 chars, unknown `sort` → 400 problem with field violations; unauthenticated → 401; response matches contracts/openapi.yaml `CompanySummaryPage` (Money as decimal string) · skill: backend-developer
- [X] T034 [P] [US1] Frontend unit tests: `hl-invest-frontend/app/ui/not-advice-notice.test.tsx` (text from web-routes.md, not dismissable), `hl-invest-frontend/app/ui/companies/companies-table.test.tsx` (primary ticker with exchange, scorecard and cyclical badges with text, compact float with "as of", "Size unknown" badge, "Below size threshold (kept)" note when `sizeBuffer`, inactive reason + since, row links to `/companies/<id>`), `hl-invest-frontend/app/ui/companies/company-filters.test.tsx` (each control writes its URL search param and resets `page`) · skill: frontend-developer
- [X] T035 [P] [US1] Playwright `hl-invest-frontend/e2e/companies.spec.ts` against the local stack, rows written with SQL (001 e2e pattern in `e2e/support.ts`): list renders with the notice; search "googl" shows Alphabet once as GOOGL (search matches a whole ticker or part of a name, FR-007); filter by scorecard updates the URL and survives reload; "No companies loaded yet — see Data status" when the universe job never succeeded; "No companies match" for an empty filtered result (US1-AS1…AS6) · skill: frontend-developer

### Worker implementation for User Story 1

- [X] T036 [P] [US1] Create `hl-invest-worker/src/model/domain/company.py` and `hl-invest-worker/src/model/domain/listing.py`: frozen dataclasses/pydantic models for Company (fields of `companies`, `Decimal` float), status and inactive-reason enums matching the DB `CHECK` values, Listing and TickerHistory entry · skill: python-backend-developer
- [X] T037 [US1] Create `hl-invest-worker/src/service/universe/membership.py` (pure: rules + tickers rows + float + submissions → `Admit`/`Reject(reason)`), `hl-invest-worker/src/service/universe/classification.py` (pure: SIC → scorecard, cyclical) and `hl-invest-worker/src/service/universe/listings_reconciler.py` (pure: current listing + the company's SEC ticker rows → create, ticker change or delisting of its single primary listing); make T028–T030 pass · skill: python-backend-developer
- [X] T038 [P] [US1] Create `hl-invest-worker/src/repository/company/company_repository.py` (load by CIK, load active, upsert company with status transition fields and public float with `public_float_source = 'EDGAR'`, set `latest_annual_accession`) and `hl-invest-worker/src/repository/listing/listing_repository.py` (load a company's listing, insert the primary listing, update ticker + history row, set `delisted_on`) using SQLAlchemy Core on the synced schema · skill: python-backend-developer
- [X] T039 [US1] Create `hl-invest-worker/src/service/universe/universe_job.py` per worker-cli.md steps 1–6: load rules, fetch tickers and 8 frames, compute candidates (float ≥ threshold plus every `ACTIVE` company), fetch `submissions` concurrently through the rate-limited client, evaluate + classify + reconcile, one transaction per company (unit of work from 001), skip-and-count failed fetches, fail on share > `fetch_failure_share` or a second rate limit; return counts and the `universe_summary` detail · skill: python-backend-developer
- [X] T040 [US1] Register `universe-refresh` in `hl-invest-worker/src/runner/registry.py` and wire the EDGAR client and rules in `hl-invest-worker/src/runner/dependencies.py` (replay vs live from `EDGAR_MODE`); extend `hl-invest-worker/tests/integration/test_table_access.py` with the universe job's write list (`companies`, `listings`, `listing_ticker_history`, `job_runs`); make T031–T032 pass; `make check` green · skill: python-backend-developer

### Backend implementation for User Story 1

- [X] T041 [P] [US1] Create `BE/model/Company.kt`, `BE/model/Listing.kt` and enums `BE/model/ScorecardModel.kt`, `BE/model/CompanyStatus.kt`, `BE/model/InactiveReason.kt`, `BE/model/ExchangeMic.kt` (values exactly as the DB `CHECK`s and openapi.yaml) · skill: backend-developer
- [X] T042 [US1] Create `BE/repository/CompanyRepository.kt` (paged list query with `q` over `lower(name)`, current `lower(ticker)` and `listing_ticker_history.lower(ticker)`, filters, the two sorts, `yearsAvailable` = `count(DISTINCT fiscal_year)` over `ANNUAL` rows of `financial_facts`, computed in one grouped query for the companies on the current page only (data-model.md "Derived by the backend")) and `BE/repository/ListingRepository.kt` (listings for a set of companies, primary first, then `sec_order`) · skill: backend-developer
- [X] T043 [US1] Create `BE/service/CompanyService.kt` (`list(filter, pageable)`, page size default 50 max 100) and `BE/dto/CompanySummaryResponse.kt` + `BE/dto/CompanyMappings.kt` (Money `{amount, currency}` as decimal string; `Security` `{exchange, ticker}`), then `BE/controller/CompanyController.kt` `GET /api/v1/companies` with springdoc annotations and the example from openapi.yaml; make T033 pass · skill: backend-developer
- [X] T044 [US1] Update `BE-T/config/OpenApiExportIT.kt` expectations and regenerate `hl-invest-backend/contracts/api.yaml`; diff it against `specs/002-us-universe-fundamentals/contracts/openapi.yaml` for `listCompanies` and fix any mismatch in code, not in the design contract; `./gradlew check` green · skill: backend-developer

### Frontend implementation for User Story 1

- [X] T045 [US1] Copy `hl-invest-backend/contracts/api.yaml` to `hl-invest-frontend/contracts/api.yaml`, run `pnpm generate:api` (regenerates `hl-invest-frontend/app/lib/api-schema.d.ts`); add `fetchCompanies(params)` to `hl-invest-frontend/app/lib/data.ts` (with test in `data.test.ts`), the `CompanySummary` aliases to `hl-invest-frontend/app/lib/definitions.ts`, and a compact-number formatter (`391.0 B`) to `hl-invest-frontend/app/lib/format.ts` (with tests) · skill: frontend-developer
- [X] T046 [P] [US1] Create `hl-invest-frontend/app/ui/not-advice-notice.tsx` ("Decision support, not financial advice. Figures are as reported to the SEC and may contain errors; check the linked filing.") · skill: frontend-developer
- [X] T047 [P] [US1] Create `hl-invest-frontend/app/ui/companies/company-filters.tsx` (search `q`, exchange, scorecard type, cyclical, status, sort; all in URL search params) and `hl-invest-frontend/app/ui/companies/companies-table.tsx` (columns per web-routes.md; badges carry text, not colour only) · skill: frontend-developer
- [X] T048 [US1] Create `hl-invest-frontend/app/(protected)/companies/page.tsx` (server component; reads search params; notice; filters; table; pagination; the two empty states, using `/api/v1/jobs` only to pick the text), `loading.tsx`, `error.tsx`; metadata title `Companies · HL Invest`, `robots: noindex`; make T034–T035 pass · skill: frontend-developer
- [X] T049 [US1] Add **Companies** to `hl-invest-frontend/app/ui/nav-links.tsx` (order: Home, Companies, Data status, Sign out; Metrics guide comes in US4) with `hl-invest-frontend/app/ui/nav.test.tsx` updated; disallow `/companies` in `hl-invest-frontend/app/robots.ts` with `seo.test.ts` updated; `pnpm typecheck && pnpm lint && pnpm test` green · skill: frontend-developer

**Checkpoint**: US1 works end to end on fixtures: the universe job runs and the Companies page
lists, searches and filters companies.

---

## Phase 4: User Story 2 — Read a company's financial history with its sources (Priority: P1)

**Goal**: The fundamentals job loads annual facts with provenance, restatements and gaps, and
the company page shows them, including an "as known on" view.

**Independent Test**: After both jobs run on fixtures, Apple's page shows years newest first
with provenance; J&J operating income carries the fallback marker naming pre-tax income;
JPMorgan's missing applicable facts are labelled gaps, never `0`; the restatement fixture shows
the original value with "As known on" before the restating filing and the restated value after.

### Tests for User Story 2 ⚠️ (write first, see them fail)

- [X] T050 [P] [US2] Golden test `hl-invest-worker/tests/unit/service/fundamentals/test_periods.py` (research R-110): `fiscal_year = year(period_end)` for June–December ends, else `year(period_end) − 1` (Apple 2024-09-28 → 2024; KO 2024-12-31 → 2024; a 52/53-week year ending 2025-01-02 → 2024; Walmart-style 2025-01-31 → 2024; a 2025-05-31 end → 2024; a 2025-06-30 end → 2025), ignoring EDGAR `fy` on comparatives; durations of 350–380 days are `ANNUAL`, a 10-KT or a 30–349-day duration marking a year-end change is `TRANSITION`; instants kept only within ±3 days of a fiscal-year end; `cover` facts attach to the fiscal year of their own 10-K (same `accn`) with their own date as `period_end`; quarterly and 10-Q facts are dropped · skill: python-backend-developer
- [X] T051 [P] [US2] Golden test `hl-invest-worker/tests/unit/service/fundamentals/test_fact_mapper.py` (research R-109): one line per series: the primary concept is the highest-priority concept covering at least half of the company's annual periods (else the most periods), used wherever it has a value, with other periods filled from the remaining concepts in priority order (Apple's D&A stays on its primary concept and fills only missing years; equity never switches to the including-NCI line where `StockholdersEquity` exists; revenue across the 2018 ASC 606 relabel is one continuous series); all filings of that concept for that period form its history; `operating_income` with no `OperatingIncomeLoss` takes `pretax_income`'s value with `is_fallback = true` and the real concept; capex, dividends and buybacks stay positive outflows; preferreds: JPM's `preferred_dividends` and `preferred_equity` hand-checked for two years, Apple with neither and no gaps; leases: a hand-checked `operating_lease_liabilities` value for KO from fiscal 2019 on, no gap for fiscal 2018 and earlier, and `total_debt` unchanged by it; goodwill: one hand-checked `goodwill` and `intangibles` value each for KO and JPM, Apple's small or absent goodwill as no gap (optional), a `goodwill_impairment` only in a year it is reported; debt: KO's `total_debt` = non-current + current portion + commercial paper with `derived_from` listing the inputs, Apple's `CommercialPaper` lands in `short_term_borrowings`, the synthetic `LongTermDebt`-only company gets `long_term_debt = LongTermDebt − LongTermDebtCurrent` (concept `derived:long_term_debt`), `DebtCurrent` is preferred when reported, a missing `long_term_debt` makes `total_debt` a gap, inputs are taken only from the same filing and period, and the current portion is never counted twice; change classification: the first row of a period is `ORIGINAL`, Apple's diluted shares restated in the FY2014 and FY2020 10-Ks (ratios 7 and 4) are `SPLIT`, the synthetic 1-for-10 reverse split is `SPLIT`, an ordinary 1.3% revision is `RESTATEMENT`, and a money fact that changes by exactly ×2 is `RESTATEMENT` (money facts are never split-classified) · skill: python-backend-developer
- [X] T052 [P] [US2] Golden test `hl-invest-worker/tests/unit/service/fundamentals/test_checks.py` (research R-111): each of `UNIT_MATCHES` (`USD` and `EUR` pass for MONEY, `shares` fails; `EUR/shares` passes for PER_SHARE), `SINGLE_CURRENCY` (USD + EUR in one period → every value of that period fails), `NON_NEGATIVE`, `POSITIVE`, `NOT_ABOVE_TOTAL_ASSETS` (same period; including goodwill greater than total assets failing), `MAGNITUDE` (10¹⁴ USD, 10¹³ shares) passes and fails on hand-picked values, using the synthetic fixtures for negative revenue, unit mismatch, EUR reporting and two currencies; a EUR-reported revenue is mapped with `unit = EUR`, `currency = EUR`, never converted · skill: python-backend-developer
- [X] T053 [P] [US2] Golden test `hl-invest-worker/tests/unit/service/fundamentals/test_gaps.py`: for applicable facts only (by scorecard, R-114), between the company's first and latest annual period: `NOT_REPORTED` when the fact has no value in any year, `NO_MAPPED_LINE` when it has values in other years but not this one, `FAILED_CHECK` with check name, raw value, unit and accession; optional facts (`stock_based_compensation`) produce no `NOT_REPORTED`/`NO_MAPPED_LINE` gaps; a bank's `cost_of_revenue` produces no gap (not applicable) · skill: python-backend-developer
- [X] T054 [P] [US2] Golden test `hl-invest-worker/tests/unit/service/fundamentals/test_phase0_golden.py` (SC-002, SC-003): for the AAPL, KO, JNJ, V, JPM fixtures (all September or December year-ends, so the fiscal-year rule matches the Phase 0 report's end-year counting), years per core fact ≥ the numbers in `docs/reports/edgar-coverage-2026-12-04.md`, and a hand-checked table of ≥ 10 values per company (fiscal year, fact, value, concept, fallback flag, accession) matches exactly. Write the expected table by reading the filings, not by copying the code's output · skill: python-backend-developer
- [X] T055 [US2] Integration test `hl-invest-worker/tests/integration/test_fundamentals_run.py`: after `universe-refresh`, `fundamentals-refresh` → `SUCCEEDED`, `rule_set_version = fact-rules@1.0.1`; `filings`, `financial_facts` (each row has concept, accession, `filed_on`, `retrieved_at`, `rules_version`), `fact_gaps` written; `companies.facts_loaded_accession/_rules_version/_at` set; comparatives repeated unchanged in a later 10-K are stored once; counts and `fundamentals_summary` per worker-cli.md · skill: python-backend-developer
- [X] T056 [P] [US2] Integration test `hl-invest-worker/tests/integration/test_restatement_as_of.py` (SC-005): the restatement fixture yields two rows for the same period with different `filed_on`; the earlier row is never updated or deleted, the new row has `change_kind = RESTATEMENT`; the split fixture's adjusted rows have `change_kind = SPLIT` · skill: python-backend-developer
- [X] T057 [P] [US2] Integration test `hl-invest-worker/tests/integration/test_idempotency.py` (SC-006, FR-018): run `universe-refresh` then `fundamentals-refresh` twice on the same fixtures: second fundamentals run has `companiesLoaded = 0`, `factsInserted = 0`; row counts and a checksum over `companies`, `listings`, `listing_ticker_history`, `filings`, `financial_facts`, `fact_gaps` are unchanged; bumping the `fact-rules` version in a temp copy reloads every company and still inserts 0 rows when mappings are unchanged · skill: python-backend-developer
- [X] T058 [P] [US2] Integration test `hl-invest-worker/tests/integration/test_fundamentals_partial_failure.py`: a `companyfacts` `500` for one company → skipped, its previous facts untouched, `records_rejected = 1`; an interrupted run (cancel after the first company commits) keeps that company and the next run completes the rest without duplicates (R-120) · skill: python-backend-developer
- [X] T059 [P] [US2] Backend unit test `BE-T/model/FactTableAssemblerTest.kt`: rows grouped by fact key, each with `primaryConcept` = the most common concept among its current values; periods newest first, transition periods labelled; the latest filed row is the cell, earlier rows are `history` oldest first; `restated = true` only when a row in the set has `change_kind = RESTATEMENT`, `splitAdjusted = true` only when one has `SPLIT`; gaps only when `asOf` is null or today; a period with no row filed by `asOf` is omitted, and a fact missing in a shown period is `UNKNOWN_AS_OF` in an as-of view · skill: backend-developer
- [X] T060 [P] [US2] Backend IT `BE-T/controller/FactControllerIT.kt` on `FundamentalsFixtures` (SC-004, SC-005): every `VALUE` cell (and each `history` entry) has `source = EDGAR`; a derived cell has `derivedFrom`; concept, accession, form, filed date and period; fallback cell marked; gaps carry reasons, never a `0` value; `asOf` before the restating filing returns the original value and no gaps, after it the restated value with `history`; a split-adjusted share count has `splitAdjusted = true`, `restated = false` and `changeKind = SPLIT`; `asOf` in the future → 422 `as-of-in-future`; unknown id → 404 `company-not-found`; malformed id → 400; 401 unauthenticated · skill: backend-developer
- [X] T061 [P] [US2] Backend IT `BE-T/controller/CompanyDetailIT.kt` (`GET /api/v1/companies/{id}`: header fields, listings with ticker history, SIC code and description, classification, inactive reason/since, public float Money, `universeRulesVersion`) and `BE-T/controller/MetricControllerIT.kt` (`GET /api/v1/metrics`: paged, default and max size 100, every `R__fact_definitions` row in group + `sort_order` order; `size=101` → 400) · skill: backend-developer
- [X] T062 [P] [US2] Frontend unit tests: `hl-invest-frontend/app/ui/companies/fact-cell.test.tsx` (VALUE compact with unit, **F**, **R** and **S** markers with `aria-label` (S: "Adjusted for a stock split (×<ratio>) in a later filing"); the disclosure shows "derived from <concepts>" for derived values and "filled from a secondary line" when a cell's concept differs from its row's `primaryConcept` and lists each earlier value with its change kind and, for splits, the ratio; disclosure shows exact value, "Source: SEC EDGAR", concept, form, accession, filed date, period, SEC link `https://www.sec.gov/Archives/edgar/data/{cik}/{accession without dashes}/`, and history; GAP never renders `0` and shows `Not reported` / `No mapped line` / `Failed check: <check>`; `UNKNOWN_AS_OF` shows "Not known on <date>"), `hl-invest-frontend/app/ui/companies/facts-table.test.tsx` (groups in guide order; newest year first; a January year-end company's headers read "FY2024 (Feb 2024 – Jan 2025)", a December one just "FY2024"; not-applicable facts without values hidden behind "Show all facts"), `hl-invest-frontend/app/ui/companies/as-of-picker.test.tsx` (writes `?asOf=`, "Today" resets, note when not today) · skill: frontend-developer
- [X] T063 [P] [US2] Playwright `hl-invest-frontend/e2e/company-facts.spec.ts` with mocked backend: Apple page header + notice; open a cell's provenance; J&J fallback marker; JPMorgan gap label; restatement **R** + earlier value; split-adjusted share count shows **S**, not **R**; as-of before/after; inactive banner; unknown id → not-found page (US2-AS1…AS8) · skill: frontend-developer

### Worker implementation for User Story 2

- [X] T064 [P] [US2] Create `hl-invest-worker/src/model/domain/period.py`, `hl-invest-worker/src/model/domain/fact.py`, `hl-invest-worker/src/model/domain/gap.py` (Period with kind/start/end/fiscal year; MappedFact with `Decimal` value, unit, currency, concept, is_fallback, accession, filed_on; Gap with reason enum matching the DB `CHECK`) · skill: python-backend-developer
- [X] T065 [US2] Create pure `hl-invest-worker/src/service/fundamentals/periods.py`, `hl-invest-worker/src/service/fundamentals/fact_mapper.py` (concept priority, fallbacks, derivations from the same filing and period, change classification), `hl-invest-worker/src/service/fundamentals/checks.py`, `hl-invest-worker/src/service/fundamentals/gaps.py`; make T050–T054 pass · skill: python-backend-developer
- [X] T066 [US2] Create `hl-invest-worker/src/repository/fact/fact_repository.py`: insert filings with `source = 'EDGAR'` `ON CONFLICT DO NOTHING`; load the latest stored value per (fact, period) for a company; insert only new periods or changed values into `financial_facts` (`source = 'EDGAR'`, `change_kind` from the classification in `fact_mapper.py`) with `ON CONFLICT DO NOTHING`; replace `fact_gaps` for a company (delete + insert); set `companies.facts_loaded_*`. No `UPDATE`/`DELETE` on `filings` or `financial_facts` · skill: python-backend-developer
- [X] T067 [US2] Create `hl-invest-worker/src/service/fundamentals/fundamentals_job.py` per worker-cli.md steps 1–5 (select companies needing a load; fetch `companyfacts` one company at a time per task under the in-flight cap; map, check, derive gaps in memory; one transaction per company; skip-and-count failures; fail over `fetch_failure_share` or second rate limit; `fundamentals_summary` with restatements and gaps by reason) · skill: python-backend-developer
- [X] T068 [US2] Register `fundamentals-refresh` in `hl-invest-worker/src/runner/registry.py`; extend `hl-invest-worker/tests/integration/test_table_access.py` with its write list and an assertion that no `UPDATE` or `DELETE` statement targets `filings` or `financial_facts` (worker-cli.md); make T055–T058 pass; `make check` green (≥ 90% overall, 80% per package) · skill: python-backend-developer

### Backend implementation for User Story 2

- [X] T069 [P] [US2] Create `BE/model/FactValue.kt`, `BE/model/FactGap.kt`, `BE/model/FactTable.kt` and pure `BE/model/FactTableAssembler.kt`; make T059 pass · skill: backend-developer
- [X] T070 [US2] Create `BE/repository/FactRepository.kt` with the native as-of query (research R-116: `DISTINCT ON (fact_key, period_start, period_end) … WHERE company_id = ? AND filed_on <= ? ORDER BY fact_key, period_start, period_end, filed_on DESC, accession_number DESC`, plus the history rows and the company's gaps) and `BE/repository/FactDefinitionRepository.kt` (paged, ordered by group then `sort_order`) · skill: backend-developer
- [X] T071 [US2] Create `BE/service/FactService.kt` (`asOf` default today via the 001 `Clock`; future → `AsOfInFutureException`; unknown company → `CompanyNotFoundException`), extend `BE/service/CompanyService.kt` with `detail(id)`, and create `BE/service/MetricService.kt` · skill: backend-developer
- [X] T072 [US2] Create `BE/dto/CompanyDetailResponse.kt`, `BE/dto/FactTableResponse.kt`, `BE/dto/MetricResponse.kt` with mappings (`source` on each `FactValue`, `publicFloatSource` on company responses; fact `value` as a decimal string with `unit` as reported (`USD`, `EUR`, `shares`, `<code>/shares`) and `currency` (null for shares), never converted; public float as Money); add `GET /api/v1/companies/{companyId}` and `GET /api/v1/companies/{companyId}/facts` to `BE/controller/CompanyController.kt` and create `BE/controller/MetricController.kt` (`GET /api/v1/metrics`), with examples from openapi.yaml; make T060–T061 pass · skill: backend-developer
- [X] T073 [US2] Regenerate `hl-invest-backend/contracts/api.yaml` via `OpenApiExportIT`; diff `getCompany`, `getCompanyFacts`, `listMetrics` against the design contract and fix code mismatches; `./gradlew check` green (Kover ≥ 80/75, 75 per package) · skill: backend-developer

### Frontend implementation for User Story 2

- [X] T074 [US2] Copy the regenerated `api.yaml` into `hl-invest-frontend/contracts/api.yaml` and run `pnpm generate:api`; add `fetchCompany(id)`, `fetchCompanyFacts(id, asOf?)`, `fetchMetrics()` to `hl-invest-frontend/app/lib/data.ts` (404/400 → `notFound()`), with tests in `data.test.ts` · skill: frontend-developer
- [X] T075 [P] [US2] Create `hl-invest-frontend/app/ui/companies/format-amount.ts` (+ test: `391.0 B`, `15.41 B sh`, `6.08 USD/sh`, minus sign for negatives, non-USD currency shown with its code) and `hl-invest-frontend/app/ui/companies/company-header.tsx` (name, tickers with exchange and primary marker, former tickers, sector + SIC, scorecard, cyclical, inactive banner "since <date>: <reason>; no longer refreshed", fiscal year end, public float with its as-of date and source, link to the SEC filing list) · skill: frontend-developer
- [X] T076 [P] [US2] Create `hl-invest-frontend/app/ui/companies/fact-cell.tsx` (`<details>`-based disclosure, keyboard accessible; F, R and S markers per web-routes.md) and `hl-invest-frontend/app/ui/companies/as-of-picker.tsx` · skill: frontend-developer
- [X] T077 [US2] Create `hl-invest-frontend/app/ui/companies/facts-table.tsx` (sticky first column and header, horizontal scroll, `FY<year>` headers with the period range for non-December year-ends per web-routes.md, groups from `/metrics`, fact names as plain labels for now; links and tooltips come in US4) · skill: frontend-developer
- [X] T078 [US2] Create `hl-invest-frontend/app/(protected)/companies/[companyId]/page.tsx` (notice, header, as-of picker, facts table; `generateMetadata` title `<Company name> · HL Invest`, `robots: noindex`), `loading.tsx`, `error.tsx`, `not-found.tsx`; make T062–T063 pass; `pnpm typecheck && pnpm lint && pnpm test` green · skill: frontend-developer

**Checkpoint**: US1 and US2 work: browse the universe, open a company and trace every number to
its filing, including point-in-time.

---

## Phase 5: User Story 3 — See data coverage, gaps and staleness (Priority: P2)

**Goal**: The fundamentals job writes per-company coverage; Data status shows the two new jobs
and a Coverage section with drill-down lists.

**Independent Test**: After both jobs run on fixtures, Data status shows three jobs with
`ruleSetVersion`; Coverage lists the short-history, gaps and stale fixture companies under the
right headings, each linking to its company page.

### Tests for User Story 3 ⚠️

- [X] T079 [P] [US3] Golden test `hl-invest-worker/tests/unit/service/fundamentals/test_coverage.py` (R-114, R-115, FR-021a): `core_years` per scorecard's core facts (fallback values count), `min_core_years`, gap counts by reason, first/last fiscal year, last fiscal year end, last annual filing date, `fundamentals_stale_after = last_fiscal_year_end + 15 months`; a BANK company is measured on the BANK core set, an INSURANCE company on the INSURANCE set (never flagged for missing net interest income or provisions), a REIT on the REIT set · skill: python-backend-developer
- [X] T080 [P] [US3] Extend `hl-invest-worker/tests/integration/test_fundamentals_run.py`: one `company_coverage` row per loaded company with the expected values for the fixtures; a company not reloaded keeps its row · skill: python-backend-developer
- [X] T081 [P] [US3] Backend IT `BE-T/controller/CoverageControllerIT.kt` on `FundamentalsFixtures` with the test clock: `GET /api/v1/coverage` counts (active, with 10+ years, stale, size unknown, `gapsByFact` excluding non-applicable facts, `loaded`); `loaded = false` and no zeros-as-data on an empty database; `GET /api/v1/coverage/companies?issue=SHORT_HISTORY|GAPS|STALE|SIZE_UNKNOWN` returns the right companies ordered by name, paged (max 100); missing or unknown `issue` → 400; staleness flips when the test clock passes `fundamentals_stale_after` · skill: backend-developer
- [X] T082 [P] [US3] Frontend unit tests `hl-invest-frontend/app/ui/data-status/coverage-summary.test.tsx` (counts; "No data loaded yet" when `loaded == false`; top-10 most-missing facts) and `hl-invest-frontend/app/ui/data-status/coverage-list.test.tsx` (tabs via `?issue=`; rows link to company pages; min core years, gaps, last fiscal year end, last annual filing); extend the job panel test for `ruleSetVersion` · skill: frontend-developer
- [X] T083 [P] [US3] Playwright `hl-invest-frontend/e2e/data-coverage.spec.ts` with mocked backend: three job panels; coverage counts; each issue tab lists the expected company and its link opens the company page; empty state (US3-AS1…AS5) · skill: frontend-developer

### Implementation for User Story 3

- [X] T084 [P] [US3] Create `hl-invest-worker/src/model/domain/coverage.py` and pure `hl-invest-worker/src/service/fundamentals/coverage.py`; make T079 pass · skill: python-backend-developer
- [X] T085 [US3] Create `hl-invest-worker/src/repository/coverage/coverage_repository.py` (upsert `company_coverage` per company) and call it from `fundamentals_job.py` inside the same per-company transaction; add `company_coverage` to the write list in `test_table_access.py`; make T080 pass; `make check` green · skill: python-backend-developer
- [X] T086 [P] [US3] Create `BE/model/CoverageIssue.kt`, `BE/repository/CoverageRepository.kt` (summary aggregates and the issue lists; derived values per data-model.md "Derived by the backend"), `BE/service/CoverageService.kt` (staleness from the 001 `Clock`) · skill: backend-developer
- [X] T087 [US3] Create `BE/dto/CoverageSummaryResponse.kt`, `BE/dto/CoverageCompanyResponse.kt` and `BE/controller/CoverageController.kt` (`GET /api/v1/coverage`, `GET /api/v1/coverage/companies`) with examples; make T081 pass; regenerate `contracts/api.yaml`, diff `getCoverage`/`listCoverageCompanies` against the design contract; `./gradlew check` green · skill: backend-developer
- [X] T088 [US3] Copy `api.yaml` to the frontend, `pnpm generate:api`; add `fetchCoverage()`, `fetchCoverageCompanies(issue, page)` to `hl-invest-frontend/app/lib/data.ts` (+ tests) · skill: frontend-developer
- [X] T089 [P] [US3] Create `hl-invest-frontend/app/ui/data-status/coverage-summary.tsx` and `hl-invest-frontend/app/ui/data-status/coverage-list.tsx`; show `ruleSetVersion` in the existing job panel in `hl-invest-frontend/app/ui/data-status/` when set · skill: frontend-developer
- [X] T090 [US3] Extend `hl-invest-frontend/app/(protected)/data-status/page.tsx` with the Coverage section under the job panels (reads `?issue=`); make T082–T083 pass; `pnpm typecheck && pnpm lint && pnpm test` green · skill: frontend-developer

**Checkpoint**: Gaps, short history and stale data are visible in one place.

---

## Phase 6: User Story 4 — Understand what each fact means (Priority: P3)

**Goal**: A Metrics guide page explains every fact; fact names in the facts table link to it and
show a one-line meaning on hover and focus.

**Independent Test**: Open Metrics guide: every fact shown on a company page has an entry with
meaning, "What it feeds" and scorecards; clicking a fact name on a company page opens its entry;
hover and keyboard focus show the one-line meaning.

### Tests for User Story 4 ⚠️

- [X] T091 [P] [US4] Frontend unit tests: `hl-invest-frontend/app/ui/metrics/metric-entry.test.tsx` (`id="<key>"`, name, meaning, "What it feeds", scorecard badges, "optional" note), `hl-invest-frontend/app/ui/companies/fact-name-tooltip.test.tsx` (link to `/metrics#<key>`; `shortMeaning` shown on hover **and** focus; `aria-describedby` set), and extend `facts-table.test.tsx`: every rendered fact row has a guide link and a definition (SC-010) · skill: frontend-developer
- [X] T092 [P] [US4] Playwright `hl-invest-frontend/e2e/metrics-guide.spec.ts` with mocked backend: guide groups in docs order with the intro text; from a company page, clicking "Operating income" lands on `/metrics#operating_income`; tabbing to a fact name shows its meaning (US4-AS1…AS4) · skill: frontend-developer

### Implementation for User Story 4

- [X] T093 [P] [US4] Create `hl-invest-frontend/app/ui/metrics/metric-entry.tsx` and `hl-invest-frontend/app/(protected)/metrics/page.tsx` (groups in docs/metrics.md order, short "How to read this" intro: facts are reported numbers, gaps are never zero; title `Metrics guide · HL Invest`, `robots: noindex`), `hl-invest-frontend/app/(protected)/metrics/loading.tsx` · skill: frontend-developer
- [X] T094 [P] [US4] Create `hl-invest-frontend/app/ui/companies/fact-name-tooltip.tsx` (accessible tooltip on hover and focus) · skill: frontend-developer
- [X] T095 [US4] Use `fact-name-tooltip.tsx` for fact names in `hl-invest-frontend/app/ui/companies/facts-table.tsx` · skill: frontend-developer
- [X] T096 [US4] Add **Metrics guide** to `hl-invest-frontend/app/ui/nav-links.tsx` (final order: Home, Companies, Data status, Metrics guide, Sign out) with `nav.test.tsx`; disallow `/metrics` in `hl-invest-frontend/app/robots.ts` with `seo.test.ts`; make T091–T092 pass; `pnpm typecheck && pnpm lint && pnpm test` green · skill: frontend-developer

**Checkpoint**: All four stories work on fixtures (quickstart §3).

---

## Phase 7: Deployment

**Purpose**: Release the three services and the chart in the order of contracts/deployment.md,
then prove the success criteria on the homelab.

- [X] T097 Run quickstart §3 end to end locally (worker replay runs + the app, signed in) and tick each expected result; fix anything that fails before releasing · skill: none. **Done 2026-12-12: all expected results hold (13 admitted, 3 not; 7,108 facts; second run 0 inserted; pages checked signed in). Found: 7 of 13 companies under 10 years of core facts because of fact-rule mapping gaps (BRK-B, V, GOOGL diluted shares; GS, MS revenue; CME, O long-term debt; O operating/pre-tax income). Needs a live concept check before release.**
- [X] T098 [P] In `hl-helm/charts/apps/hl-invest/`: replace the single `worker:` block in `values.yaml` with `workerDefaults:` (image, `tmpDirs`, env incl. `EDGAR_MODE=live`, secret `apps/hl-invest/worker` key `sec_user_agent` → `SEC_USER_AGENT`, postgres dependency) and the `workers:` list (heartbeat `0 6 * * *` 256Mi; universe-refresh `0 2 * * 0` 512Mi; fundamentals-refresh `0 4 * * 0` 768Mi; each `activeDeadlineSeconds: 3600`); update `values.schema.json` and `ci/default-values.yaml`; make `templates/worker.yaml` range over `workers` rendering `hl-invest-worker-<name>` CronJobs with args `["run", "<name>"]` and 001's settings (`concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 600`, history 3/3, `backoffLimit: 0`, `restartPolicy: Never`, `terminationGracePeriodSeconds: 30`) (deployment.md). **Done as `worker.jobs` under the existing `worker:` block; see deployment.md "Deviation from the plan".** · skill: homelab:hl-service-config
- [X] T099 Find every place that writes the worker image tag into hl-helm (`grep -rn "worker.workload.image\|\.worker\.workload" hl-helm hl-invest-worker/.github`) and change it to `.workerDefaults.workload.image`; `helm template charts/apps/hl-invest -f charts/apps/hl-invest/ci/default-values.yaml` renders three CronJobs with their own schedule and memory (quickstart §2). **No path change needed: the image stays at `worker.workload.image`; a scratch bump updated all three CronJobs.** · skill: homelab:hl-service-config
- [X] T100 Operator step (ask the user, wait): the user writes `sec_user_agent` (`"HL Invest <contact email>"`) to Vault at `kv/apps/hl-invest/worker` (homelab KUBECONFIG prefix per memory); confirm the key exists without printing its value. **Done 2026-12-15: key `sec_user_agent` present (version 1, starts "HL Invest ", contains "@", no trailing whitespace).** · skill: none
- [X] T101 Ask the user, then release in order (deployment.md "Rollout order"), each only after its gate is green: (1) merge the backend PR → check migrations V3–V5 + R__ applied and the new endpoints answer 401 unauthenticated; (2) merge the worker PR; (3) merge the hl-helm PR; (4) merge the frontend PR. After each merge, verify with `homelab:hl-deploy-status`. **Done 2026-12-15:** backend #3 (deploy hl-helm #41; V3–V5 + R__ applied, new endpoints 401), worker #4 (deployed with the chart in hl-helm #40: three CronJobs, `hl-invest-worker-sec` synced), frontend #3 (hl-helm #42). The service repos have no `HL_HELM_TOKEN`, so each deploy PR was opened by hand with `scripts/bump-image.py`. The live check found `/metrics` unprotected; fixed in frontend #4 (hl-helm #43), now 302 to login. · skill: homelab:hl-deploy-status
- [X] T102 Ask the user, then start the first runs by hand: `kubectl create job --from=cronjob/hl-invest-worker-universe-refresh universe-refresh-manual-1 -n hl-invest`, wait for it, then the same for `fundamentals-refresh`; check both `SUCCEEDED` in under 1 hour with no `edgar_rate_limited` log event (SC-007). **Done 2026-12-15.** universe-refresh SUCCEEDED in 2 m 53 s (1,367 evaluated, 1,346 admitted: 1,090 GENERAL, 106 BANK, 80 REIT, 70 INSURANCE). fundamentals-refresh SUCCEEDED in 10 m 38 s (1,291 companies loaded plus 55 from the aborted first attempt, 608,507 facts, 49,562 restatements, 466 splits; gaps 56,427 not reported, 48,984 no mapped line, 504 failed check), 0 rate-limit events, 0 non-200 responses, Postgres peak 303Mi of 512Mi. Two release bugs found and fixed on the way: the image lacked `rules/` (worker #5, hl-helm #44) and asyncpg's statement cache got Postgres OOM-killed after 55 companies (worker #6, hl-helm #45). Coverage: 662 companies have ≥ 10 years of every core fact, 684 do not (most often long_term_debt 524, revenue 307, diluted_shares 271), partly young companies and partly the fact-rule mapping gaps. · skill: homelab:hl-deploy-status
- [X] T103 Create `specs/002-us-universe-fundamentals/validation.md` (same structure as 001's) and record quickstart §5: active company count 800–2,000 and the 30-company sample (SC-001); Phase 0 years (SC-002); 50 random values against their filings (SC-003); the restatement company's as-of check (SC-005); page timings under 2 s and search under 1 s (SC-009); a manual re-run of both jobs adding no rows (SC-006) · skill: none
  - Done 2026-12-18 in `validation.md`: all criteria except SC-008 (the watch) pass after rules 1.2.0 (worker #8), which fixed ExxonMobil (SC-001) and JPMorgan long-term debt (SC-002). Open: Visa and Berkshire diluted shares need the full XBRL filings.
- [X] T104 Start the 4-week watch (quickstart §6, SC-008): record each Sunday's two runs in `validation.md` (run times, outcome, visible on Data status within 1 minute, not stale) · skill: none
  - Started 2026-12-18: the watch table is in `validation.md`, first Sunday 2026-12-20, last 2027-01-10. Record each Sunday's runs there; log any failure as a new task.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [X] T105 [P] Backend performance IT `BE-T/controller/CompanyPerformanceIT.kt` (SC-009): seed 1,500 companies with ≈ 30 facts × 17 years each (≈ 0.8 M fact rows, bulk-inserted with `COPY` or batched JDBC); list (including the per-page `yearsAvailable` aggregate over ≈ 0.8 M fact rows), search and facts endpoints each answer well under the page budget (assert < 500 ms server time) · skill: backend-developer
- [X] T106 [P] Update `hl-invest-worker/README.md` (new jobs, env vars, `EDGAR_MODE`, recording fixtures, never commit the user agent) and `hl-invest-worker/.env.example` if present (no secret values) · skill: python-backend-developer
- [X] T107 [P] Update `docs/architecture.md` and `docs/roadmap.md` where 002 changed them (row 002 status, the `workers:` chart list, rule files location); keep `docs/metrics.md` and `R__fact_definitions.sql` in step (same keys, same wording) · skill: none
- [X] T108 Final gates in all four repos (quickstart §2), constitution re-check against plan.md's table, and a final `git status` in each repo showing nothing uncommitted · skill: none

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (1)**: T001 → T002 → T003; T004 after T002.
- **Foundational (2)**: after Setup — **blocks all stories**. Backend T005 → T006–T009 → T010–T012. Worker T013 needs T006–T009; T014–T020 after T013 (T015/T016 parallel; T017 after T015/T016; T018 after T017; T019 after T013 + T017). EDGAR client T021–T023 parallel, T024 after them, T025 after T024 + T017, T026 after T025 (it finalizes the BDC rule in `universe-rules.yaml`, so US1's T028 and T031 start after T026), T027 any time after T023.
- **US1 (3)**: after Foundational.
- **US2 (4)**: after Foundational; its worker integration tests run `universe-refresh` first, so they need US1's worker part (T036–T040). Backend and frontend halves need only Foundational (backend reads seeded fixtures).
- **US3 (5)**: worker part after US2's T067 (it extends `fundamentals_job.py`); backend and frontend parts after Foundational.
- **US4 (6)**: after US2's T077 (it changes `facts-table.tsx`); T093 can start after Foundational + T074.
- **Deployment (7)**: after all four stories (or after US1+US2 for an MVP release; see below).
- **Polish (8)**: T105–T107 any time after the stories; T108 last.

### User Story Dependencies

```text
Setup ─▶ Foundational ─┬─▶ US1 (P1, MVP) ──▶ US2 worker ──▶ US3 worker
                       ├─▶ US2 backend + frontend ──▶ US4 (facts-table links)
                       └─▶ US3 backend + frontend
                                     all ──▶ Deployment ──▶ Polish
```

### Within Each User Story

- Tests first, failing; then domain → pure services → repositories → job → registry for the
  worker; model → repository → service → DTO/controller → contract export for the backend;
  contract copy → `generate:api` → `data.ts` → UI leaves → page → e2e for the frontend.
- Files edited by several tasks, in order, never in parallel:
  `hl-invest-frontend/app/lib/data.ts` (T045, T074, T088), `nav-links.tsx` (T049, T096),
  `robots.ts` (T049, T096), `facts-table.tsx` (T077, T095), `CompanyController.kt` (T043, T072),
  `CompanyService.kt` (T043, T071), `fundamentals_job.py` (T067, T085), `registry.py` (T040,
  T068), `test_table_access.py` (T040, T068, T085), `test_fundamentals_run.py` (T055, T080),
  `hl-invest-backend/contracts/api.yaml` (T044, T073, T087).

### Parallel Opportunities

- Setup: T004 alongside T003.
- Foundational: T015, T016 together; T021, T022, T023 together; T027 alongside T024–T026; the
  backend track (T010–T012) alongside the worker track once T013 is done.
- US1: T028–T030, T032–T035 together; T036 and T041 together; worker (T036–T040), backend
  (T041–T044) and frontend (T045–T049, after T044) as three tracks.
- US2: T050–T054, T056–T063 together; T064 and T069 together; T075, T076 together.
- US3: T079–T083 together; T084 and T086 together; T089 alongside T088.
- US4: T091, T092 together; T093, T094 together.
- Deployment: T098 alongside T097.

---

## Parallel Example: User Story 1

```bash
# Tests first, together:
Task: "test_membership.py in hl-invest-worker/tests/unit/service/universe/"
Task: "test_classification.py in hl-invest-worker/tests/unit/service/universe/"
Task: "test_listings_reconciler.py in hl-invest-worker/tests/unit/service/universe/"
Task: "CompanyControllerIT.kt in hl-invest-backend/src/test/kotlin/com/valyalkin/hlinvest/controller/"
Task: "companies-table / company-filters / not-advice-notice tests in hl-invest-frontend/app/ui/"

# Then three tracks:
Task: "Worker: domain → membership/classification/reconciler → repositories → universe_job → registry"
Task: "Backend: Company/Listing model → repositories → CompanyService → CompanyController → api.yaml"
Task: "Frontend (after api.yaml): generate:api → data.ts → notice, filters, table → page → nav"
```

## Parallel Example: User Story 2

```bash
# Golden tests together:
Task: "test_periods.py, test_fact_mapper.py, test_checks.py, test_gaps.py, test_phase0_golden.py in hl-invest-worker/tests/unit/service/fundamentals/"
Task: "FactTableAssemblerTest.kt, FactControllerIT.kt, CompanyDetailIT.kt, MetricControllerIT.kt in hl-invest-backend"
Task: "fact-cell, facts-table, as-of-picker tests in hl-invest-frontend/app/ui/companies/"
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. Setup and Foundational (including fixture recording and the R-102 frame check).
2. US1: universe job + Companies page.
3. **Stop and validate**: run quickstart §3 steps for US1. This already answers "is the universe
   right?" (SC-001 sample) before any facts are loaded.

### Incremental Delivery

1. US1 → validate the universe.
2. US2 → the company page with provenance and point-in-time: the data foundation 004 needs.
   US1 + US2 together are the smallest useful release.
3. US3 → coverage on Data status.
4. US4 → Metrics guide and tooltips.
5. Deployment once all four are green locally (or US1 + US2 first, with US3/US4 in a second
   release, if the user prefers; the chart change and Vault secret are needed by the first).

---

## Notes

- `[P]` = different files, no dependency on an unfinished task.
- Never call SEC EDGAR from tests or local runs; only `scripts/record_edgar.py` (T026) and the
  deployed worker (`EDGAR_MODE=live`) do.
- `SEC_USER_AGENT` is a secret: never commit, log or print it.
- `financial_facts` and `filings` are insert-only; anything that seems to need an update is a
  new row or a new rule version.
- No ratios, scores or rankings in this feature (FR-016).
- Commit after each task or logical group; stop at any checkpoint to validate the story alone.
