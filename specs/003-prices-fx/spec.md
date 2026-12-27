# Feature Specification: Prices and FX

**Feature Branch**: `003-prices-fx`

**Created**: 2026-12-18

**Status**: Draft

**Input**: User description: "based on roadmap row 003 (Prices and FX) in docs/roadmap.md, walk me through it". Roadmap row 003: "Price history and drawdown from the 52-week high on each company page; amounts shown in your base currency. Also from 002: the liquidity filter, split-adjusted share series, per-class diluted shares from the full XBRL filings (Visa, Berkshire), other share classes as listings, and the most-traded class as primary."

**Source documents**: [docs/roadmap.md](../../docs/roadmap.md) (row 003, "Planned data
extensions", "Before starting 003"), [docs/approach.md](../../docs/approach.md) (Step 1 Choose the
universe, Step 2 Data foundation, Step 5.1 How far has it fallen?),
[docs/architecture.md](../../docs/architecture.md) (§3 Identity, §4 Point-in-time storage,
§6 Currencies, §7 Scheduling, §9 Open questions), [docs/metrics.md](../../docs/metrics.md) (§4
Shares: `diluted_shares`, `shares_outstanding`, `public_float`),
[specs/002-us-universe-fundamentals/spec.md](../002-us-universe-fundamentals/spec.md) (items
deferred to 003), [specs/002-us-universe-fundamentals/validation.md](../002-us-universe-fundamentals/validation.md)
(Visa and Berkshire diluted shares still open).

**Departures from the source documents** (deliberate):

- approach.md Step 5.1 *flags* declines of 20–25%. This feature only **measures and shows**
  drawdown; flagging candidates is the opportunity scan (006). Drawdown is presented as where to
  look, not as a sign of value: a stock far below a bubble peak can still be expensive.
- architecture.md §6 converts amounts for display "into the user's base currency". All companies
  in the universe report and trade in USD, so conversion only has an effect when the user picks
  CAD; amounts are always also shown in their native currency (Principle III: a company is
  compared with its own history in its own currency).

## Clarifications

### Session 2026-12-18

- Q: Where are amounts in the base currency shown? → A: In the company page header and the
  Companies list columns only (latest price, market capitalisation, typical daily traded value).
  The financial facts table stays in its reported currency.
- Q: What is the liquidity threshold? → A: US$10 million typical (median) daily traded value of the
  company's most-traded listing over the measurement window (configurable).
- Q: How are companies admitted and dropped once market capitalisation is available? → A: Admit at
  a market capitalisation of US$2 billion or more; drop only after market capitalisation has
  stayed below US$1 billion on every weekly universe refresh for 12 consecutive months. Both
  thresholds and the period are configurable.

### Session 2026-12-18 (clarify)

- Q: When is a company already in the universe dropped for low liquidity? → A: The US$10 million
  threshold applies to admission. An active company is dropped only after it has been below
  the threshold on every weekly refresh for 3 months, and is shown as "below liquidity threshold
  (kept)" until then.
- Q: Where are companies shown that the new size or liquidity rules never admitted? → A: Only in a
  per-run review list on Data status (company, rule, measured value vs threshold). The Companies
  list holds only companies that were admitted at some point; dropped ones appear under the
  "inactive" filter with their reason, as in 002. There is no "excluded" status.
- Q: What happens when the provider corrects a past price bar? → A: The corrected bar is stored
  next to the original with its received time; charts and new measures use the latest value;
  measures already stored for past dates are not recalculated; the correction is listed on
  Data status. (Analysis 2026-12-18: "stored next to the original" means every replaced version
  is kept with its received time; the current version is the latest, FR-006.)
- Q: Does the company page's "as known on" date also apply to the price section? → A: Yes, by
  trading date. The chart ends at that date; close, 52-week high, drawdown and market
  capitalisation are shown as of that day, using bars up to that trading date and splits
  effective by then. Price history was mostly downloaded later than the dates it covers, so
  "known on" means trading date for prices, and the page says so.

### Session 2026-12-18 (review against a Buffett-style approach)

- Drawdown is a pointer to where to look, not a sign of value: it carries a note saying so and is
  never the default sort of the Companies list.
