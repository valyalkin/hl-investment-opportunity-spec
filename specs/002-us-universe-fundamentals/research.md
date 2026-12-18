# Research: US Universe and Fundamentals

**Feature**: `002-us-universe-fundamentals` | **Plan**: [plan.md](./plan.md) | **Spec**: [spec.md](./spec.md)

Decisions R-101 … R-122. 001's decisions (R-001 … R-020) still hold unless a decision here says
otherwise. Every `NEEDS CLARIFICATION` from the Technical Context is resolved below.

---

## R-101: Repositories and branches

- **Decision**: Same three service repos and hl-helm as 001. Each gets a branch
  `002-us-universe-fundamentals` as a git worktree inside this spec repo (gitignored). The two
  worktrees currently on onboarding branches (`hl-invest-backend` on `onboard/homelab`,
  `hl-invest-worker` on `docs/local-run`, `hl-helm` on `onboard/hl-invest-worker`) are merged or
  closed first so 002 branches from an up-to-date `main`.
- **Rationale**: 001's model (R-001) worked; the open branches would otherwise conflict with the
  CronJob template change (R-119).

## R-102: Which SEC EDGAR endpoints

- **Decision**: Four public, key-free endpoints:

  | Endpoint | Used for | Calls per weekly run |
  |---|---|---|
  | `www.sec.gov/files/company_tickers_exchange.json` | CIK ↔ ticker ↔ exchange (`NYSE`, `Nasdaq`, `OTC`, `CBOE`) for every listed filer | 1 |
  | `data.sec.gov/api/xbrl/frames/dei/EntityPublicFloat/USD/CY{yyyy}Q{q}I.json` | Public float of **every** filer for one calendar quarter-end, in one call | 8 (last 8 quarters) |
  | `data.sec.gov/submissions/CIK##########.json` | SIC code and description, entity type, fiscal year end, former names, tickers, recent filings (forms, accession numbers, filing dates) | ≈ 2,000 (size candidates only) |
  | `data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | Every XBRL fact the company ever filed, with `form`, `accn`, `filed`, `start`, `end`, `fy`, `fp`, `frame` | ≈ 1,500 on first load; only companies with a new annual filing afterwards (R-110) |

- **Rationale**: The frames call answers "who is big enough" for the whole market in 8 requests,
  so `submissions` is fetched only for size candidates instead of the ~6,000 NYSE/Nasdaq CIKs.
  Total first load ≈ 3,500 requests ≈ 8 minutes at the worker's rate (R-104), far inside 1 hour
  (SC-007).
- **Verification (live check 2026-12-11, 18 requests, all `200`)**:
  - Tickers file: fields `cik, name, ticker, exchange`; exchanges `Nasdaq` (4,336 rows), `NYSE`
    (3,245), `OTC`, `CBOE`, `TXSE` and null; 6,013 CIKs on NYSE/Nasdaq.
  - Frames `dei/EntityPublicFloat/USD/CY{yyyy}Q{q}I` work. Each company appears only in the frame
    of its own fiscal Q2 end (the calendar-Q2 frame holds ≈ 4,300 rows, others 200–500), so the
    8-quarter union is required. Union over 2024Q4–2026Q3: 4,130 of the 6,013 listed CIKs have a
    float, **1,371 ≥ US$2B** (inside SC-001's 800–2,000). All Phase 0 US companies are present;
    TSM (20-F) is absent. Some rows have `val: 0`; they are ignored (treated as no float).
  - `submissions`: `sic` is a string and may be `""` (stored as null); `entityType`,
    `sicDescription`, `fiscalYearEnd` (`MMDD`), `tickers`, `exchanges`, `formerNames`,
    `filings.recent` columns present. `recent` holds ≥ 1 year or ≥ 1,000 filings, so the latest
    annual report is always in it (JPMorgan: 26,481 filings in one year, latest 10-K included).
  - `companyfacts`: rows carry `start, end, val, accn, fy, fp, form, filed, frame`; files 3–8 MB
    (Apple 3.9 MB, JPMorgan 8.2 MB). A 10-K row can be a 3-month period with `fp: FY`, which
    confirms that annual periods are selected by duration (R-109), not by `fp`.
  - The fallback (float from `companyfacts` for every listed 10-K filer) is not needed.
- **Alternatives considered**: Nightly bulk `companyfacts.zip` / `submissions.zip` (≈ 1.5 GB
  compressed): two requests, but needs gigabytes of scratch space in a read-only-root pod and
  downloads ~18,000 filers to use 1,500. Kept as the option for a future full re-load; rejected
  as the weekly path. Third-party fundamentals APIs: cost money and lose filing-level provenance.

## R-103: Public float as the size filter

- **Decision**: For each CIK take the **latest** `EntityPublicFloat` value in USD across the last
  8 calendar quarters of frames, with the frame's quarter-end as its as-of date. A company is a
  size candidate when that value ≥ `size_threshold_usd` (default `2_000_000_000`). A company with
  no float in that window is not admitted; an active company with no float keeps its status and
  is flagged "size unknown" (spec edge case). Floats in other currencies are ignored (US scope).
- **Retain buffer** (finance review 2026-12-11): an admitted company stays active while its float
  is ≥ `retain_threshold_usd` (US$1B), and also while it has been below that level in fewer than
  `retain_consecutive_reports` (2) consecutive annual floats. `companies.below_retain_count`
  counts consecutive floats below the retain level; it changes only when a new float (new
  `public_float_as_of`) arrives, and resets to 0 at or above the level. A kept company below the
  admission threshold is shown with `sizeBuffer = true`. Rationale: the approach buys quality
  companies in panics, exactly when their float collapses; dropping them at the next 10-K would
  remove the candidates, and a single threshold would flip companies near US$2B each year.
- **Rationale**: Public float is reported once a year on the 10-K cover, as of the last business
  day of the second fiscal quarter, so it is up to ~18 months old; 8 quarters covers every
  fiscal-year end. It excludes insider holdings, so it under-states market cap for
  founder-controlled companies; 003 replaces it with market cap (spec Assumptions).

## R-104: Rate limiting, retries and the User-Agent

- **Decision**: One shared async HTTP client (`httpx.AsyncClient`, HTTP/1.1, 30 s timeout) with:
  a token bucket at **8 requests/second** across all tasks, at most 4 requests in flight;
  `User-Agent` from the secret `SEC_USER_AGENT` (validated non-empty, must contain `@`);
  `Accept-Encoding: gzip`. Retries: up to 4 with exponential backoff and jitter (1 s → 16 s) on
  connection errors, `429` and `5xx`. Any `403` is treated as the SEC rate-limit block (its body
  was not observed live, so the client does not depend on its text): it triggers a 10-minute
  pause once; a second one aborts the run as `FAILED` ("SEC rate limit reached"). `404` on `submissions`/`companyfacts` = "company has no data" (not
  retried).
- **Rationale**: SEC fair-access policy: ≤ 10 requests/second with a declared contact; exceeding
  it blocks the IP for about 10 minutes (spec FR-024, Constitution III). 8/s leaves headroom.
- **Alternatives considered**: A third-party SEC client library: adds a dependency for four GET
  calls and hides the rate policy. Rejected.

## R-105: Universe membership rules (FR-001, FR-002)

- **Decision**: Evaluated in this order; the first failing rule is the inactive reason:

  | # | Rule | Source | Reason code if failed |
  |---|---|---|---|
  | 1 | Has a listing with exchange `NYSE` or `Nasdaq` | tickers file | `NOT_LISTED` |
  | 2 | New company: public float ≥ `size_threshold_usd`. Active company: float ≥ `retain_threshold_usd`, or below it in fewer than `retain_consecutive_reports` consecutive annual floats (R-103) | frames | `BELOW_SIZE_THRESHOLD` |
  | 3 | Latest annual report form is `10-K` (or `10-K/A`), filed within the last 18 months | submissions | `NOT_A_10K_FILER` (20-F/40-F filers) or `NO_RECENT_ANNUAL_REPORT` |
  | 4 | SIC not in the excluded list (`6770` blank checks; `6722`, `6726` investment funds and trusts; `6221` commodity trusts) | submissions | `EXCLUDED_TYPE` |
  | 5 | Entity type is `operating` | submissions | `EXCLUDED_TYPE` |

  Excluded ticker shapes (not common shares): suffixes for warrants, units, rights and preferred
  series (`-WT`, `-WS`, `-U`, `-UN`, `-R`, `-RT`, `-P*`), configured as patterns.
- **Rationale**: Mirrors approach Step 1 within EDGAR-only data. REITs (SIC 6798) are kept for
  the REIT scorecard.
- **Business development companies (BDCs): decided 2026-12-11.** BDCs are funds in substance
  and must be excluded, but they file as `entityType: "operating"`, so neither rule 4 nor rule 5
  catches them. Rule: exclude companies with no SIC code (`exclude_missing_sic: true`).
  Evidence (`record_edgar.py --report-exclusions`, 2026-12-11): all 1,371 size candidates have
  `entityType: "operating"`; **9** have an empty SIC and **all 9 are BDCs** (HCXY, ARCC, MAIN,
  FSK, GBDC, TSLX, OBDC, BXSL, OTF). ARCC, FSK and OBDC each report
  `InvestmentOwnedAtFairValue`, `InvestmentOwnedAtCost` and `NetAssetValuePerShare`. No
  operating company is lost, so the investment-company-line marker is not needed. If a later
  run shows a non-fund with an empty SIC, that marker is the fallback.
- **Where it lives**: `rules/universe-rules.yaml` in the worker (R-112).

## R-106: Companies, listings, tickers and the primary listing (FR-003, FR-004)

- **Decision** (revised 2026-12-11 after the live check):
  - One `companies` row per CIK (unique).
  - **One listing per company in 002**: the first row for the CIK in the tickers file whose
    exchange is `NYSE`/`Nasdaq` and whose ticker matches no excluded pattern. It is the primary
    listing (rule `SEC_FIRST_LISTED` in `universe-rules.yaml`). The schema still allows several
    listings per company, so 003 can add share classes (using the price provider's security
    type) and the rule `HIGHEST_TRADED_VALUE` without a migration.
  - **Ticker change**: when that first ticker differs from the listing's current ticker, the
    listing keeps its id and its ticker changes; the old ticker goes to `listing_ticker_history`
    with `valid_to`. A company that no longer has any NYSE/Nasdaq ticker becomes inactive
    (`NOT_LISTED`) and its listing gets `delisted_on`.
  - A ticker reused by another CIK is a different listing of a different company; tickers are
    never keys.
- **Rationale**: The live check showed that the tickers file lists, under one CIK, share classes
  together with preferred shares, company-issued notes and funds (JPMorgan: JPM, JPM-PC…PM,
  AMJB, VYLD; Alphabet: GOOGL, GOOG, GOOGM, GOOGN). EDGAR cannot tell them apart; SEC order puts
  the main class first (GOOGL, BRK-B, JPM). Clarified 2026-12-11 (spec).
- **Alternatives considered**: Keep every ticker that passes the suffix patterns (shows notes and
  funds as share classes); a hand-maintained list of multi-class companies (manual upkeep).
  Rejected.

## R-107: Scorecard type and cyclical flag (FR-005)

- **Decision**: A table of SIC ranges in `universe-rules.yaml`, evaluated first match wins:

  | Scorecard / flag | SIC codes |
  |---|---|
  | `REIT` | 6798 |
  | `BANK` | 6020–6036 (banks and savings institutions) and 6141 (consumer lenders), plus the CIK exceptions below. Rest of 6000–6199 (crypto, payments, mortgage, card networks) is `GENERAL` (universe-rules 1.1.0) |
  | `INSURANCE` | 6300–6411 (insurance carriers and agents) |
  | `GENERAL` | everything else, including 6200–6299 (brokers, exchanges, asset managers) |
  | `cyclical = true` | 1000–1499 (mining, coal, oil & gas, minerals), 2600–2631 (paper and pulp), 2810–2821 (basic chemicals), 2900–2999 (refining), 3310–3399 (primary metals), 3711–3716 (motor vehicles), 1531 and 1520–1529 (homebuilders), 4400–4499 (shipping), 4512 (airlines) |

- **Known approximations for 004** (finance review 2026-12-11): utilities (SIC 4900–4999) stay
  `GENERAL` in 002; their leverage needs separate thresholds or a type in 004. REIT FFO uses total
  D&A where property depreciation is not reported separately (docs/metrics.md "Known limits").
- **CIK exceptions** (`classification_exceptions` in `universe-rules.yaml`, versioned): bank
  holding companies filed under broker codes (SIC 6211) go to `BANK`: Goldman Sachs, Morgan
  Stanley, Charles Schwab; and, from universe-rules 1.1.0, those filed as SIC 6199: American
  Express, Synchrony, SoFi. Each entry names the company and the reason.
- **Revised 2026-12-16 (live run)**: 6000–6199 had put 17 SIC-6199 companies (crypto miners,
  Coinbase, Circle, Strategy) plus payments and mortgage firms into `BANK`, where bank-only core
  facts were missing forever. Probe of the live SEC data, 68 companies, confirmed the split.
- **Rationale**: approach §3.3 (separate models for banks and insurers; cyclicals excluded at
  first). Revised 2026-12-11 (finance review): one `FINANCIAL` type made insurers, exchanges and
  asset managers fail bank-only core facts forever. SIC is the only
  industry code in EDGAR. Misclassifications are fixed by a new rule-set version (spec: no manual
  overrides).

## R-108: Record/replay of EDGAR responses (FR-025)

- **Decision**:
  - `tests/fixtures/edgar/` holds recorded responses: the tickers file and frames trimmed to the
    fixture CIKs, and `submissions` + `companyfacts` for a fixture set: AAPL, KO, JNJ, V, JPM
    (Phase 0), plus a REIT (O), an insurer (BRK), a multi-ticker company (GOOGL), a SPAC, three BDCs
    (ARCC, FSK, OBDC),
    a 20-F filer, a below-threshold company, and a company with a known restatement. `companyfacts`
    is trimmed to the concepts in `fact-rules.yaml` to keep the files small.
  - `scripts/record_edgar.py` (operator-run, needs `SEC_USER_AGENT`) fetches and trims these
    files; it is never run in CI.
  - In code, the EDGAR client takes an `httpx` transport. Tests and `EDGAR_MODE=replay` (the local
    default) use a transport that serves the fixture files; `EDGAR_MODE=live` (only set in the
    chart) uses the network.
  - Synthetic fixtures (hand-written JSON) cover cases real companies don't reliably show: a
    fiscal-year-end change (10-KT), a value failing a check, a unit mismatch, 52/53-week years.
- **Rationale**: Constitution III/VI: tests and development never call live providers.

## R-109: Mapping reported lines to facts (FR-008, FR-009)

- **Decision**:
  - `rules/fact-rules.yaml` lists, per fact key (the keys in docs/metrics.md), an ordered list of
    `us-gaap` or `dei` concepts, the expected unit kind (`MONEY`, `SHARES`, `PER_SHARE`) and the period
    kind (`duration` or `instant`). Phase 0's lists (`phase0/src/phase0/edgar_check.py`, minus
    `ifrs-full`) are the starting point, extended to the full set.
  - **Fallback between facts**: a fact may declare `fallback_fact` (only
    `operating_income → pretax_income` in v1.0.0). A value taken this way is marked
    `is_fallback = true` and keeps its real concept.
  - **Derived facts** (rule `derive`): a fact may be computed from other facts of the **same
    filing and period**, as `minus` (a − b) or `sum` (required and optional parts). It is the only
    arithmetic the worker does in 002: reconstructing a reported line, not a ratio (FR-016). The
    value records `derived_from` (the input concepts) and the concept `derived:<key>`. No chains:
    inputs of a derivation are never derived themselves.
  - **Goodwill and intangibles** (finance review 2026-12-11): `goodwill` (`Goodwill`),
    `intangibles` (`IntangibleAssetsNetExcludingGoodwill`, else derived sum of
    `FiniteLivedIntangibleAssetsNet` and `IndefiniteLivedIntangibleAssetsExcludingGoodwill`) and
    `goodwill_impairment` (`GoodwillImpairmentLoss`). All three are optional and apply to every
    scorecard type; they feed tangible book value (bank price-to-tangible-book, return on tangible
    equity), ROIC excluding goodwill and an impairment flag in 004.
  - **Preferred shares** (finance review 2026-12-11): `preferred_dividends`
    (`PreferredStockDividendsIncomeStatementImpact`, `DividendsPreferredStock`) and
    `preferred_equity` (`PreferredStockValue`, `PreferredStockValueOutstanding`), optional, every
    scorecard type: they turn net income and equity into amounts per **common** share for banks
    and REITs that issue preferreds.
  - **Operating leases** (finance review 2026-12-11): `operating_lease_liabilities` =
    `OperatingLeaseLiability`, else derived sum of `OperatingLeaseLiabilityNoncurrent` (required)
    and `OperatingLeaseLiabilityCurrent` (optional). Optional (reported only from fiscal 2019, so
    earlier years are never gaps); not applicable to `BANK`. Kept **separate** from `total_debt`
    on purpose: lease-adjusted leverage is a scoring choice for 004, and adding a series that
    starts in 2019 would break the debt history.
  - **Debt** (finance review 2026-12-11): `us-gaap:LongTermDebt` *includes* the current portion and
    `LongTermDebtNoncurrent` excludes it, so mixing them per year changed the series' meaning and
    double-counted the current portion in total debt. v1.0.0 defines: `long_term_debt` =
    non-current only (`LongTermDebtNoncurrent`, `LongTermDebtAndCapitalLeaseObligations`, else
    derived `LongTermDebt − LongTermDebtCurrent`); `current_debt` = current portion
    (`LongTermDebtCurrent`, `LongTermDebtAndCapitalLeaseObligationsCurrent`);
    `short_term_borrowings` (optional) = `ShortTermBorrowings`, `CommercialPaper`,
    `OtherShortTermBorrowings`; `total_debt` = `DebtCurrent + long_term_debt` when `DebtCurrent`
    is reported, else the sum of the three (missing `long_term_debt` → gap; missing optional parts
    are skipped). `total_debt` is not applicable to `BANK` (deposits and borrowings are the
    bank's raw material; the bank scorecard does not use net debt). Concept availability is
    re-checked on AAPL, KO and JPM when fixtures are recorded (tasks T026).
  - **Choosing among concepts — one line per series** (revised in the finance review
    2026-12-11): for each company and fact, the **primary concept** is the highest-priority
    concept with values in at least half of the company's annual periods for that fact (if none
    reaches half, the one with the most periods; ties go to priority). Every period uses the
    primary concept when it has a value; other periods are filled from the remaining concepts in
    priority order. All filings of the chosen concept for a period form its history. This keeps
    a series on one definition (e.g. Apple's D&A spread over three concepts of different scope;
    equity including vs excluding non-controlling interests), so year-over-year changes used by
    Piotroski and the signals are not artefacts of a concept switch, while relabelling (e.g. ASC
    606 revenue in 2018) is still bridged. The backend marks a cell whose concept differs from
    its row's most common concept (`FactRow.primaryConcept`), so a switch is always visible.
  - **Annual periods only**: facts from forms `10-K`, `10-K/A`, `10-KT`, `10-KT/A`; durations
    of 350–380 days (52/53-week years included); instants dated on a fiscal-year end.
- **Rationale**: architecture §4 (versioned mapping, fallbacks); Phase 0 findings.

## R-110: Fiscal years, periods, and which facts to store (FR-010, FR-011)

- **Decision**:
  - **Fiscal year is derived from the period end, not EDGAR's `fy` field.** `fy` is the fiscal
    year of the *filing*, so a FY2024 10-K labels its FY2022 comparatives `fy=2024`. Rule:
    `fiscal_year = year(period_end)` when the period ends in June–December, otherwise
    `year(period_end) − 1` (the Compustat convention; revised in the finance review 2026-12-11).
    A fiscal year is labelled by the calendar year holding most of its months, so companies line
    up across crisis years and with macro data: Apple (September) and Coca-Cola (December) keep
    their calendar year; a 52/53-week year ending 1–7 January and Walmart's year ending 31 January
    2025 are 2024. The company's own label (Walmart calls that year "fiscal 2025") is not stored;
    the real period dates are always shown. The earlier `year(period_end − 7 days)` rule put
    January–May year-ends almost a year later than their peers.
  - **Fiscal-year-end dates** for a company = the end dates of its annual duration facts. Instant
    facts are kept only when dated on one of them (± 3 days).
  - **Cover-page facts** (`dei:EntityPublicFloat`, `dei:EntityCommonStockSharesOutstanding`) are
    dated at the fiscal Q2 end or the cover date, not a fiscal-year end. They are attached to the
    fiscal year of the annual report that contains them (same accession), with their own date as
    `period_end` (rule `period: cover` in `fact-rules.yaml`).
  - **Transition periods** (form `10-KT`, or a duration of 30–349 days within an annual filing
    that marks a year-end change) are stored with `period_kind = TRANSITION`, never merged into a
    fiscal year (spec edge case).
  - **Store a row only when it adds information**: a value is inserted when its
    (company, fact, period start, period end) is new, or its value differs from the latest stored
    row for that period. Comparatives repeated unchanged in later 10-Ks are not stored again; the
    first filing date of a value is what point-in-time needs.
  - **Stock splits**: a later 10-K reports earlier years' share counts on the post-split basis.
    Each changed row records `change_kind`: `SPLIT` when a share or per-share fact's new ÷
    previous value is within 0.5% of a configured split ratio (`split_ratios` in
    `fact-rules.yaml`), otherwise `RESTATEMENT` (the first row is `ORIGINAL`). Money facts are
    never split-classified. 002 does not convert older years onto one basis; 003 brings split
    history from the price provider and per-share series are computed split-adjusted from then.
  - Each filing, fact and public float records `source = 'EDGAR'` (Constitution III); later
    providers add their own codes.
  - Uniqueness: `(company_id, fact_key, period_end, period_start, accession_number)`; inserts use
    `ON CONFLICT DO NOTHING`, so re-runs are no-ops (FR-018).
- **Incremental loading**: the universe job stores each company's latest annual accession number
  from `submissions`. The fundamentals job fetches `companyfacts` only for companies whose
  latest annual accession or `fact-rules` version differs from what was last loaded
  (`companies.facts_loaded_accession`, `facts_loaded_rules_version`). A weekly run with no new
  10-Ks makes ~0 `companyfacts` calls.

## R-111: Validation checks and gaps (FR-012)

- **Decision**: Checks in `fact-rules.yaml` (v1.0.0):

  | Check | Facts |
  |---|---|
  | `UNIT_MATCHES` | all: `MONEY` → a 3-letter ISO 4217 code (`USD`, `EUR`, …); `SHARES` → `shares`; `PER_SHARE` → `<code>/shares` |
  | `SINGLE_CURRENCY` | money and per-share facts: if the company reports the fact for the same period in two currencies, every value of that period fails (no currency is picked) |
  | `NON_NEGATIVE` | revenue, cost of revenue, total assets, current assets/liabilities, cash, receivables, PP&E, total liabilities, debts, capex, D&A, interest expense, dividends, buybacks, SBC |
  | `POSITIVE` | total assets, diluted shares, shares outstanding, public float |
  | `NOT_ABOVE_TOTAL_ASSETS` | cash, current assets, receivables, PP&E, goodwill, intangibles, operating lease liabilities (same period) |
  | `MAGNITUDE` | absolute value < 10¹⁴ (money, any currency, unconverted) or < 10¹³ (shares) |

  Capex, dividends and buybacks are stored as positive outflows (the us-gaap `Payments…`
  concepts are already positive).

  Live check of the extended facts (2026-12-11, Apple, JPMorgan, Realty Income): most facts have
  12–20 years; companies move between concepts over time (Apple's D&A spreads across three
  concepts), which the per-period priority in R-109 handles. Concept order follows coverage
  (e.g. `PaymentsOfDividends` before `PaymentsOfDividendsCommonStock`: 16 vs 3 years for Apple).
  REITs report neither `PropertyPlantAndEquipmentNet` nor `RetainedEarningsAccumulatedDeficit`
  (Realty Income), so `ppe_net` and `retained_earnings` are not applicable to `REIT` (R-114).
- **Gap reasons**, per company, fiscal year (from its first to latest annual period) and
  **applicable** fact (by scorecard type, R-114):
  - `NOT_REPORTED`: no mapped concept has a value for this fact in **any** year (the line is
    structurally absent, e.g. a bank's cost of revenue).
  - `NO_MAPPED_LINE`: the fact has values in other years but none for this one (a likely mapping
    gap to fix in the next rule version).
  - `FAILED_CHECK`: a value exists but failed a check; the raw value, check name and filing are
    kept on the gap.
- **Storage**: `fact_gaps` holds the **current** gap set for a company and is replaced for that
  company in the same transaction as its new facts. It is derived from the append-only facts plus
  the rules version, so replacing it loses nothing.

## R-112: Rule files and versions (FR-002, FR-005, FR-009, FR-012, FR-017)

- **Decision**: Two YAML files in the worker repo, each with a semantic `version`, loaded and
  validated with pydantic at start (invalid → exit `2`):
  - `rules/universe-rules.yaml`: size threshold, exchanges, excluded SICs, excluded entity types,
    ticker patterns, primary-listing rule, SIC classification, cyclical ranges, max annual report
    age.
  - `rules/fact-rules.yaml`: fact mapping, fallbacks, checks, core facts per scorecard (R-114),
    applicable facts per scorecard, stale-after months (15), fetch-failure share (0.05).
  - `job_runs` gains `rule_set_version` (`universe-rules@1.0.0` or `fact-rules@1.0.0`); the
    worker version (image tag with git sha) already records the commit (architecture §5).
- **Rationale**: Constitution II (named, versioned configuration); one file per job keeps one
  version string per run. YAML because it is reviewed by eye.
- **Alternatives considered**: Rules in database tables: editable without a release, but then
  they are not reviewed and versioned with the code that interprets them. Rejected.

## R-113: Fact definitions, the Metrics guide and one set of keys (FR-022, FR-023)

- **Decision**: A `fact_definitions` table (key, name, statement group, sort order, one-line
  meaning, explanation, "feeds", applicable scorecards, unit kind), filled by a Flyway
  **repeatable** migration `R__fact_definitions.sql` generated from docs/metrics.md content.
  Flyway re-applies a repeatable migration when its checksum changes, so wording edits need no new
  versioned migration (Constitution VII's immutability rule covers versioned migrations).
  Consistency guards:
  - `financial_facts.fact_key` and `fact_gaps.fact_key` have foreign keys to `fact_definitions`.
  - A worker integration test fails if a key in `fact-rules.yaml` has no definition (SC-010).
  - The backend serves `GET /api/v1/metrics`; the facts endpoint returns keys only, and the
    frontend joins them to definitions for labels, hover text and links.
- **Rationale**: One source of keys for worker, backend and UI; the guide's content is shared
  reference data, like `jobs`.
- **Alternatives considered**: Static content in the frontend: no foreign key, so keys could
  drift silently from the worker. Rejected.

## R-114: Core and applicable facts per scorecard (clarified 2026-12-10)

- **Decision**: In `fact-rules.yaml`:
  - Core `GENERAL`: revenue, operating_income, pretax_income, net_income, operating_cash_flow,
    capex, total_assets, equity, cash, diluted_shares. (fact-rules 1.1.0 removed long_term_debt:
    a debt-free company reports no debt line, so it was always short. It stays applicable.)
  - Core `BANK`: revenue, net_income, total_assets, equity, diluted_shares,
    net_interest_income, credit_loss_provision.
  - Core `INSURANCE`: revenue, net_income, total_assets, equity, diluted_shares.
  - Core `REIT`: revenue, net_income, operating_cash_flow, total_assets, equity, cash,
    diluted_shares, real_estate_depreciation. (1.1.0: REITs pay no corporate tax and mostly
    report no operating or pre-tax income line; the live run of 2026-12-16 showed both short for
    most REITs.)
  - **Applicable** (for gaps): `GENERAL` all general facts; `BANK` excludes cost of revenue,
    gross profit, current assets/liabilities, capex, PP&E and total debt; `INSURANCE` excludes
    the same except total debt (holding-company debt matters) plus the bank-only facts; `REIT` excludes cost of revenue, gross
    profit, PP&E and retained earnings (live check, R-111) and adds the REIT extras. The bank extras apply only to `BANK`.
- **One source of applicability**: the rule file's `not_applicable` lists are the source;
  `fact_definitions.scorecards` mirrors them for display (the frontend hides rows that do not
  apply), and an integration test (tasks T019) fails if the two differ.
- **Coverage measure**: a company "has 10+ years" when every core fact of its scorecard has ≥ 10
  fiscal years with a value (fallbacks count).

## R-115: Coverage and staleness (FR-020, FR-021)

- **Decision**: At the end of each company's load the worker writes one `company_coverage` row:
  years per core fact, minimum core years, gap counts by reason, first and last fiscal year, last
  fiscal year end, last annual filing date, and `fundamentals_stale_after` = last fiscal year end
  + 15 months. The backend derives `stale = today > fundamentals_stale_after` at read time, and
  serves the summary and drill-down lists (`/api/v1/coverage`, `/api/v1/coverage/companies`).
- **Rationale**: Core-fact rules live in the worker's rule file (architecture §1: the worker
  computes, the backend serves), while "is it stale today" is a read-time comparison like 001's
  job staleness (001 R-018).

## R-116: Point-in-time reads in the backend (FR-011, FR-013–FR-015)

- **Decision**: The facts endpoint runs one query per company:
  `SELECT DISTINCT ON (fact_key, period_start, period_end) … WHERE company_id = ? AND filed_on <= ?
  ORDER BY fact_key, period_start, period_end, filed_on DESC, accession_number DESC`, with
  `asOf` defaulting to today. History (earlier values) is the same rows without `DISTINCT ON`,
  returned inline per cell (`history[]`, usually 0–2 entries). Gaps are shown only in the current
  view; in an "as known on" view a missing year is simply not yet filed, and a missing value is
  shown as "not known on this date".
  Index: `(company_id, fact_key, period_end, filed_on DESC)`.
- **Rationale**: ≈ 30 facts × ≈ 17 years ≈ 500 cells per company, a single indexed query well
  under SC-009's 2 seconds.

## R-117: Backend API additions (FR-007, FR-013, FR-020–FR-022)

- **Decision** (all `GET`, authenticated, read-only, additive to v1):

  | Path | Returns |
  |---|---|
  | `/api/v1/companies` | Paged `CompanySummary` items. Query: `q` (name, current or former ticker; case-insensitive contains), `exchange` (`XNYS`/`XNAS`), `scorecardModel`, `cyclical`, `status` (default `ACTIVE`), `sort` (`name,asc` default; `publicFloat,desc`), `page`, `size` (default 50, max 100) |
  | `/api/v1/companies/{companyId}` | `CompanyDetail`: header, listings with ticker history, SIC, classification, inactive reason, public float, rule versions |
  | `/api/v1/companies/{companyId}/facts` | `FactTable`: periods (fiscal year, start, end, kind) and per fact key a list of cells (value, unit, concept, fallback, filing, history) or gaps. Query: `asOf` (date, optional) |
  | `/api/v1/metrics` | Fact definitions, paged (default and max size 100; the list is < 100, so one page holds all) |
  | `/api/v1/coverage` | Summary counts |
  | `/api/v1/coverage/companies` | Paged list filtered by `issue` (`SHORT_HISTORY`, `GAPS`, `STALE`, `SIZE_UNKNOWN`) |

  `JobRun` gains `ruleSetVersion` (nullable). The 2 new jobs appear in `/api/v1/jobs` through
  their `jobs` rows.
- **Contract change**: additive only (new paths, new optional field), so it stays **v1, backward
  compatible** (Constitution IX).
- Exchange in the API is the ISO 10383 MIC (`NYSE` → `XNYS`, `Nasdaq` → `XNAS`); the mapping is
  in `universe-rules.yaml`. Money fields on companies (public float) are `{ "amount": "391035000000", "currency": "USD" }`.
  Fact values are `{ "value", "unit", "currency" }` in the reported unit, never converted:
  money `unit` is the ISO 4217 code (`USD`, `EUR`), share counts `shares`, per-share
  `<code>/shares`; `currency` is the code for money and per-share values, null for shares.
- **`/metrics` is paginated** like every collection (Constitution IX), with a page size of 100
  so the whole guide (≈ 35 entries) arrives in one call. No exception to the paging rule.

## R-118: Frontend pages (FR-007, FR-013–FR-015, FR-022, FR-023, FR-026, FR-027)

- **Decision**: New protected routes `/companies`, `/companies/[companyId]`, `/metrics`; extended
  `/data-status`. Server components fetch through `app/lib/data.ts`; filters, sort, page and
  `asOf` live in the URL search params. Facts table: sticky first column (fact names grouped by
  statement), fiscal years newest first, horizontal scroll; compact numbers (`391.0 B`) with the
  exact value in the cell detail; each cell opens a disclosure (`<details>`-based, keyboard
  accessible) with provenance and history, linking to
  `https://www.sec.gov/Archives/edgar/data/{cik}/{accession without dashes}/`. Fact names link to
  `/metrics#<key>` and show the one-line meaning in an accessible tooltip (on hover and on focus,
  `aria-describedby`). A shared `<NotAdviceNotice>` banner on `/companies` and company pages.
  Navigation: Home, Companies, Data status, Metrics guide.
