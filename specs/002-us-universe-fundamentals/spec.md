# Feature Specification: US Universe and Fundamentals

**Feature Branch**: `002-us-universe-fundamentals`

**Created**: 2026-12-10

**Status**: Implemented (deployed 2026-12-18; 4-week watch until 2027-01-10)

**Input**: User description: "002 US universe and fundamentals. Build the US company universe and 10+ years of annual financial facts from SEC EDGAR (free, no key, User-Agent required, ≤10 req/s). Users see: (P1) a Companies list — NYSE/Nasdaq 10-K filers, public float ≥ ~US$2B (dei:EntityPublicFloat as size proxy until prices arrive in 003; liquidity filter deferred to 003), excluding funds/ETFs/SPACs (SIC 6770), foreign 20-F/40-F filers (Canada comes later), one company per CIK with share classes as listings, classified by SIC into scorecard model GENERAL/FINANCIAL/REIT and a cyclical flag; companies that drop out are marked inactive, never deleted. (P2) a Company page with annual facts per metric per fiscal year, each showing source XBRL tag, filing (accession, form) and filed date; restatements add rows (point-in-time, as-of view); missing/invalid values are flagged gaps with a reason, never zero. Metric set and meanings: docs/metrics.md; metric mapping is versioned worker config with ordered XBRL concept fallbacks (e.g. operating income → pre-tax income). (P3) the Data status page gains coverage: years covered per company and metric, gaps, stale data (no new 10-K ~15 months after fiscal year end), and the two new jobs (universe refresh, fundamentals refresh, weekly, idempotent). (P4) a Metrics guide page explaining each fact in plain language and what it feeds, linked from the company page facts table with hover text. The "not financial advice" notice is required from this feature. Development and tests use recorded EDGAR responses, never live calls."

**Source documents**: [docs/roadmap.md](../../docs/roadmap.md) (row 002),
[docs/approach.md](../../docs/approach.md) (Step 1 Choose the universe, Step 2 Data foundation,
Step 3.3 scorecards), [docs/architecture.md](../../docs/architecture.md) (§2 Data ownership,
§3 Identity, §4 Point-in-time storage, §7 Scheduling, §8 Universe, §9 Open questions),
[docs/metrics.md](../../docs/metrics.md) (the facts and their meanings),
[docs/strategy-improvements.md](../../docs/strategy-improvements.md) (§8 US first),
[docs/reports/edgar-coverage-2026-12-04.md](../../docs/reports/edgar-coverage-2026-12-04.md)
(Phase 0 coverage).

**Departures from the source documents** (deliberate):

- approach.md Step 1 filters by market capitalisation and average daily trading value. Both need
  prices, which arrive in 003. This feature filters by **public float** reported on the annual
  report's cover page, as a size proxy; the liquidity filter is added in 003.
- approach.md Step 1 lists US, Canada, Singapore and Hong Kong. This feature covers **US domestic
  filers only** (strategy-improvements §8, architecture §8 stage 1).
- architecture.md §7 refreshes fundamentals "weekly, plus after new filings". This feature
  refreshes **weekly only**; refreshing after each filing is deferred.

**Roadmap goal (002)**: "A companies list (US, filtered by size and liquidity, deduplicated) and a
company page with 10+ years of financial facts; a Metrics guide page explains each fact; the data
status page shows coverage, gaps and stale data."

## Clarifications

### Session 2026-12-10

- Q: Which facts count as "core" for the 10-years-of-history coverage measure? → A: A core set
  per scorecard type: General = the 11 Phase 0 facts; Financial = revenue, net income, total
  assets, equity, diluted shares, net interest income, provision for credit losses; REIT = the
  General set minus capex, plus real-estate depreciation. (Financial was split into Bank and
  Insurance on 2026-12-11; see below.)
- Q: Should the universe include companies that left the market before the first load? → A: No.
  The universe starts from today's listings; past members are out of scope and left to the
  Backtest feature. Companies that drop out after the first load are kept as inactive.
- Q: Which share class is a multi-class company's primary listing? → A: The class the SEC lists
  first for now; 003 replaces the rule with the class with the highest average daily trading
  value.