- Enterprise value (market capitalisation + total debt − cash) is shown beside market
  capitalisation, because buying a business means taking on its debt and getting its cash; not
  shown for banks and insurers, where debt and cash are part of operations.
- The large-company and liquidity filters are a deliberate trade-off (data quality over the
  neglected small companies where mispricing is greatest) and are recorded as such in Assumptions.

### Session 2026-12-26 (first homelab runs)

- Q: How should an unlisted common class with no stated conversion rate count in market
  capitalisation? → A: At the listed class's close, one for one, by default, and the value is
  marked "includes unlisted classes at the listed price" with the classes named. A
  company-specific conversion rule still wins, and a per-company exclusion leaves the class out
  (partial) where one-for-one is known to be wrong. Found after the first runs: about 140
  multi-class companies (Airbnb, Hershey, Expedia) were partial, mostly with founder or
  supervoting classes that convert one for one.

**Roadmap goal (003)**: "Price history and drawdown from the 52-week high on each company page;
amounts shown in your base currency." Plus the items 002 deferred to this feature.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See a company's price history and how far it has fallen (Priority: P1)

A signed-in user opens a company page. Next to the financial facts from 002 they now see a
price section: the latest closing price with its date, a chart of daily closing prices with
ranges to choose from (1 year, 5 years, 10 years, all), the 52-week high with the date it was
reached, and the **drawdown**: how far the latest close is below that high, as a percentage. The
chart has no cliffs at stock splits: earlier prices are put on today's share basis, and the
page says so. Next to the drawdown a short note says that a fall in price says nothing about
value on its own; value comes with the valuation feature (007). The header also shows market
capitalisation and **enterprise value** (market capitalisation plus debt minus cash): the price
of the whole business, since a buyer takes on its debt and gets its cash. The Companies list
gains the latest price, drawdown, market capitalisation and enterprise value as columns. It can
be sorted by drawdown to see which followed companies have fallen most, but that is never the
default order.

**Why this priority**: Drawdown is the first question of the daily opportunity scan (approach
Step 5.1) and every later price-based measure (cheapness vs own history in 006, valuation in 007)
needs a trustworthy price history. It is also the first time the app shows a number that moves
every day.

**Independent Test**: With recorded price responses loaded for a sample of companies, open
Apple's page and check that the chart runs smoothly across its 2020 4-for-1 split, that the
52-week high and its date match the recorded series, and that the drawdown equals
(latest close ÷ 52-week high − 1) computed by hand. Sort the Companies list by drawdown and
check the order.

**Acceptance Scenarios**:

1. **Given** the price job has loaded a company's primary listing, **When** the user opens the
   company page, **Then** they see the latest close with its trading date and currency, the
   52-week high with its date, the drawdown as a percentage with the formula on hover and the
   note "a fall in price says nothing about value on its own", market capitalisation and
   enterprise value with their inputs on hover, a daily price chart with selectable ranges, and
   the source of the prices with when they were last retrieved.
2. **Given** a company that split its shares, **When** the user views its chart across the
   split date, **Then** the earlier prices are shown on the current share basis with no step at
   the split, and the split (date and ratio) is marked on the chart; the as-traded prices can be
   seen by switching the chart to "as traded".
3. **Given** the Companies list, **When** the user opens it without choosing a sort, **Then** it
   is ordered by name as in 002, not by drawdown; **When** the user sorts by drawdown, market
   capitalisation or enterprise value, **Then** the list is ordered accordingly, companies
   without the value are listed last and marked, and the sort is kept in the page address.
4. **Given** a listing traded for less than 52 weeks, **When** its page is shown, **Then** the
   high is the highest close since listing and is labelled "since listing (N weeks)", not
   "52-week".
5. **Given** a listing whose latest price is older than the staleness threshold, **When** its
   page or row is shown, **Then** the price, drawdown and market capitalisation are marked stale
   with the date of the last price, never shown as current.
6. **Given** a company page, **When** it shows the price section, **Then** the "not financial
   advice" notice is visible.