- **Rationale**: frontend-developer skill patterns (server data, URL state); Constitution II
  notice; jsx-a11y.

## R-119: Chart: more than one CronJob

- **Decision**: Change hl-helm `charts/apps/hl-invest` from a single `worker:` CronJob to a
  `worker.jobs` list (implemented under the existing `worker:` block, contracts/deployment.md), one CronJob per job, sharing the image, env and secrets:

  | Job | Schedule (UTC) | `activeDeadlineSeconds` | Memory limit |
  |---|---|---|---|
  | `heartbeat` | `0 6 * * *` (unchanged) | 3600 | 256Mi |
  | `universe-refresh` | `0 2 * * 0` (Sunday) | 3600 | 512Mi |
  | `fundamentals-refresh` | `0 4 * * 0` (Sunday, 2 h later) | 3600 | 768Mi |

  New secret `SEC_USER_AGENT` from Vault `kv/apps/hl-invest/worker` (key `sec_user_agent`); env
  `EDGAR_MODE=live`. `jobs` rows: `stale_after = 14 days` (2 × weekly), `max_duration = 1 hour`.
- **Rationale**: 001 R-015's CronJob pattern, one per job, keeps `concurrencyPolicy: Forbid` and
  the advisory lock per job. "After the universe refresh" is met by the schedule gap; the
  fundamentals job also works correctly on whatever active set exists, so ordering is not a
  correctness dependency. `companyfacts` files reach ~10 MB of JSON for the largest filers, so
  the fundamentals job gets 768Mi and processes one company at a time.