### Session 2026-12-11 (live EDGAR check)

- Q: The SEC tickers file also lists a company's preferred shares, notes and company-issued
  funds (e.g. JPMorgan's AMJB and VYLD, Alphabet's GOOGM/GOOGN), and EDGAR cannot tell them
  from share classes. Which tickers become listings in this feature? → A: Only one: the first
  NYSE/Nasdaq ticker the SEC lists for the company (after dropping preferred, warrant, unit and
  right suffixes). Further share classes (e.g. GOOG, BRK-A) are added in 003, where the price
  provider identifies each security's type.
- Q: Financial companies: one `FINANCIAL` scorecard type, or separate banks and insurers? → A:
  Separate. Scorecard types are `GENERAL`, `BANK` (SIC 6020–6036 and 6141 from universe-rules 1.1.0; was 6000–6199), `INSURANCE` (SIC 6300–6411)
  and `REIT`; brokers, exchanges and asset managers (SIC 6200–6299) are `GENERAL`, except a short,
  named list of bank holding companies with broker codes (e.g. Goldman Sachs, Morgan Stanley,
  Schwab) moved to `BANK` in the versioned classification table. Bank-only facts (net interest
  income, credit-loss provisions) are core for `BANK` only (finance review 2026-12-11).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Browse the US company universe (Priority: P1)