7. **Given** the user sets "as known on" to a past date (e.g. 2020-03-23), **When** the price
   section is shown, **Then** the chart ends at that date, the close, 52-week high, drawdown,
   market capitalisation and enterprise value are as of that trading day, prices are on the share basis of that date,
   and a note says the prices are by trading date and may include later provider corrections.

---

### User Story 2 - Universe sized and filtered by the market, with all share classes (Priority: P1)

The universe now uses prices. Each company shows its market capitalisation (every class of
common shares counted) and the typical daily traded value of its listings. Companies that trade
too thinly to buy and sell without moving the price are left out, with the reason shown. A
company with several classes of common shares (Alphabet's GOOGL and GOOG, Berkshire's BRK-A and
BRK-B) now shows each class as a listing, and the primary listing, used for price analysis, is
the class with the highest typical daily traded value.

**Why this priority**: approach Step 1 defines the universe by market size and liquidity; 002
used public float as a once-a-year stand-in. Every later step works on this list, so it should
rest on market data, and a multi-class company's drawdown must be measured on the class people
actually trade.

**Independent Test**: After the universe and price jobs have run on recorded responses, check
that Alphabet, Berkshire, Fox and News Corp each show both of their listed common classes with
the most-traded one marked primary; that preferred shares, notes and company-issued funds (e.g.
JPMorgan's AMJB) are still not listings; and that a recorded thinly traded company above the size
threshold is not in Companies and appears in the universe run's review list on Data status with
the reason "below liquidity threshold".

**Acceptance Scenarios**:

1. **Given** the universe job has run with price data, **When** the user opens Companies,
   **Then** each company shows its market capitalisation with the date it was measured and its
   typical daily traded value, and the size filter in use is stated on the page.
2. **Given** a company with more than one listed class of common shares, **When** the user opens
   its page, **Then** every class is listed with its ticker, exchange, latest price and average
   daily traded value, and the primary one is marked with the reason ("most traded over the last
   N trading days").
3. **Given** a company whose primary class changes, **When** the user views its page, **Then**
   the change and its date are shown, and the drawdown and chart use the new primary listing.
4. **Given** a universe run that turned companies away or dropped them, **When** the user opens
   that run's review list on Data status, **Then** each company is shown with the rule, the
   measured value and the threshold; dropped companies also appear under Companies' "inactive"
   filter with the reason, while never-admitted companies do not appear in Companies.
5. **Given** no price data is available at all (for example, the price provider key is
   missing), **When** the universe job runs, **Then** it keeps 002's public-float size rule,
   applies no liquidity filter, and the Companies page says that market data is unavailable.

---

### User Story 3 - Share counts and per-share history on one basis (Priority: P2)

On the company page, share counts (diluted shares, shares outstanding) are now shown on today's
share basis for every year, so a 10-year share count trend is meaningful across splits. Each
adjusted value says which splits were applied, and the as-filed value is still one click away.
The "as known on" view applies only splits that had happened by the chosen date. Companies whose
diluted share count was missing in 002 because they report it only per class (Visa) or report
only basic figures in some years (Berkshire) now have it, taken from the full annual filings.

**Why this priority**: Share count trend (buybacks vs dilution) and every per-share value in 004,
006 and 007 are wrong across a split unless the series is on one basis. It matters before quality
scoring starts, but nothing the user sees in this feature's P1 stories depends on it.

**Independent Test**: Open NVIDIA's page (10-for-1 split, June 2024) and check that diluted
shares for fiscal 2015–2024 sit on one basis with no ×10 step; set "as known on" to 2024-01-01 and
check the older basis returns. Open Visa and check at least 10 fiscal years of diluted shares,
each marked as derived from the per-class figures with the filing cited.

**Acceptance Scenarios**:

1. **Given** a company that split after some fiscal years were filed, **When** the user views
   share facts, **Then** every year is on the current basis, each adjusted value is marked
   "split-adjusted" with the split(s) applied, and the as-filed value and filing remain visible.
2. **Given** the "as known on" date is before a split, **When** the user views share facts,
   **Then** values are on the basis that applied on that date.
3. **Given** Visa (diluted EPS reported only per class), **When** the user views diluted shares,
   **Then** at least 10 fiscal years are shown, expressed in class A equivalents, each marked as
   derived from the per-class figures of the cited filing.
4. **Given** Berkshire Hathaway for fiscal 2009–2013, **When** the user views diluted shares,
   **Then** the values come from the full filings in class A equivalents instead of the
   basic-shares fallback, marked with their source.

---

### User Story 4 - Amounts in my base currency (Priority: P2)

The user chooses their base currency (USD or CAD) in their settings. Where it differs from an
amount's native currency, the company page header and the Companies list columns (latest price,
market capitalisation, typical daily traded value) show the converted amount next to the native
one, stating the exchange rate, its source and its date. The financial facts table, drawdown,
the chart and other history stay in the native currency, because a company is compared with its
own history.

**Why this priority**: The user thinks in their own currency, and later features (journal,
benchmark) measure returns in it. In the US-only MVP everything is in USD, so this only changes
what a CAD user sees.

**Independent Test**: Set base currency to CAD, open Apple's page and check that each converted
amount equals the native amount × the stated USD→CAD rate for the stated date, and that drawdown,
the chart and the facts table are unchanged. Set it back to USD and check no conversion is shown.

**Acceptance Scenarios**:

1. **Given** a signed-in user, **When** they open their settings, **Then** they can choose USD or
   CAD as base currency, and the choice persists across sessions.
2. **Given** base currency CAD, **When** the company page header or the Companies list shows a
   USD price, market capitalisation or traded value, **Then** the CAD amount is shown next to it
   with the rate, source (ECB reference rate) and rate date.
3. **Given** a converted amount, **When** it is shown, **Then** the rate used is the one for the
   amount's own date (the price date), or the latest earlier rate, and that date is shown; the
   financial facts table shows no converted amounts.
4. **Given** base currency equals the amount's currency, **When** it is shown, **Then** no
   conversion or rate is shown.
5. **Given** no exchange rate on or within the staleness threshold before the needed date, **When**
   the amount is shown, **Then** the converted amount is shown as unavailable with the reason,
   never computed from a guessed rate.

---

### User Story 5 - See price and FX data health (Priority: P3)

The Data status page lists the new jobs (daily prices, daily FX) with their last runs, and a
price coverage section: how many listings have prices, how many years of history, which listings
have gaps or stale prices, which prices failed a check, and when FX rates were last updated.

**Why this priority**: As with 002, gaps and stale data are expected and must be visible
(Principle III), but the user can already work with the data without this page.

**Independent Test**: Load recorded responses in which one listing has no bars for two weeks and
one bar fails a check; open Data status and confirm each is listed with a link to its company.

**Acceptance Scenarios**:

1. **Given** the daily price and FX jobs have run, **When** the user opens Data status, **Then**
   each job shows its last run, outcome and counts (listings updated, bars loaded, bars rejected,
   rates loaded), and is flagged stale if it has not succeeded within its threshold.
2. **Given** listings without a recent price, **When** the coverage section loads, **Then** they
   are listed as stale with the date of their last price.
3. **Given** a bar that failed a check, **When** the coverage section loads, **Then** it is listed
   with the check's name and the raw values, and it is not used in any chart or measure.

---

### Edge Cases

- **Stock split or reverse split**: prices before the split are put on the current basis for
  charts and measures; as-traded prices are kept. A split is applied from its effective date
  only, so a past view never uses a split that had not yet happened.
- **Split on the price provider but not yet in share facts, or the reverse**: shown as a
  mismatch on Data status; the split list from the price provider is the one applied.
- **Spin-offs and special dividends**: they drop the price without the company losing value.
  Prices are not adjusted for them in this feature, and they are not marked on the chart (the
  price provider does not report spin-offs); the drop shows in drawdown. This is a known limit,
  stated in the Metrics guide's drawdown entry (see Assumptions).
- **Suspicious bar** (e.g. a close more than 50% away from the previous close with no split,
  zero or negative price, high below low): stored as a failed check, excluded from charts and
  measures, listed on Data status.
- **Missing days**: weekends and exchange holidays are not gaps. A trading day with no bar for a
  listing that traded before and after is a gap and is shown as one, not filled.
- **Trading halt or delisting**: the last price stays with its date and is marked stale. A
  listing missing from both the price provider's security list and the SEC tickers file on a
  weekly universe run is marked delisted, with its last trading date (its last bar), and its
  prices stop loading; its history is kept. A halt alone never delists a listing.
- **Ticker change**: the price history continues on the same listing; the former ticker is kept
  in its history (as in 002). Prices are fetched under the new ticker from the same weekly run;
  until the price provider lists the new ticker, the old one is used and a coverage issue is
  shown.
- **Recently listed company** (fewer than 52 weeks of prices): the high is the highest close since
  listing, labelled as such.
- **Primary class flip-flop**: two classes with similar traded value (GOOGL and GOOG) would swap
  the primary often. The primary only changes when another class's typical daily traded value
  exceeds it by a configured margin (default 10%) on a universe refresh.
- **Unlisted share classes** (Visa class B and C, Alphabet class B, Hershey class B): counted
  in market capitalisation as their converted equivalent of a listed class where a conversion
  rule states the rate. An unlisted common class without one counts one for one at the primary
  listing's close, and the value is marked "includes unlisted classes at the listed price",
  naming them. A class excluded by rule, a preferred class, or a class whose ticker matches no
  live listing is left out, and the value is marked "partial: class not counted".
- **Market capitalisation drops in a crash**: the company stays active, with a "below size
  threshold (kept)" note, until it has been below US$1 billion for 12 consecutive months (FR-011),
  since the strategy looks for exactly those companies. A recovery above US$1 billion on any
  weekly refresh restarts the period.
- **FX rate missing for a date** (weekend, ECB holiday): the latest earlier rate is used and its
  date shown.
- **Price provider unavailable**: the job fails with a non-zero exit and a recorded outcome;
  existing prices stay, marked stale once past the threshold.

## Requirements *(mandatory)*

### Functional Requirements

**Prices**

- **FR-001**: The system MUST load daily price bars (open, high, low, close, volume) for every
  listing of every active company from the price provider, with the provider's name, the trading
  date and the retrieval time on each bar, refreshed by a daily scheduled job after US markets
  close.
- **FR-002**: On first load the system MUST load each listing's daily history from a configured
  start date (default 2007-01-01, before the 2008–09 crash and the earliest fiscal years of the
  financial facts), or from its first trading day if later, and only new bars afterwards. The
  start date MUST be named, versioned configuration.
- **FR-003**: The system MUST load split events (date and ratio) and cash dividend events (ex-date
  and amount) per listing, with source and retrieval time.
- **FR-004**: As-traded prices MUST be kept unchanged; split-adjusted prices MUST be derivable for
  any "as known on" date using only splits effective on or before that date.
- **FR-005**: Each bar MUST pass named, versioned checks (positive prices, high ≥ low, close
  within high–low, day-over-day change within a configured bound unless a split explains it);
  a failing bar is stored with the check's name and excluded from measures.
- **FR-006**: Re-running the price job for dates already loaded with unchanged provider data MUST
  change no stored records. The daily job MUST re-read a configured trailing window (default 5
  trading days) to catch provider corrections. When a corrected bar arrives, the replaced
  version MUST be kept with its received time and never lost; the current view shows the latest
  version. Charts and measures computed from then on use the latest bar, measures already stored for earlier dates MUST NOT be recalculated, and
  each correction MUST be listed on Data status (listing, date, old and new values).

**Drawdown and market measures**

- **FR-007**: For each listing the system MUST compute and store daily: the latest close, the
  52-week high (highest split-adjusted close over the trailing 52 weeks) with its date, and the
  drawdown = latest close ÷ 52-week high − 1, each with its as-of date and the rule-set version.
  The window and the use of closing prices MUST be named, versioned configuration.
- **FR-007a**: For an "as known on" date D, the price section MUST show the measures for trading
  day D (or the last trading day before it): the stored measure for that day when one exists
  (what the system showed then), otherwise computed from bars up to D with splits effective by D,
  under the current rule set, which is shown. Market capitalisation and enterprise value use
  share counts and facts filed on or before D.
- **FR-008**: For each company the system MUST compute market capitalisation = sum over classes
  of common shares of (shares outstanding of the class × its latest close), using the latest
  share counts filed on or before the price date, with the as-of date of both inputs shown.
- **FR-008a**: For each company except scorecard types `BANK` and `INSURANCE`, the system MUST
  compute enterprise value = market capitalisation + total debt − cash, using the latest annual
  facts filed on or before the price date, with each input and its fiscal year shown. If total
  debt or cash is a gap, enterprise value MUST be shown as unavailable with the reason, never
  computed with a zero. For banks and insurers it MUST be shown as "not meaningful" with the
  reason (debt and cash are part of their operations). Operating leases, preferred equity and
  minority interests are not included in this feature; the Metrics guide says so.
- **FR-009**: For each listing the system MUST compute its **typical daily traded value**: the
  median of close × volume over a configured window (default 63 trading days, about 3 months),
  so single block trades do not distort it. The app and the Metrics guide use this name.

**Universe**

- **FR-010**: The universe job MUST apply a liquidity filter: a company is admitted only if its
  most-traded listing's typical daily traded value is at or above a configured threshold
  (default US$10 million). An active company stays while it is at or above the threshold on at
  least one weekly universe refresh in the last liquidity retain period (default 3 months); while
  below, it is shown with a "below liquidity threshold (kept)" note and the date it first fell
  below, and after a full period below it is made inactive with the reason and measured value
  shown. The threshold and period MUST be named, versioned configuration.
- **FR-011**: When price data is available, the universe size rule MUST use market capitalisation
  instead of public float: a company is admitted at or above an admission threshold (default
  US$2 billion) and stays while its market capitalisation is at or above a retain threshold
  (default US$1 billion) on at least one weekly universe refresh in the last retain period
  (default 12 months). It is made inactive only after a full retain period below the retain
  threshold; while below, it is shown with a "below size threshold (kept)" note and the date it
  first fell below. Thresholds and period MUST be named, versioned configuration. When no price
  data is available, 002's public-float rule applies unchanged. Because the period counts weekly
  universe runs, no company can be dropped on market cap until 12 months after this rule first
  runs.
- **FR-012**: The system MUST add every listed class of common shares of a company on NYSE or
  Nasdaq as a listing, using the price provider's security type to tell common shares from
  preferred shares, notes, warrants, units, rights and funds; non-common securities MUST NOT
  become listings.
- **FR-013**: The primary listing MUST be the class with the highest typical daily traded value,
  changing only when another class exceeds it by a configured margin (default 10%); every change
  is recorded with its date and the values compared. The rule MUST be named, versioned
  configuration and replaces 002's "first SEC-listed ticker" rule.
- **FR-014**: Every universe run MUST produce a review list on Data status of companies turned
  away (rule, measured value, threshold), dropped, or marked "kept" below a threshold, with their
  previous and new status; the first run under the new rules is the one to review in full.
  Never-admitted companies MUST NOT appear in the Companies list.

**Share series**

- **FR-015**: Share facts (diluted shares, shares outstanding) MUST be shown split-adjusted to the
  current basis (or to the "as known on" date's basis), each adjusted value showing the splits
  applied; as-filed values MUST stay stored and viewable. Per-share facts later computed from
  them use the same basis.
- **FR-016**: Where EDGAR's company facts lack a company-wide diluted share count because it is
  reported per class or only as basic, the system MUST derive it from the full annual filing's
  per-class figures, expressed in equivalents of one named class, marked as derived, with the
  filing and the conversion used shown. At minimum Visa and Berkshire Hathaway MUST be covered.

**Currency**

- **FR-017**: The system MUST load daily ECB reference rates for every currency needed to convert
  between the currencies of stored amounts and the supported base currencies (USD, CAD), with
  source, rate date and retrieval time, refreshed by a daily scheduled job.
- **FR-018**: Users MUST be able to set their base currency to USD or CAD; the setting belongs to
  the signed-in user only.
- **FR-019**: When a latest price, market capitalisation or typical daily traded value on the
  company page header or the Companies list is in a currency other than the user's base currency,
  the converted amount MUST be shown with the rate, its source and its date, using the rate for the amount's
  own date or the latest earlier one within a staleness threshold; otherwise "unavailable" with
  the reason. Native amounts MUST always remain visible; the financial facts table, drawdown,
  charts and history comparisons MUST use native currency only.

**Display, operations and guide**

- **FR-020**: The company page MUST show the price section (US1), all listings with the primary
  marked (US2), and split-adjusted share facts (US3); the Companies list MUST show latest price,
  drawdown, market capitalisation, enterprise value and traded value, sortable, with name as the
  default order. Wherever drawdown is shown, it MUST carry the note that a fall in price says
  nothing about value on its own.
- **FR-021**: The Data status page MUST list the daily price and FX jobs with their last runs and
  counts, price coverage (listings with prices, years of history, gaps, stale listings, failed
  bars, split mismatches, provider corrections) and the date of the latest FX rate.
- **FR-022**: Prices MUST be flagged stale when the latest bar is more than a configured number of
  trading days old (default 3); FX rates when older than a configured number of days (default 5).
- **FR-023**: The Metrics guide MUST gain entries for latest close, 52-week high, drawdown, market
  capitalisation, enterprise value, typical daily traded value and split adjustment, each
  explained in plain language with what it feeds. The drawdown entry MUST say that it shows how
  far the price fell from a recent peak, not whether the stock is cheap.
- **FR-024**: Every page showing prices, drawdown or market capitalisation MUST show the "not
  financial advice" notice.
- **FR-025**: Development and tests MUST use recorded provider responses and synthetic price
  series (for example a split, a 35% crash, a halted listing), never live calls.
- **FR-026**: Without a price provider key the feature MUST work in degraded form: the price job
  records a skipped outcome, the universe keeps 002's rules (FR-011), and pages say market data
  is unavailable; FX and share-basis features from EDGAR data still work.
- **FR-027**: Price loading MUST stay within the price provider's daily call limit (10,000 calls
  per day on the user's EODHD plan; the limit is configuration). Each job MUST count its calls,
  stop before the limit with a recorded "budget reached" outcome rather than fail mid-way, and
  resume where it stopped on the next run. The first full history load MAY be spread over several
  days; until it finishes, listings still waiting are shown as "history loading", not as gaps.

### Key Entities

- **Listing** (from 002): gains security type (common class), share class name, typical daily
  traded value with as-of date, and a primary-change history (date, previous primary, values
  compared). Several per company.
- **Price bar**: one trading day of one listing. Date, open, high, low, close, volume, currency
  (as traded), source, retrieved time, check result. A provider correction becomes the current version; every replaced version is kept
  with its received time.
- **Corporate action**: a split (effective date, ratio) or cash dividend (ex-date, amount,
  currency) of a listing, with source and retrieved time.
- **Market measure**: per listing or company and date: latest close, 52-week high and date,
  drawdown, market capitalisation (with inputs and whether partial), enterprise value (with
  inputs, or the reason it is unavailable or not meaningful), typical daily traded value;
  each with as-of date and rule-set version.
- **Exchange rate**: one currency pair for one date. Rate, source (ECB), rate date, retrieved time.
- **User settings** (from 001): base currency becomes user-editable (USD or CAD).
- **Financial fact** (from 002): gains derived diluted-share values from full filings (marked
  derived, with class equivalence) and a split-adjusted view over as-filed values.
- **Universe rules** (from 002): gain liquidity threshold, market-cap size rule, primary-class
  rule and margin; each run records their version.
- **Job / Job run** (from 001): gains the daily price and daily FX jobs.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After the first load, at least 98% of active companies' primary listings have a
  price for the last trading day and at least 10 years of daily history (or full history since
  listing, if shorter).
- **SC-002**: For a sample of 30 listings and dates, the stored close matches an independent public
  source within 0.5% (as traded), and the 52-week high and drawdown match a hand calculation from
  the shown history exactly.
- **SC-003**: For 5 known splits (Apple 2020 4:1, Tesla 2022 3:1, NVIDIA 2024 10:1, Walmart 2024
  3:1, Chipotle 2024 50:1), the price chart and share facts show no step at the split, and the "as
  known on" view before each split shows the earlier basis.
- **SC-004**: Visa shows at least 10 fiscal years of diluted shares, and Berkshire Hathaway's
  fiscal 2009–2013 diluted shares come from the full filings; each value matches the filing it
  cites.
- **SC-005**: For the multi-class sample (Alphabet, Berkshire Hathaway, Fox, News Corp), 100% of
  listed common classes appear as listings, 0 preferred shares, notes or funds do, and the primary
  is the most-traded class.
- **SC-006**: Every universe change caused by the new rules on first run is listed with its
  reason, and a hand-checked sample of 10 such changes is correct in 100% of cases.
- **SC-007**: Every converted amount shows its rate, source and rate date, and a sample of 20
  matches the native amount × the ECB rate for that date to the displayed precision.
- **SC-008**: Re-running the price and FX jobs with unchanged provider data changes 0 stored
  records.
- **SC-009**: Over 4 consecutive weeks after deployment, prices and drawdown for each trading day
  are on the app by 06:00 UTC the next morning on at least 95% of trading days, without human
  action.
- **SC-010**: On the home network, a company page with its price chart appears in under 2
  seconds, and sorting the Companies list by drawdown in under 1 second.
- **SC-011**: Every new measure shown (close, 52-week high, drawdown, market capitalisation,
  enterprise value, traded value) has a Metrics guide entry (0 missing).
- **SC-013**: For 10 sampled general, REIT and multi-class companies, enterprise value equals
  market capitalisation + total debt − cash from the cited facts exactly, and 0 banks or insurers
  show an enterprise value.
- **SC-012**: No day's price loading exceeds 10,000 provider calls, and a normal daily refresh
  uses at most half of that, leaving room for re-runs and backfill.

## Assumptions

- **Price provider**: EODHD end-of-day data, as chosen in architecture §7 and the constitution's
  data sources; the plan confirms its tier after the Phase 0 EODHD coverage check
  (docs/roadmap.md "Before starting 003"). Expected cost about US$20/month (approach Step 2);
  the free tier is enough for recorded development responses only. The user's plan allows
  **10,000 API calls per day** (noted 2026-12-18). With about 1,350 companies and roughly 1,600
  listings, loading each listing's full history, splits and dividends one by one takes about
  5,000 calls, so the first load fits in one or two days. A daily refresh that calls once per
  listing takes about 1,600 calls. The plan chooses the call pattern (per listing or per-exchange
  bulk) against this budget.
- **FX source**: ECB reference rates via Frankfurter, free, no key (architecture §6).
- **Point in time for prices**: price bars are taken as known on their trading date, because the
  history is loaded long after the dates it covers; corrections received later are used in
  views computed on demand. Strict "as received" price history begins with this feature's first
  load and is kept from then on (FR-006).
- **Drawdown basis**: daily closing prices, split-adjusted, not dividend-adjusted; intraday highs
  are not used. Dividend-adjusted (total return) series are left to the journal and benchmark
  (009).
- **Spin-offs and special dividends** are not adjusted for in this feature; they can overstate a
  drawdown. The opportunity scan (006) must account for this before flagging.
- **Size and liquidity thresholds**: US$2 billion market capitalisation to admit, US$1 billion
  for 12 months to drop, US$10 million typical (median) daily traded value; all configurable. With these
  values, the universe is expected to stay close to 002's size (about 1,350 companies).
- **Large, liquid companies by choice**: neglected small companies are where mispricing is
  greatest, and a personal investor needs little liquidity. The universe still keeps to large,
  traded companies on purpose, for data quality and trustworthy filings (approach Step 1,
  "the size threshold can be lowered later once you trust the data"). The thresholds are
  configuration so this can be revisited.
- **Exchanges**: NYSE and Nasdaq only, as in 002; NYSE American and OTC listings are not added.
- **Schedule**: prices daily on US trading days after the close; FX daily after the ECB publishes
  (about 16:00 CET); the universe job stays weekly and uses the latest market measures. Job
  staleness as in 001 (2 × interval), price and FX staleness as in FR-022.
- **Quarterly facts** are still out of scope (006); market capitalisation uses the latest
  cover-page share counts, which lag by up to a quarter.
- **Access**: unchanged from 002: the operator is the only user, private network, any signed-in
  user may view shared market data; base currency is per user.