- **Alternatives considered**: One CronJob running both jobs in sequence: a failure in the first
  would hide the second's status. Rejected.

## R-120: Fetch failures and partial runs (FR-019)

- **Decision**: A company whose fetch or parse fails (after retries) is skipped: its existing
  rows are untouched, it is counted in `records_rejected` and logged
  (`company_fetch_failed`, `cik`, `reason`). The run ends `FAILED` ("N of M companies could not be
  fetched") when the failure share > `fetch_failure_share` (0.05); otherwise `SUCCEEDED`.
  Each company is committed in its own transaction, so an interrupted run keeps what it finished
  and the next run continues (idempotent inserts, R-110).
- **Counts** (existing `job_runs` columns): universe: fetched = CIKs evaluated, written =
  companies added + changed + made inactive, rejected = fetch failures; fundamentals: fetched =
  companies loaded, written = fact rows inserted, rejected = fetch failures. A per-run detail
  (added / inactivated / restatements / gaps) goes to the `job_run_finished` log line.

## R-121: Worker dependencies

- **Decision**: Add `httpx` (async client) and `pyyaml` (rule files). Retries are written
  in-house (≈ 40 lines, fully tested; no `tenacity`). No `pytest-httpx`: the replay transport is
  the same code path in tests and local runs.
- **Rationale**: Constitution tech list already names httpx; keep dependencies minimal.

## R-122: Testing strategy per success criterion

| Criterion | Test |
|---|---|
| SC-001 universe size and sample | Worker integration test on fixtures: each fixture company lands in the expected status with the expected reason; live check after first deploy (quickstart §5) counts active companies (800–2,000) |
| SC-002 Phase 0 years | Golden test: for AAPL, KO, JNJ, V, JPM fixtures, years per fact ≥ the Phase 0 report's numbers |
| SC-003 values match filings | Golden tests on fixture values; live spot check of 50 values (quickstart §5) |
| SC-004 provenance, no zero gaps | Backend IT: every cell has concept + accession + filed date, gaps have reasons; frontend unit test: gap cells never render `0`; Playwright on the company page |
| SC-005 restatement as-of | Worker IT + backend IT on the restatement fixture with `asOf` before/after its filing date |
| SC-006 idempotent | Worker IT: run both jobs twice on the same fixtures; row counts and checksums unchanged |
| SC-007 duration and rate | Unit test of the token bucket (no more than 8 starts in any 1 s window); live run duration in quickstart §5 |
| SC-008 4 weeks scheduled | Operational observation (quickstart §6) |
| SC-009 page speed | Backend IT timing on a seeded 1,500-company dataset; Playwright timings on the homelab |
| SC-010 guide entries | Worker IT: every `fact-rules.yaml` key exists in `fact_definitions`; frontend test: every fact row links to an entry |
