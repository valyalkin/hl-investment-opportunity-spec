# Research: Prices and FX

**Feature**: `003-prices-fx` | **Plan**: [plan.md](./plan.md) | **Spec**: [spec.md](./spec.md)

Decisions R-201 … R-224. Numbering continues from 002 (R-101 … R-122). Facts marked
**[confirmed P0 2026-12-21]** were taken from EODHD's documentation and confirmed by the Phase 0
EODHD coverage check on the operator's plan (task T001; report
`docs/reports/eodhd-coverage-2026-12-21.md`, 306 calls). None of the fallbacks are needed.

---

## R-201: Price provider endpoints and call costs

- **Decision**: EODHD, with five endpoints:

  | Use | Endpoint | Cost per request |
  |---|---|---|
  | Full history of one listing (first load, catch-up) | `GET /api/eod/{TICKER}.US?from=&to=&fmt=json` | 1 call |
  | Splits / dividends of one listing (first load) | `GET /api/splits/{TICKER}.US`, `GET /api/div/{TICKER}.US` | 1 call each |
  | One trading day for every US symbol (daily) | `GET /api/eod-bulk-last-day/US?date=&fmt=json` | 100 calls **[confirmed P0 2026-12-21]** |
  | One day's splits / dividends for every US symbol (daily) | same, with `type=splits` / `type=dividends` | 100 calls each **[confirmed P0 2026-12-21]** |
  | Security list with type (universe) | `GET /api/exchange-symbol-list/US?fmt=json` | 1 call |
  | Calls used today | `GET /api/user` | 0 calls **[confirmed P0 2026-12-21]** |

  Tickers use EODHD's form (`BRK-B.US`); SEC tickers already use `-` for classes, so the mapping
  is `<sec ticker>.US`.
- **Rationale**: These are the only endpoints the feature needs. `/api/user` reports
  `apiRequests` and `dailyRateLimit`, so a job knows what other users of the same key (for example
  the Phase 0 script) have already spent today.
- **Alternatives considered**: EODHD's fundamentals endpoint for shares outstanding (10 calls
  each, and the SEC is the authoritative source we already use); another provider (rejected
  under Principle VIII: EODHD is already the constitution's price source and the user already
  pays for it).
- **Fallback**: if the plan has no bulk endpoint, the daily job uses the per-listing pattern
  (R-204).

## R-202: Store as-traded prices; adjust at read time with split factors (architecture §4 open question)

- **Decision**: `price_bars` stores **as-traded** OHLCV exactly as the market printed it. Splits
  are stored as corporate actions. A split-adjusted price for "basis date D" is
  `as-traded price ÷ product of split ratios with effective date in (trade date, D]`. The
  provider's `adjusted_close` (adjusted for splits *and* dividends) is not stored. Dividends are
  stored as events so that total return can be computed later (009).
- **Rationale**: Only raw prices plus dated split factors can be reconstructed for any date
  (FR-004, FR-007a). A provider-adjusted series is rewritten after every split, and its past
  values change, which breaks point-in-time. EODHD's `open/high/low/close` are documented as raw,
  and `adjusted_close` as split- and dividend-adjusted **[confirmed P0 2026-12-21]**: AAPL's close was 499.23 on
  2020-08-28 and 129.04 on 2020-08-31 (ratio 3.87 across the 4:1 split), so OHLC are as traded.
  History from 2007-01-03 was returned for KO, AAPL and JPM (5,023 bars each).
- **Payload details found when recording fixtures (T023, 2026-12-22)**:
  - Bulk-by-date prices are raw too, and match `/api/eod` exactly (AAPL, NVDA, TSLA, KO on
    2020-08-31 and 2024-06-10).
  - Past bulk days carry a few **fractional volumes** (27 of 1,218 rows on 2020-08-31, e.g. TSLA
    355,123,588.04, where `/api/eod` has 355,123,588; none on the latest day). Volume is parsed by
    rounding half-even to whole shares.
  - Split ratios can be **decimal** (NCRRP on 2020-08-31: `101.375000/100.000000`). They are kept
    exact in lowest terms (811/800), so the integer numerator and denominator in the schema stay.
  - `/api/splits` and `/api/div` return `[]` for a company with none (BRK-A, FOX and NWS have no
    splits since listing; BRK, TSLA, CMG and REAX pay no dividends).
- **Fallback**: if the check shows that OHLC are already split-adjusted, the loader un-adjusts
  them with the provider's split list before storing them. The stored data and the design stay
  the same.
- **Alternatives considered**: storing provider-adjusted prices (no point-in-time); storing both
  raw and adjusted (doubles the largest table for no gain).

## R-203: History depth and storage