A signed-in user opens "Companies" from the navigation. They see the companies the system
follows: established US companies listed on NYSE or Nasdaq that file US annual reports, above
the size threshold, with funds, ETFs and blank-check companies left out. Each row shows the
company name, its ticker(s) and exchange, its sector, its scorecard type (General, Bank, Insurance
or REIT), a cyclical badge where it applies, its public float with the date it was measured, and how
many years of financial history are available. The user can search by name or ticker, filter by
exchange, scorecard type, cyclical flag and status, and sort. A company listed with several
share classes (for example Alphabet's GOOGL and GOOG) appears once, under its primary ticker;
further share classes are added in 003.

**Why this priority**: The universe is the list every later step works on (quality scoring,
opportunity scan, valuation). Without it nothing else in the pipeline has an input, and checking
it by eye is the first trust test of the data.

**Independent Test**: After the universe job has run against recorded responses, open
Companies and check that known large US companies (e.g. Apple, Coca-Cola, JPMorgan) are present
once each, that a known SPAC, a known fund and a known foreign (20-F/40-F) filer are absent, and
that a company below the size threshold is absent.

**Acceptance Scenarios**:

1. **Given** the universe job has completed, **When** a signed-in user opens Companies, **Then**
   they see a paginated list of active companies with name, tickers and exchange, sector,
   scorecard type, cyclical badge, public float with its as-of date, and years of history
   available, and a visible "not financial advice" notice.
2. **Given** the list, **When** the user searches for a ticker or part of a name, **Then** only
   matching companies are shown; searching a former ticker of a company still finds it.
3. **Given** the list, **When** the user filters by exchange, scorecard type, cyclical flag or
   status, or sorts by name or public float, **Then** the list updates accordingly and the
   choice is kept in the page address so it can be bookmarked.
4. **Given** a company with more than one listed share class, **When** it appears in the list,
   **Then** it appears once, under its primary ticker (the first the SEC lists for it), and its
   other tickers, preferred shares and company-issued notes or funds are not shown as listings.
5. **Given** a company that has dropped out of the universe, **When** the user views the default
   list, **Then** it is not shown; **When** the user filters for inactive companies, **Then** it
   is shown with the date and reason it became inactive.
6. **Given** the universe job has never completed, **When** the user opens Companies, **Then**
   they see a clear "no companies loaded yet" state pointing to the Data status page, not an
   empty table that looks like a real result.

---

### User Story 2 - Read a company's financial history with its sources (Priority: P1)

From the list, the user opens a company page. A header shows the company's name, tickers and
exchange, sector, scorecard type, cyclical badge, status, fiscal year end and public float. Below
it, a facts table shows each financial fact (revenue, operating income, cash, debt, shares and
the rest of the set in docs/metrics.md) for every fiscal year available, grouped as income
statement, balance sheet, cash flow and shares. Every value can be traced: the user can see
which reported line it came from, which filing (form and accession number) and the date that
filing was made, and open the filing at the SEC. Where a value is missing or failed a check, the
cell says so and why. Where a value was later restated, the table shows the latest value and
marks that it changed. The user can choose an "as known on" date to see the table exactly as it
would have looked on that date, using only filings made by then.

**Why this priority**: This is the foundation's quality check. The scores in 004 are only
trustworthy if the user can see, number by number, what was loaded and from where, and the
point-in-time view is what later prevents look-ahead bias.

**Independent Test**: With recorded responses for the Phase 0 US companies loaded, open Apple's
page and compare 10 values across years against the filings they cite; open Johnson & Johnson
and confirm operating income shows the documented fallback; open JPMorgan and confirm missing
lines show as gaps with reasons, not zeros.

**Acceptance Scenarios**:

1. **Given** a company with loaded facts, **When** the user opens its page, **Then** they see the
   header and a facts table of fiscal years by fact, grouped by statement, with the most recent
   year first, amounts with their currency or unit, and a visible "not financial advice" notice.
2. **Given** a value in the table, **When** the user inspects it, **Then** they see the reported
   line it came from, the filing's form and accession number, the filing date and the period it
   covers, with a link to the filing at the SEC.
3. **Given** a fact that came from a fallback line (for example operating income taken from
   pre-tax income), **When** the user views it, **Then** it is visibly marked as a fallback and
   names the line used.
4. **Given** a fact that is missing or failed validation for a year, **When** the user views
   that cell, **Then** it shows a gap marker with its reason (not reported, no matching line, or
   failed check with which check), never a zero or an empty cell that looks like zero.
5. **Given** a value that a later filing restated, **When** the user views the current table,
   **Then** it shows the restated value, marked as restated, and the user can see the earlier
   value and the filing that changed it.
6. **Given** an "as known on" date chosen by the user, **When** the table reloads, **Then** every
   value is the latest one filed on or before that date, and years not yet reported by then are
   not shown.
7. **Given** an inactive company, **When** the user opens its page, **Then** its history is still
   shown, with a banner saying since when and why it is inactive and that its data is no longer
   refreshed.
8. **Given** an address for a company that does not exist, **When** the user opens it, **Then**
   they see a friendly not-found page.

---

### User Story 3 - See data coverage, gaps and staleness (Priority: P2)

The user opens the Data status page (from 001). Next to the heartbeat job it now lists the
universe refresh and the fundamentals refresh jobs with their last runs and counts (companies
checked, added, made inactive; facts added, restatements, gaps). A new coverage section shows,
for the whole universe, how many companies have at least 10 years of history, which facts are
most often missing, and which companies have stale data (no new annual report within about 15
months of their last fiscal year end). The user can drill into a list of companies with short
history, gaps or stale data and open each company's page.

**Why this priority**: Gaps and stale data are expected (Phase 0 found several). The user needs
to see them in one place to decide whether to trust a score later, but the universe and the
company page are useful without it.

**Independent Test**: After both jobs have run against recorded responses that include a company
with a missing fact, a company with under 10 years and a company whose latest annual report is
overdue, open Data status and confirm each is listed under the right heading with a link to its
company page.

**Acceptance Scenarios**:

1. **Given** both new jobs have run, **When** the user opens Data status, **Then** each job shows
   its latest run, outcome, counts and last success in the same form as the heartbeat job, and is
   flagged stale if it has not succeeded within its threshold.
2. **Given** loaded facts, **When** the coverage section loads, **Then** it shows the number of
   active companies, how many have 10 or more fiscal years of history for every core fact of
   their scorecard type (FR-021a), the
   number of gaps per fact, and the number of companies with stale data.
3. **Given** a company whose latest annual report is more than 15 months past its last fiscal
   year end, **When** the coverage section loads, **Then** that company is listed as stale with
   its last fiscal year end and last filing date.
4. **Given** the coverage lists, **When** the user selects a company, **Then** its company page
   opens.
5. **Given** no fundamentals have been loaded yet, **When** the page loads, **Then** the coverage
   section shows "no data loaded yet", not zeros.

---

### User Story 4 - Understand what each fact means (Priority: P3)

The user opens "Metrics guide" from the navigation, or clicks a fact's name in a company's facts
table. The guide explains each fact in plain language: what it is, and what it feeds later in the
pipeline (for example "Interest expense — what the company pays on its debt; used for interest
coverage, a balance-sheet safety check"). Hovering over a fact's name in the facts table shows
its one-line meaning.

**Why this priority**: The facts are useful without explanation for a user who already knows
accounting; the guide makes them understandable for everyone else, and later features add their
computed measures to the same guide.

**Independent Test**: Open Metrics guide and confirm every fact shown on a company page has an
entry with a meaning and a "feeds" note; click a fact name on a company page and confirm the
guide opens at that entry; hover over a fact name and confirm the one-line meaning appears.

**Acceptance Scenarios**:

1. **Given** a signed-in user, **When** they open Metrics guide, **Then** they see every fact in
   the set, grouped as in docs/metrics.md, each with its name, plain-language meaning, what it
   feeds and which scorecards use it.
2. **Given** a company's facts table, **When** the user clicks a fact's name, **Then** the guide
   opens at that fact's entry.
3. **Given** a company's facts table, **When** the user hovers over or focuses a fact's name,
   **Then** its one-line meaning is shown, reachable by keyboard as well as mouse.
4. **Given** a fact in the facts table, **When** the guide is checked, **Then** the fact has an
   entry: no fact is shown on a company page without one.

---

### Edge Cases

- **Company tags a fact differently over time** (e.g. revenue relabelled after 2018): the mapping
  tries its ordered list of reported lines per fact, so one continuous series is shown, and each
  value names the line it came from.
- **Company never reports a fact** (e.g. banks have no cost of revenue): the cell is a gap with
  reason "not reported", and coverage does not count it against the company when the fact does
  not apply to its scorecard type.
- **Value fails a check** (e.g. negative total assets, negative share count, wrong unit): stored
  as a gap with reason "failed check" and the check's name; the raw reported value is kept for
  inspection, not shown as the fact.
- **Two filings report different values for the same year** (amendment or restatement): both are
  kept; the current view shows the latest filed, the "as known on" view the latest filed by that
  date.
- **Stock split or reverse split**: a later annual report restates earlier years' share counts
  on the new basis. Such a change (a clean split ratio such as ×2, ×4, ×7 or ÷10 on a share fact)
  is labelled as a split adjustment, not as a restatement. Share facts are shown as filed; older
  years not covered by the later report stay on the old basis in this feature. Putting the whole
  series on one basis needs split history from the price provider (003).
- **52/53-week or non-calendar fiscal years**: each fact is attached to the company's fiscal year
  as the company reports it, with the period's actual start and end dates shown.
- **Fiscal year end changes**: the transition period is shown as its own period with its dates,
  not merged into a full year.
- **Ticker change or reuse**: the company keeps its identity; the listing's ticker updates and the
  former ticker is kept in its history. A ticker later reused by another company does not merge
  the two.
- **Company acquired, delisted or stops filing**: marked inactive with the date and reason; its
  history is kept.
- **Company's float falls after a crash**: it stays active while its float is at or above the
  retain threshold, and for one annual report below it, shown with a "below size threshold
  (kept)" note; only a second consecutive report below the retain threshold makes it inactive.
  If it later meets the admission threshold again it becomes active again with its history and
  identity unchanged.
- **Public float missing from the latest annual report**: the company is not admitted; an
  already-active company keeps its status and is listed in coverage as "size unknown".
- **Facts reported in a currency other than USD**: stored and shown in the reported currency
  with its code; never converted in this feature. A fact reported in two currencies for the same
  period is a gap (failed check). Public float is read in USD only (the size threshold is in
  USD), so a company that reports its float only in another currency counts as having no float.
- **SEC service slow, erroring or rate-limiting**: the job slows down and retries; companies not
  fetched in this run keep their previous data, the run records how many failed, and the run is
  marked failed if more than a set share of companies could not be fetched.
- **Job interrupted mid-run**: re-running it completes the work without duplicating any company,
  listing or fact.
- **Very large company list or very long history**: the list is paginated; the facts table stays
  readable (sticky fact names, horizontally scrollable years).

## Requirements *(mandatory)*

### Functional Requirements

**Universe**

- **FR-001**: The system MUST maintain a universe of companies built from SEC EDGAR, refreshed by
  a scheduled job, containing companies that meet all of: at least one listing on NYSE or Nasdaq;
  files annual reports on the US domestic form (10-K); public float on its latest annual report's
  cover page at or above the size threshold (default US$2 billion, configurable) to be admitted.
  An admitted company stays in the universe while its float is at or above a lower retain
  threshold (default US$1 billion), or has been below it in fewer than a set number of
  consecutive annual reports (default 2), so a company is not dropped by one crash-depressed float.
- **FR-002**: The universe MUST exclude blank-check companies (SPACs), investment funds, ETFs and
  trusts that are not operating companies, and foreign private issuers filing annual reports on
  20-F or 40-F. The exclusion rules MUST be named, versioned configuration.
- **FR-003**: Each company MUST be held once, identified by its SEC CIK; its listings (exchange as
  ISO 10383 MIC, ticker, currency) are held separately, with exactly one listing marked primary.
  In this feature each company has exactly one listing, its primary: the first NYSE/Nasdaq ticker
  the SEC lists for the company after excluding preferred, warrant, unit and right tickers. The
  rule MUST be named, versioned configuration so that 003 can add further share classes and
  replace the primary rule with "highest average daily trading value".
- **FR-004**: Tickers MUST be treated as attributes of a listing, not identifiers: a ticker change
  updates the listing and keeps the former ticker with the dates it was used.
- **FR-005**: Each company MUST be classified from its SEC industry code into a scorecard type
  (`GENERAL`, `BANK`, `INSURANCE`, `REIT`) and a cyclical flag, using a named, versioned
  classification table (SIC ranges plus a named list of CIK exceptions); the company page MUST show the industry code and description the classification used.
- **FR-006**: A company that no longer meets the universe rules MUST be marked inactive with the
  date and reason (below size threshold under the retain rule of FR-001, no longer listed, no
  longer files, excluded type), and
  MUST never be deleted. A company that meets the rules again MUST become active again with the
  same identity.
- **FR-007**: Users MUST be able to list companies with pagination, search by name, current or
  former ticker, filter by exchange, scorecard type, cyclical flag and status (default: active),
  and sort by name or public float.

**Financial facts**

- **FR-008**: The system MUST load annual financial facts from each active company's annual
  reports (10-K and amendments) for every fiscal year available, for each fact listed in
  docs/metrics.md (income statement, balance sheet, cash flow, shares and cover-page facts, and
  the bank and REIT extras).
- **FR-009**: Each fact MUST be mapped from reported lines through a named, versioned mapping:
  for each fact an ordered list of reported lines with documented fallbacks (e.g. operating
  income falls back to pre-tax income). The mapping version MUST be recorded with each load.
- **FR-010**: Every stored fact MUST record: company, fact, fiscal year, period start and end,
  value as an exact decimal, unit and currency, the reported line it came from and whether it was
  a fallback, the filing (form, accession number), the filing date, and when it was retrieved.
- **FR-011**: Restatements and amendments MUST add new values, never overwrite earlier ones. The
  system MUST be able to answer "what was known on date D" for any company and date, as the
  latest value per fact and period filed on or before D.
- **FR-012**: Values that are missing, have no matching reported line, or fail a validation check
  MUST be stored as gaps with a reason (`NOT_REPORTED`, `NO_MAPPED_LINE`, `FAILED_CHECK` with the
  check's name), and MUST never be stored or shown as zero. Validation checks MUST be named,
  versioned configuration.
- **FR-013**: Users MUST be able to open a company page showing its header details and a facts
  table by fiscal year, grouped by statement, with each value's provenance (reported line,
  fallback marker, form, accession number, filing date, period) and a link to the filing at the
  SEC.
- **FR-014**: The facts table MUST mark restated values and let the user see each earlier value
  with the filing that replaced it.
- **FR-015**: Users MUST be able to choose an "as known on" date on the company page and see the
  facts table using only filings made on or before that date.
- **FR-016**: The system MUST NOT compute or show ratios, scores, valuations or rankings in this
  feature; only the reported facts and coverage counts.

**Data jobs and coverage**

- **FR-017**: The worker MUST run two new scheduled jobs: a universe refresh and a fundamentals
  refresh (after the universe refresh), each weekly by default, each recorded as job runs with
  counts in the same way as the heartbeat job (001), including the configuration versions
  (exclusion rules, classification, mapping, checks) used.
- **FR-018**: Both jobs MUST be idempotent: re-running with unchanged source data MUST add no
  companies, listings, facts or gaps and change no existing values.
- **FR-019**: A failure to fetch one company MUST NOT stop the run or remove that company's
  existing data; the run MUST record the companies that failed, and MUST end as failed if more
  than a configurable share (default 5%) failed.
- **FR-020**: The Data status page MUST show both new jobs with their latest run, counts, last
  success and staleness, with staleness thresholds defined per job.
- **FR-021**: The Data status page MUST show coverage: active company count; companies with at
  least 10 fiscal years of every core fact for its scorecard type; gaps per fact (excluding facts
  that do not apply to a company's scorecard type); companies with stale fundamentals (no new
  annual report within 15 months of the last fiscal year end, configurable); companies whose size
  is unknown. Each list MUST link to the company pages.
- **FR-021a**: The core facts MUST be defined per scorecard type, as named, versioned
  configuration:
  - `GENERAL`: revenue, operating income, pre-tax income, net income, operating cash flow, capex,
    total assets, equity, long-term debt, cash, diluted shares (the Phase 0 set);
  - `BANK`: revenue, net income, total assets, equity, diluted shares, net interest income,
    provision for credit losses;
  - `INSURANCE`: revenue, net income, total assets, equity, diluted shares (insurance-specific
    lines such as premiums and losses come with the insurance scorecard in 004);
  - `REIT`: the `GENERAL` set without capex, plus real-estate depreciation.

**Metrics guide**

- **FR-022**: Users MUST be able to open a Metrics guide page listing every fact in the set, with
  its name, plain-language meaning, what it feeds and which scorecards use it, as documented in
  docs/metrics.md.
- **FR-023**: Each fact name in a company's facts table MUST link to its guide entry and show its
  one-line meaning on hover and on keyboard focus. Every fact shown MUST have a guide entry.

**Data provider use**

- **FR-024**: Calls to SEC EDGAR MUST identify the app with a contact User-Agent supplied as a
  secret, MUST stay within the SEC's fair-access rate (no more than 10 requests per second), and
  MUST back off and retry on throttling or server errors.
- **FR-025**: Development and automated tests MUST use recorded EDGAR responses and MUST NOT call
  EDGAR.

**General**

- **FR-026**: The Companies list and company pages MUST show a visible "not financial advice"
  notice.
- **FR-027**: All new pages MUST be protected like the 001 pages (sign-in required, not indexed),
  and the navigation MUST add Companies and Metrics guide.
- **FR-028**: Universe and facts data is shared system data: any signed-in user MAY read it; no
  user MAY change it.

### Key Entities

- **Company**: an issuer followed by the system. Internal identifier, SEC CIK, name, country
  (US), reporting standard (US GAAP), SEC industry code and description, scorecard type, cyclical
  flag, fiscal year end, latest public float with its as-of date, status (active / inactive) with
  date and reason, first and last seen in the universe.
- **Listing**: one listed share class of a Company (one per company in this feature). Internal
  identifier, exchange (ISO 10383 MIC), ticker, currency, primary flag, ticker history with dates.
- **Filing**: an annual report or amendment. Accession number, company, form, period end, filing
  date.
- **Financial fact**: one value of one fact for one company and fiscal period, from one filing.
  Fact key, fiscal year, period start and end, exact value, unit and currency, reported line,
  fallback marker, filing, retrieved time. Never overwritten.
- **Fact gap**: a fact expected for a company and fiscal year that has no usable value. Fact key,
  fiscal year, reason, failed check name and raw value where applicable, filing where applicable.
- **Fact definition**: an entry of the Metrics guide. Key, name, statement group, one-line
  meaning, full explanation, what it feeds, applicable scorecard types.
- **Configuration versions**: the exclusion rules, industry classification, fact mapping and
  validation checks, each with a version recorded on every job run that used them.
- **Job / Job run** (from 001): gains the universe refresh and fundamentals refresh jobs, and
  their runs record the configuration versions used.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After the first full load, the universe holds between 800 and 2,000 active US
  companies, and a hand-checked sample of 30 (20 expected members, 10 expected exclusions: SPACs,
  funds, foreign filers, small companies) is classified correctly in 100% of cases.
- **SC-002**: For the Phase 0 US companies (Apple, Coca-Cola, Johnson & Johnson, Visa,
  JPMorgan), every fact covered in the Phase 0 report has at least as many fiscal years as that
  report shows.
- **SC-003**: 50 randomly chosen displayed values match the filings they cite in 100% of cases.
- **SC-004**: 100% of displayed values show their provenance, and 0 missing or failed values are
  shown as zero.
- **SC-005**: For a company with a known restatement, the "as known on" view before the
  restatement's filing date shows the original value and the view after it shows the restated
  value.
- **SC-006**: Re-running both jobs with unchanged source data changes 0 stored records.
- **SC-007**: A full weekly refresh of the universe and fundamentals completes within 1 hour, and
  never exceeds the SEC's 10 requests per second.
- **SC-008**: Over 4 consecutive weeks after deployment, both jobs run on every scheduled
  occasion without human action, and their results appear on the Data status page within 1
  minute of finishing.
- **SC-009**: On the home network, the Companies list and a company page each appear in under 2
  seconds, and a search returns results in under 1 second.
- **SC-010**: Every fact shown on any company page has a Metrics guide entry (0 missing entries).

## Assumptions

- **Size threshold**: US$2 billion public float, configurable. Public float is measured once a
  year on the annual report's cover page, so it lags; 003 adds market capitalisation from prices
  and the liquidity filter, which may tighten the universe.
- **US scope**: "US company" means a domestic SEC filer (10-K) listed on NYSE or Nasdaq. US-listed
  foreign companies (20-F, 40-F filers, including the Canadian companies) are out of scope until
  the Canada feature. Companies that switch to the 10-K form are admitted like any other.
- **Survivorship**: the universe starts from the companies listed at the first load. Companies
  delisted, acquired or bankrupt before then are not loaded; a point-in-time historical universe
  is left to the post-MVP Backtest feature (roadmap). From the first load on, every company that
  leaves is kept as inactive, so survivors are not the only record going forward.
- **Unprofitable or early-stage companies** are not excluded here; quality scoring (004) decides
  how to treat them.
- **Annual facts only**: quarterly facts, trailing-twelve-month values, insider trades (008) and
  8-K events are out of scope. Quarterly facts and TTM values are planned for 006
  (docs/roadmap.md "Planned data extensions"); the schema's period kind is extended then.
- **History depth**: all annual history available in EDGAR's structured data (typically from
  about 2009); the 10-year expectation is a coverage measure, not a cutoff.
- **Primary listing rule**: the primary (and in this feature only) listing is the first
  NYSE/Nasdaq ticker the SEC lists for the company, until 003 adds further share classes and
  switches the rule to the most-traded class. Users cannot change it.
- **Overrides**: there is no way in this feature to override a company's classification, exclusion
  or a mapped value by hand outside the versioned configuration; wrong results are fixed by
  changing that configuration (including its named list of classification exceptions by CIK).
- **Schedule**: both jobs weekly (time set in deployment configuration), staleness 2 × schedule
  interval as in 001; refreshing after each new filing is deferred.
- **Cost**: SEC EDGAR is free and needs no account or key; the only requirement is a contact
  User-Agent (supplied as a secret) and the 10 requests per second fair-access limit.
- **Metrics guide content** comes from docs/metrics.md; later features add their computed measures
  to the same guide.
- **Access**: unchanged from 001: the operator is the only user, the app is private-network only,
  and any signed-in user may view shared market data.
- **Currency**: facts are shown in their reported currency (USD for nearly all US filers); no
  conversion in this feature (003).