- **Decision**: History starts on `history_start` = **2007-01-01** (rule file). That covers the
  2007 peak before the 2008–09 crash, the first 52-week window of every fiscal year from 2008 in
  the fundamentals, and the backtest period (strategy-improvements §11, 2009–2026).
- **Estimate** (~1,700 listings, ~5,000 trading days at most, average ~4,300):

  | Table | Rows | Size with indexes |
  |---|---|---|
  | `price_bars` | ~7.3 M | ~0.9 GB |
  | `listing_market_measures` (daily, for `asOf`) | ~7.3 M | ~0.8 GB |
  | `company_market_measures` (daily) | ~5.8 M | ~0.8 GB |
  | others | < 0.1 M | small |

  That is about **2.5 GB** on the first load, growing ~0.15 GB a year. The deployment check
  (quickstart §5) confirms the CloudNativePG volume has room before the first live load. If it
  doesn't, `history_start` moves to 2009-01-01 (−10%) or later, with a rule-version bump.
- **Rationale**: The spec requires at least 10 years (SC-001) and as-of views for past dates
  (FR-007a). Pre-2007 history adds ~40% storage for dates before the fundamentals start.
- **Alternatives considered**: full provider history back to the 1960s (~2× storage, no
  fundamentals to pair with); partitioning (Principle VIII: not needed at this size).

## R-204: Call pattern within the 10,000-calls-a-day budget (FR-027, SC-012)

- **Decision**:
  - **Daily (normal)**: bulk last day for each date in the trailing correction window (R-206)
    plus any missed trading days: 5 × 100 = 500 calls, plus bulk splits and dividends for the
    new dates: 2 × 100 = 200. About **700 calls/day**, under half the budget (SC-012).
  - **First load / new listing**: per listing, `eod` from `history_start` + `splits` + `div` =
    3 calls. 1,700 listings ≈ **5,100 calls**: done in the first run when the budget allows,
    otherwise over two days.
  - **Catch-up after an outage**: missed dates use bulk days (100 each) up to 20 trading days.
    Beyond that, the affected listings are re-marked "history loading" and reloaded per listing
    (3 calls each), which is cheaper than more than 51 bulk days.
  - **Budget guard**: at start the job reads `/api/user` and gets
    `remaining = dailyRateLimit − apiRequests`. It spends at most
    `min(remaining − reserve, EODHD_DAILY_CALL_BUDGET)`, where `reserve` is 300 (enough for one
    universe run). Before each request it checks the projected cost. When the next request would
    cross the limit, it stops cleanly, commits what it has, and records `BUDGET_REACHED`
    (R-219). The next run continues: per-listing loads are keyed by `listings.history_loaded_at`
    and bulk days by `trading_days`. A run that is not loading history and still spends more
    than half the budget records `OVER_HALF_BUDGET` as a warning (SC-012, analysis G5).
  - **Order within a run**: the daily bulk goes first, so prices for the active universe are
    current. Backfill takes what remains.
- **Fallback without bulk** (not needed: the operator's plan has bulk, confirmed P0 2026-12-21): daily per listing `eod` with
  `from = last bar − 5 trading days`, ~1,700 calls. Splits and dividends per listing run on
  Saturdays only (3,400 calls). SC-012 still holds on weekdays; on Saturday the run is the
  largest of the week but under the limit.
- **Alternatives considered**: per listing every day, including splits and dividends (~5,100
  calls a day, above the half-budget target).

## R-205: Which tickers become listings (FR-012)

- **Decision**: A company's candidate tickers are **all** of its rows in the SEC tickers file on
  NYSE/Nasdaq (002 kept only the first). A candidate becomes a listing only if
  `exchange-symbol-list/US` has the same code with `Type == "Common Stock"` **[confirmed P0 2026-12-21]**: GOOG, GOOGL, BRK-A, BRK-B, FOX, FOXA, NWS, NWSA, JPM
  and V are "Common Stock"; JPM-PC is "Preferred Stock"; AMJB (an ETN) is "ETF".
  Preferred, ETF, fund, warrant, unit, right, note and ETN types are never listings. 002's
  ticker-suffix patterns stay as a first filter.
- A candidate that EODHD does not list is not added. If that leaves a company with no listing,
  it keeps 002's first SEC ticker as its single listing and gets a coverage issue
  `NOT_IN_PRICE_PROVIDER`. Listing overrides (ExxonMobil, 002 rules 1.2.0) are kept.
- **Ticker change (analysis G2)**: when 002's reconciliation records a ticker change on a
  listing, the same transaction sets `provider_symbol` = `<new ticker>.US` if
  `exchange-symbol-list/US` has it as "Common Stock". Bars and measures stay on the listing. If
  EODHD does not list it yet, `provider_symbol` is unchanged and a `SYMBOL_PENDING` coverage
  issue is listed; each later run retries. A renamed listing is matched by the rename first, so
  its old ticker vanishing never counts as a delisting.
- **Delisting (analysis G1)**: on each universe run, a listing whose ticker is missing from
  **both** EODHD's symbol list and the SEC tickers file gets `delisted_on` = its last bar date
  (or the run date if it has no bars), and `prices-daily` stops loading it. Its bars and measures
  are kept. If it was the primary, the primary rule picks another listing. If it was the last
  listing, 002's `NOT_LISTED` rule makes the company inactive. A ticker missing from only one of
  the two sources is not delisted (a halt or a data lag), and a coverage issue is listed
  instead.
- **Rationale**: The SEC file cannot tell share classes from notes and funds (002 R-106). The
  price provider's security type can.
- **Alternatives considered**: a hand-kept list of multi-class companies (upkeep, misses new
  ones); ISIN prefixes (not reliable for type).

## R-206: Corrections and the trailing re-read (FR-006)

- **Decision**: Every daily run re-reads the last `correction_window_days` = 5 trading days
  (bulk, R-204). For each bar:
  - if it is identical to the stored bar, nothing is written (idempotent, SC-008);
  - if only its volume differs, the stored bar's volume is updated in place, without a
    revision (market-rules 1.2.0): EODHD settles recent volumes for a few days after the close,
    and the first days on the homelab recorded ~8,400 such "corrections", 1,222 of which
    flipped back. A per-listing reload (R-204) still treats a volume change as a correction;
  - if any price differs, the stored version is copied to `price_bar_revisions` (with its
    `received_at`) and `price_bars` is updated to the new values with a new `received_at` and
    `revision` + 1. Both happen in one transaction per trading day.
  - Stored `listing_market_measures` / `company_market_measures` rows for earlier dates are
    **not** recomputed. Measures for the run's own date use the corrected bars.
- **Rationale**: `price_bars` always holds the latest version, so charts and new measures need no
  "latest version" query over 7 M rows. Every earlier version is kept with the time it was
  received, so nothing is lost (Principle III). Freezing stored measures was clarified in the
  spec (2026-12-18). This differs on purpose from 002's facts table, where every version is a
  row: here, look-ups of the latest bar are the hot path.
- **Alternatives considered**: append-only bars with a version column (every read needs
  `DISTINCT ON`); overwriting without a revisions table (loses the original, violates the
  spec).

## R-207: Bar checks (FR-005)

- **Decision**: Named checks in `market-rules.yaml`:
  `positive_prices` (all of OHLC > 0), `high_low_order` (high ≥ low), `close_in_range`
  (low ≤ close ≤ high, with a 0.5% tolerance for provider rounding), `volume_non_negative`, and
  `max_daily_move`, a one-day spike after split adjustment (market-rules 1.2.0): a close with
  |close/previous valid close − 1| > 0.5 fails only when the next close returns to within 0.5
  of the previous valid close and is nearer to it than to the spike, by ratio. A lasting move
  passes and becomes the close the next bar is measured against. The latest bar passes until
  its next bar arrives; each daily bulk day then rechecks the last 10 calendar days of the
  listings it wrote, storing only changed `check_failed` values (no revision). A spike lasting
  two days or more is not caught. Until 1.2.0 the check compared every close with the last
  valid close and had no look-ahead, so a real crash (AIG, 15 Sep 2008, −61%) failed and so did
  every later close: 133,324 bars of 240 listings on the first homelab load. A failing bar is stored with `check_failed =
  <name>`. It is excluded from measures (the previous valid close carries the calculation), not
  drawn on charts, and listed on Data status.
- **Rationale**: These are cheap rules that catch the known bad-tick shapes. Storing the bar
  rather than dropping it keeps the raw value inspectable (as 002 does with facts).

## R-208: Trading calendar and staleness

- **Decision**: A `trading_days` table (exchange group `US`). Days are added by:
  (a) one `eod` call for a reference symbol (`SPY.US`, configured) at first load, which gives
  every past trading day; and (b) each bulk day that returns at least `min_bulk_rows` (1,000)
  rows. Staleness (FR-022) is counted in trading days, at read time in the backend (002 R-115
  pattern): a listing is stale when its last valid bar is more than 3 trading days older than
  the latest trading day. A gap is a trading day between a listing's first and last bar with no
  bar. Gaps are computed by the worker into `price_coverage`.
- **Rationale**: Weekends and exchange holidays must not count as gaps or staleness. A provider
  calendar is the cheapest exact source (1 call).
- **Alternatives considered**: hard-coded NYSE holiday rules (upkeep, half-days); a calendar
  library (new dependency for one table).

## R-209: Drawdown and listing measures (FR-007, FR-009)

- **Decision**: For each listing and each trading day *t* with a valid bar, the worker stores:
  - `close` (as traded);
  - `high_52w` = max of split-adjusted closes (basis *t*) over trading days in
    `[t − 364 calendar days, t]` (a close exactly 52 weeks back is inside, 365 days back is
    not, rule-files.md "day 364 vs 365"), and its date (the latest, on a tie);
  - `drawdown` = close ÷ high_52w − 1, rounded to 6 decimals (stored `numeric(9,6)`);
  - `high_window_kind` = `FULL` or `SINCE_LISTING`. It is `SINCE_LISTING` when the listing's first
    bar is after `history_start` and less than 364 days before *t*. Measures are not stored for
    days whose window is cut by `history_start` itself, so nothing is mislabelled;
  - `adtv_usd` = median of (close × volume) over the last 63 trading days with valid bars, in the
    listing currency (USD). Null with fewer than 21 bars;
  - `rules_version`.

  Rolling max uses a monotonic deque per listing, O(n). All arithmetic is in `Decimal`.
- **First load** backfills measures for every historical day (needed for `asOf`, FR-007a).
- **Rationale**: Architecture §1 says every financial calculation lives in the worker and the
  backend never recomputes, so past drawdowns must be stored, not derived when someone asks.
  Median ADTV ignores single block trades (FR-009).
- **Alternatives considered**: computing in the backend on request (violates architecture §1);
  storing month-ends only (the spec allows any date).

## R-210: Market capitalisation and enterprise value (FR-008, FR-008a)

- **Decision**: For each company and trading day *t*, the worker stores in
  `company_market_measures`:
  - **Shares per class**, from the latest share count filed on or before *t*:
    single-class companies use the `shares_outstanding` fact (002, cover page);
    multi-class companies use `class_share_counts` (R-211).
    Each count is put on the basis of *t* by multiplying by the split ratios of that class
    effective in `(count date, t]`.
  - `market_cap` = Σ (class shares × that class's close on *t*). An unlisted class uses
    `conversion_ratio × close of the listed class it converts into` (rule `class_conversions`).
  - **Unlisted common class without a rule (market-rules 1.3.0, clarify 2026-12-26)**: a class
    with no ticker and no `class_conversions` rule, whose XBRL member names common or ordinary
    stock (not preferred), counts one for one at the primary listing's close and is named in
    `assumed_classes`. It applies only when the class cannot be one of the live listings: the
    company has one live listing, or every live listing is already matched to another class by
    ticker. A class in `unlisted_class_exclusions` (cik, member, reason) is never assumed.
    Rationale: the market convention (founder and supervoting classes convert one for one);
    leaving them out understated about 140 companies, Hershey's by about 29%.
  - **Old cover tickers and non-class listings (market-rules 1.4.0)**: when exactly one class's
    cover-page ticker names no live listing and exactly one live listing is matched by no class,
    they are the same security; the cover page still carries the listing's old ticker (EchoStar
    `SATS` for `ECHO`, MSG Sports `MSGS` for `MSGK`, Skydance `PSKY` for `SKYD`). With
    more than one on either side nothing is paired. A live listing named in
    `non_class_listings` (cik, ticker, reason) takes no part in the matching (Meta's `METAM`,
    on no Meta cover page), so it neither takes a class's count nor blocks the default above.
  - A class left out (excluded, preferred, or a ticker matching no live listing) sets
    `market_cap_partial = true` with `missing_classes` filled, as before.
    `company_market_latest.market_cap_assumed` is true when `assumed_classes` is not empty.
  - `enterprise_value` = market_cap + `total_debt` − `cash` (latest annual facts filed on or
    before *t*). `ev_status`: `VALUE`, `UNAVAILABLE` (an input is a gap or missing, with reason
    `NO_TOTAL_DEBT` / `NO_CASH` / `NO_MARKET_CAP`, never computed with zero) or `NOT_MEANINGFUL`
    (scorecard `BANK` or `INSURANCE`). The inputs' fiscal years and accessions are stored with
    the value.
  - The current values are also upserted to `company_market_latest` (one row per company) for
    the Companies list and sort (SC-010).
- **Rationale**: Owner's view (spec review 2026-12-18): the whole business, all classes, debt
  in and cash out. Leases, preferred equity and minority interests are not added in this feature
  (FR-008a), and the Metrics guide says so.
- **Class counts first (analysis I1)**: a company that needs per-class counts (more than one
  common listing, or no non-dimensional shares outstanding: the R-211 selection) gets **no**
  `company_market_measures` rows until `companies.class_facts_loaded_at` is set. Its listing
  bars and listing measures still load. When the counts arrive, the next `prices-daily` computes
  the company's measures for every trading day that has none yet (from its first bar), once.
  Nothing stored is ever recomputed, and no historical day is stored as partial because the
  counts arrived late. The list shows "Market cap pending share-class counts" meanwhile.
- **Known lag**: share counts are annual (cover page of the 10-K) until quarterly facts arrive
  in 006, so buybacks show with up to ~14 months' delay (spec Assumptions).

## R-211: Per-class share counts and diluted shares from full XBRL filings (FR-016)

- **Decision**: A new step in `fundamentals-refresh` reads the XBRL **instance document** of
  selected 10-K filings from the SEC Archives
  (`/Archives/edgar/data/{cik}/{accession}/index.json` → the `*_htm.xml` extracted instance for
  inline XBRL, or the `.xml` instance for older filings). It reads it with
  `xml.etree.ElementTree.iterparse` (streaming; no new dependency), under the same 8 req/s
  limiter and User-Agent as 002. It extracts only:
  - `dei:EntityCommonStockSharesOutstanding`, `dei:TradingSymbol` and
    `dei:SecurityExchangeName` per `us-gaap:StatementClassOfStockAxis` member (cover-page
    tagging, filings since 2019) → `class_share_counts` with member, ticker (if listed), shares
    and as-of date. Members with a symbol but no shares (listed notes, e.g. Berkshire's
    `BRK30`) are not classes and are dropped. A cover-page symbol is stored in the listings' form
    (`BRK.A` → `BRK-A`, T071), or a class's close would never be found;
  - for companies in the `per_class_diluted` rule list: weighted-average diluted (or basic, where
    the rule says so) shares for the named class member →
    `financial_facts` row for `diluted_shares` with `is_fallback = false`,
    `derived_from = [<concept>[<member>]]`, `share_class_basis = <class>` and
    `change_kind = ORIGINAL`.
- **Which filings** (keeps the download bounded, ~650 instance files once, then ~80 a year):
  every 10-K since 2019 of companies with more than one common listing, or with no non-dimensional
  shares outstanding in company facts **filed since 2019** (Visa's only one is on its 2009 cover;
  found on the recorded fixtures, T071); plus every 10-K of companies in `per_class_diluted`
  (initially Visa CIK 1403161: class A diluted, "class A equivalents"; Berkshire CIK 1067983:
  class A average shares for 2009–2013, "class A equivalents"). Confirmed on the recorded instances
  (T089): Berkshire tags these averages without any class member, and its FY2011 10-K scales them
  by 10^6, so a per-class value above 10× the same filing's cover-page share total is rejected. Before 2019, multi-class companies
  without per-class cover data get `market_cap_partial = true`.
- **Rationale**: SEC company facts drop dimensional values, which is exactly where per-class
  figures live (002 validation). The instance document is the authoritative source. Streaming
  keeps the worker within 768Mi on 30 MB files.
- **Alternatives considered**: SEC Financial Statement data sets (quarterly bulk zips of
  ~100 MB+, which include dimensions but are heavy to process); EODHD fundamentals (10 calls each,
  not the filing of record).

**Amended 2026-12-24 (T111 finding):** class counts are read from every 10-K since 2009, not only
since 2019. Pre-2019 cover pages report shares per class member without a trading symbol; the
member's ticker is taken from a later filing that names it (identity only, no later value). A
day before a company's first class count has no market cap: pricing a company-wide total as one
class was wrong by about 1,500x for Berkshire (its total is in class A equivalents). A company
with loaded class counts always uses them, and only a total filed since 2019 makes them
unneeded (the same rule in fundamentals-refresh and prices-daily).

## R-212: Split-adjusted share facts (FR-015)

- **Decision**: A share fact (`diluted_shares`, `shares_outstanding`, later per-share facts) as
  filed is on the share basis of its **filed date** (SEC staff guidance has filings restate share
  counts for splits effective before issuance). The value on basis *D* is
  `as filed × product of split ratios of the basis class with effective date in (filed_on, D]`.
  The basis class is the company's primary listing, unless `share_class_basis` names another
  (Berkshire: class A, which never split, so the 2010 B split does not touch it).
- **Who computes**: the worker stores the splits (with `ratio` as an exact fraction). The backend
  multiplies stored values by the product of stored ratios, like a currency conversion: a
  deterministic unit change with no rule set or judgment. It adds `adjustedValue` and
  `splitsApplied` next to the unchanged `value` (R-217).
- **Rationale**: Doing it in the worker would need a stored series for every possible `asOf` date.
  A unit conversion is the kind of display work architecture §1 already allows the backend
  (currency).
- **Alternatives considered**: storing adjusted copies per split (grows with every split, and
  needs a recompute on each new split).

## R-213: Primary listing rule (FR-013)

- **Decision**: `primary_listing_rule: MOST_TRADED` in `universe-rules.yaml` 2.0.0. At each
  universe run, for each company with more than one common listing that has `adtv_usd`: keep the
  current primary unless another listing's ADTV is > `primary_switch_margin` (0.10) above it.
  On a switch, write a `listing_primary_changes` row (date, old, new, both ADTVs). Listings
  without ADTV are not eligible. With no ADTV at all, the 002 rule `SEC_FIRST_LISTED` applies.
- **Rationale**: The margin stops GOOGL/GOOG from flipping (spec edge case). A weekly check is
  enough for a property that rarely changes.

## R-214: Universe rules 2.0.0: market-cap size rule and liquidity (FR-010, FR-011, FR-014)

- **Decision**: `universe-refresh` evaluates each company's size and liquidity per company,
  using the measure it has:
  - **Size**: if the company has a `company_market_latest` row dated within the last 5 trading
    days, the size measure is `MARKET_CAP`: admit ≥ US$2B. Retain: active while
    `market_cap ≥ US$1B` on at least one universe run in the last 12 months. While below, set
    `size_below_since` (the first run below) and show the note; inactive
    (`BELOW_SIZE_THRESHOLD`) once `size_below_since` ≤ today − 12 months. One run above resets
    it to null. Otherwise the size measure is `PUBLIC_FLOAT`, and 002's float rule and
    `below_retain_count` apply unchanged (FR-011, FR-026).
  - No separate grandfathering rule (analysis U1): because the retain period counts weekly
    runs, no company is dropped on market cap until 12 months after 2.0.0's first run.
  - **Liquidity**: admit when the most-traded listing's `adtv_usd` ≥ US$10M. Retain: the same
    "below since" pattern with `liquidity_below_since` and a 3-month period, inactive reason
    `BELOW_LIQUIDITY_THRESHOLD`. It is not applied while the company has fewer than 21 bars of
    ADTV.
  - **New candidates** (not yet in `companies`): market cap estimate = latest
    `dei:EntityCommonStockSharesOutstanding` from SEC frames (8 quarters, as 002 does for float)
    × that ticker's last close from **one** bulk last-day call (100 calls). Candidates =
    estimate ≥ US$2B **or** float ≥ US$2B (the float covers multi-class companies without a
    frame value). Each candidate that also passes 002's form, SIC and type rules gets one `eod`
    call for 90 days (1 call) to measure ADTV. Expect ~10–40 candidates a week.
  - **Review list**: every run writes `universe_run_changes` rows: `ADMITTED`, `NOT_ADMITTED`
    (rule, measured value, threshold; only candidates that pass every 002 rule but fail size or
    liquidity), `KEPT_BELOW_SIZE`, `KEPT_BELOW_LIQUIDITY`, `DROPPED`, `PRIMARY_CHANGED`,
    `REACTIVATED`. Never-admitted companies are not written to `companies` (clarified).
- **Call cost**: 1 (symbol list) + 100 (bulk) + ≤ 40 (candidate ADTV) ≈ 150 calls a week.
- **Rationale**: Follows the clarified rules. Evaluating per company lets the new rules take over
  gradually while the price backfill completes, with no big-bang switch.
- **Alternatives considered**: loading prices for all ~6,000 US common stocks (3× storage and
  calls, only to admit a handful a week).

## R-215: FX rates (FR-017)

- **Decision**: New job `fx-daily` calls Frankfurter (ECB reference rates, free, no key):
  `GET https://api.frankfurter.dev/v1/{from}..{to}?base=EUR&symbols=USD,CAD`. One request per
  run covers every date from the last stored date (or `history_start`) to today. Rates are stored
  as published: `EUR → quote` per ECB date, `source = 'ECB'`, retrieved time. Cross rates
  (USD→CAD = EUR→CAD ÷ EUR→USD, same date) are a display conversion in the backend.
  `fx_currencies` in `market-rules.yaml` lists the quotes (USD, CAD).
- **Rationale**: Stores exactly what the ECB publishes (Principle III), so any pair can be
  derived. Uses one request a day.
- **Alternatives considered**: storing USD→CAD only (loses the published values; adding a
  currency needs a reload).

## R-216: Base currency setting and conversion (FR-018, FR-019)

- **Decision**: `PATCH /api/v1/users/me` with `{ "baseCurrency": "CAD" }` (200 with the profile;
  422 `unsupported-base-currency` for other values). Responses that carry the header and list
  amounts (latest close, market cap, EV, ADTV) add a `converted` object
  `{ amount, currency, rate, rateDate, source }` when the caller's base currency differs. When no
  rate exists on or within 5 days before the amount's date, they add `conversionUnavailable`
  with the reason instead. The backend uses the rate for the amount's own date (the price date)
  or the latest earlier one. The rate is rounded to 6 decimals, and amounts are rounded half-even
  to 2 decimals (4 for prices under 1.00). Facts, drawdown and charts are never converted
  (clarified).
- **Rationale**: Architecture §6 puts conversion in the backend for display. The spec clarified
  that it applies to the header and the list only.

## R-217: API changes (all additive, stays v1, contract version 1.2.0)

- **Decision**: See [contracts/openapi.yaml](./contracts/openapi.yaml). Summary:
  - `CompanySummary` gains `market` (`MarketSnapshot`: close, date, drawdown, 52-week high, high
    window, market cap with `partial`, EV with status, ADTV, `stale`, `converted` amounts) and
    `liquidityBuffer`, `sizeMeasure`. `sizeBuffer` keeps its meaning for either measure.
  - `listCompanies` `sort` gains `drawdown,asc|desc`, `marketCap,asc|desc`,
    `enterpriseValue,asc|desc`. The default stays `name,asc` (clarified: never drawdown).
  - `InactiveReason` gains `BELOW_LIQUIDITY_THRESHOLD`; `Listing` gains `shareClass`,
    `securityType`, `adtv`, `latestClose`, `primaryReason`, `primaryHistory`.
  - New: `GET /api/v1/companies/{companyId}/market-measures?asOf=` (FR-007a snapshot per
    listing and company), `GET /api/v1/listings/{listingId}/prices?range=&basis=&asOf=`,
    `PATCH /api/v1/users/me`, `GET /api/v1/universe-changes?jobRunId=&kind=`, and
    `GET /api/v1/coverage/listings?issue=`.
  - `getCompanyFacts`: `FactValue` gains `adjustedValue` and `splitsApplied`. `value` keeps its
    as-filed meaning, so existing behaviour is unchanged.
  - `CoverageSummary` gains `prices` and `fx`. `JobRun` gains `outcomeDetail` and
    `providerCalls`. `MetricDefinition.statementGroup` gains `MARKET`.
- **Rationale**: Every change adds an optional field, an endpoint or an enum value in a
  response the same feature's frontend regenerates. Nothing is removed, renamed or changes
  meaning, so it stays `/api/v1` (Principle IX).

## R-218: Price chart (frontend)

- **Decision**: A server-rendered inline SVG line chart (`price-chart.tsx`) with no chart
  library. It draws the close polyline, split markers (with a text label), the 52-week high, a
  range selector (`1Y`, `5Y`, `10Y`, `MAX`, in the URL) and a basis toggle (`ADJUSTED`,
  `AS_TRADED`). A small client component adds the hover read-out (date, close, drawdown), and the
  same values are also reachable by keyboard and in a visually hidden data summary (jsx-a11y).
  The backend returns at most ~5,000 points (MAX daily), and the frontend doesn't downsample.
- **Rationale**: Principle VIII (no new dependency for one line chart). Server rendering keeps
  page time under 2 s (SC-010).
- **Alternatives considered**: Recharts or visx (≈100 KB+ of client JS for features we don't
  use).

## R-219: Job outcomes: budget reached and skipped (FR-026, FR-027)

- **Decision**: `job_runs` gains `outcome_detail` (`BUDGET_REACHED`, `NO_PROVIDER_KEY`, null)
  and `provider_calls` (integer, null). A run that stops at the budget, or that has no EODHD key,
  ends `SUCCEEDED` with the detail set. Data status shows it ("Stopped at the daily call budget:
  continues tomorrow", "No price provider key: market data unavailable").
- **Rationale**: Neither is a failure: the job did what it could, and the next run continues.
  Using `FAILED` would wake the operator for no reason and hide real failures. Staleness still
  rises if data stops arriving.

## R-220: Jobs and schedules

| Job | Schedule (UTC) | Deadline | Memory | `stale_after` |
|---|---|---|---|---|
| `prices-daily` (new) | `30 1 * * 2-6` (after the US close Mon–Fri, before SC-009's 06:00) | 2 h (first load) | 768Mi | 4 days (Friday → Tuesday) |
| `fx-daily` (new) | `0 17 * * 1-5` (after the ECB's ~16:00 CET publication) | 15 min | 256Mi | 4 days |
| `universe-refresh` | unchanged, Sunday 02:00 | 1 h | 512Mi | 14 days |
| `fundamentals-refresh` | unchanged, Sunday 04:00 (+ class facts step) | 1 h → 2 h for the first class-facts load | 768Mi | 14 days |

`prices-daily` also computes the listing and company measures and `price_coverage` at the end
of the run. A separate measures job would only add an ordering dependency. `stale_after` is
longer than 2 × interval because daily trading jobs skip weekends; the migration documents the
exception to 001's 2 × interval rule.

## R-221: Rule file `market-rules.yaml` (new) and versions

- **Decision**: `rules/market-rules.yaml` 1.0.0 holds `history_start`, `reference_symbol`,
  `drawdown_window_days` (364), `price_basis` (`CLOSE`), `adtv_window_trading_days` (63),
  `adtv_min_bars` (21), `correction_window_days` (5), `bulk_catch_up_max_days` (20), bar
  `checks`, `stale_trading_days` (3), `fx_stale_days` (5), `fx_currencies`, and
  `class_conversions`. `universe-rules.yaml` becomes **2.0.0** (major: the size rule changes
  meaning). `fact-rules.yaml` becomes 1.3.0 (`per_class_diluted`, `share_class_basis`).
  `prices-daily` records `market-rules@1.0.0`.
- **Rationale**: Principle II (thresholds as named, versioned configuration). It follows the 002
  pattern: hashes are checked in `VERSIONS.lock`.

## R-222: Secrets and logging of the EODHD key

- **Decision**: `EODHD_API_TOKEN` comes from Vault `kv/apps/hl-invest/worker` key
  `eodhd_api_token`, as a `SecretStr`. EODHD takes the key as a query parameter, so the client
  attaches it in a request hook, and log events print the path and parameters **without**
  `api_token`. `httpx` request logging is disabled. `scripts/record_eodhd.py` strips the key
  from recorded URLs and file names, and a test fails if any fixture contains the string
  `api_token=`.
- **Rationale**: Principle V (no secrets in logs). A query-string key is the most common way a
  key leaks.

## R-223: Testing approach

- Recorded EODHD and Frankfurter responses (record/replay as 002 R-108), trimmed to the sample
  companies: Apple, Alphabet, Berkshire, Visa, NVIDIA, Tesla, Walmart, Chipotle, Fox, News Corp,
  JPMorgan, Coca-Cola, and one thin stock. The recorded thin stock is **REAX** (The Real
  Brokerage), with a typical daily traded value of US$8.4M over the 63 days to 2026-12-21, just
  under the US$10M threshold. SPY is recorded for the reference calendar. Fixtures:
  `tests/fixtures/eodhd/`, 63 files, 11 MB, recorded 2026-12-22 with `make record-eodhd`.
- **Synthetic series** (FR-025): a 4:1 split, a 1:10 reverse split, a 35% crash and recovery, a
  halted listing (no bars for 10 days), a bad tick (+80% for one day), a provider correction, a
  listing younger than 52 weeks, and a multi-class pair with close ADTVs.
- **Golden tests** (Principle VI): 52-week high and drawdown, ADTV median, split factors
  (including reverse splits and two splits in one window), market cap with an unlisted class,
  EV statuses, primary switch margin, the universe size and liquidity "below since" logic,
  per-class diluted-share extraction, and FX cross rates and rounding (backend).
- **Budget tests**: a fake `/api/user` that leaves 450 calls, so the run must stop at
  `BUDGET_REACHED` and the next run must complete without duplicates.

## R-224: Deliberately not in this feature

- Dividend-adjusted (total return) series (009), spin-off adjustments (the known limit in the
  spec), intraday data, quarterly share counts (006), and leases, preferred equity and minority
  interests in EV.

## R-225: Fixes from the T117 checks (2026-12-27)

The checks in `validation.md` found four problems, fixed as follows:

- **Per-class filers as universe candidates.** Fox, News Corp, McCormick, Bio-Rad and others tag
  public float and shares outstanding per class only, so the SEC frames have no row for them.
  A listed, non-active company with two or more priced common SEC tickers and no frame row is
  estimated from its latest 10-K cover page: each class at its own close, an unlisted class at
  the lowest listed close. The estimate takes the frame's place in the size rule (R-214).
- **Notes and units are not share classes.** EODHD types Nasdaq-listed notes as "Common Stock"
  (GOOGM, GOOGN, METAM, DUKB...). An SEC ticker that is not a class ticker on the company's
  latest read 10-K cover page gets no listing, and a live one is removed with its prices and
  measures. Only when every cover-page class ticker is in the SEC file (a stale cover page after
  a rename tells nothing), and never a primary.
- **Enterprise value from one fiscal year** (market-rules 1.5.0, `ev_same_fiscal_year`). When
  the latest debt and cash are of different fiscal years, the older one is reported missing
  (`NO_TOTAL_DEBT` or `NO_CASH`) instead of mixing years. fact-rules 1.4.0 also reads the debt
  lines filers move to (`LongTermNotesAndLoans`, `LongTermNotesPayable`; fallbacks
  `DebtLongtermAndShorttermCombinedAmount`, `SeniorNotes`, `NotesPayable`).
- **Versions wrong in scale** (fact-rules 1.4.0 `scale_check`, backend V10 `fact_exclusions`).
  When two versions of one period differ by 100x or more, the one far from the company's other
  years (median of their latest values within 3 years) is recorded in `fact_exclusions` and is
  never a value, in the fact table or in measures. A period with one version is never judged, so
  growth or a crash cannot be taken for an error. Facts stay append-only.
