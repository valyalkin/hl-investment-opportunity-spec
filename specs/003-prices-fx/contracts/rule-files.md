# Contract: rule files in 003

**Feature**: `003-prices-fx`. Same mechanism as [002 rule-files.md](../../002-us-universe-fundamentals/contracts/rule-files.md):
pydantic-validated at start, a version bump for every content change, and hashes in
`rules/VERSIONS.lock`. Research: R-207, R-209, R-210, R-211, R-213, R-214, R-221.

## `rules/market-rules.yaml` 1.0.0 (new)

```yaml
version: 1.0.0
history_start: "2007-01-01"
reference_symbol: SPY.US           # trading calendar (R-208)
min_bulk_rows: 1000                # a bulk day with fewer rows is not a trading day
price_basis: CLOSE                 # drawdown and high use daily closes (spec Assumptions)
drawdown_window_days: 364          # calendar days, "52 weeks"
adtv_window_trading_days: 63
adtv_min_bars: 21
correction_window_days: 5
bulk_catch_up_max_days: 20
stale_trading_days: 3
fx_stale_days: 5
fx_currencies: [USD, CAD]
checks:
  - { name: positive_prices }
  - { name: high_low_order }
  - { name: close_in_range, tolerance: "0.005" }
  - { name: volume_non_negative }
  - { name: max_daily_move, limit: "0.5" }     # after split adjustment
class_conversions:                 # unlisted class -> listed class, for market cap (R-210)
  - { cik: 1652044, member: "us-gaap:CommonClassBMember", converts_to: GOOGL, ratio: "1", source: "Alphabet 10-K: each class B share converts to one class A share" }
  - { cik: 1403161, member: "v:CommonClassB1Member",       converts_to: V, ratio: "<from latest 10-K>", valid_from: "<date>", source: "Visa 10-K as-converted table" }
  - { cik: 1403161, member: "us-gaap:CommonClassCMember",  converts_to: V, ratio: "4",  source: "Visa 10-K" }
```

```yaml
# 1.3.0 (R-210): an unlisted common class with no conversion rule counts one for one at the
# primary close, named in assumed_classes, unless excluded here.
unlisted_common_default: true
unlisted_class_exclusions: []      # { cik, member, reason }
# 1.4.0 (R-210): live listings that are not one of the company's share classes.
non_class_listings: []             # { cik, ticker, reason }
```

Validation: `history_start` ≤ today − 10 years; ratios are positive decimals; every
`converts_to` is a ticker the company has as a listing (checked at run time, with a warning and
`market_cap_partial` if not). The Visa ratios are filled in from the latest 10-K when the file
is written (task), not guessed.

## `rules/universe-rules.yaml` 2.0.0 (changes from 1.2.0)

```yaml
version: 2.0.0
size:
  measure_preference: [MARKET_CAP, PUBLIC_FLOAT]   # per company, R-214
  admission_usd: "2000000000"
  market_cap:
    retain_usd: "1000000000"
    retain_period_months: 12
    max_measure_age_trading_days: 5
  public_float:                     # 002's rule, unchanged
    retain_usd: "1000000000"
    retain_consecutive_reports: 2
  candidate_shares_frames_quarters: 8
liquidity:
  admission_adtv_usd: "10000000"
  retain_period_months: 3
  candidate_history_days: 90
listings:
  security_types: ["Common Stock"]  # EODHD type string, confirmed P0 2026-12-21
  primary_listing_rule: MOST_TRADED # fallback SEC_FIRST_LISTED when no ADTV
  primary_switch_margin: "0.10"
# everything else (exchanges, forms, SIC exclusions, classification, overrides) as in 1.2.0
```

## `rules/fact-rules.yaml` 1.3.0 (changes from 1.2.0)

```yaml
class_facts:                        # which companies get full-filing reads (R-211)
  multi_class_since_year: 2019      # all companies with > 1 common listing or no non-dimensional shares outstanding
per_class_diluted:
  - { cik: 1403161, name: Visa,      fact: diluted_shares, member: "us-gaap:CommonClassAMember", concept: "us-gaap:WeightedAverageNumberOfDilutedSharesOutstanding", basis: "Class A equivalents" }
  - { cik: 1067983, name: Berkshire, fact: diluted_shares, member: "us-gaap:CommonClassAMember", concept: "us-gaap:WeightedAverageNumberOfSharesOutstandingBasic", years: [2009, 2013], basis: "Class A equivalents", note: "Berkshire has no dilutive securities; average class A equivalent shares" }
share_class_basis:
  - { cik: 1067983, member: "us-gaap:CommonClassAMember" }
```

The member and concept names are confirmed against each company's instance document when the
fixtures are recorded. A wrong name fails the golden test, not production.

## `rules/fact-rules.yaml` 1.4.0 and `market-rules.yaml` 1.5.0 (T117 fixes, R-225)

```yaml
# fact-rules 1.4.0
long_term_debt:
  concepts: [..., us-gaap:LongTermNotesAndLoans, us-gaap:LongTermNotesPayable]
  fallback_concepts: [..., us-gaap:DebtLongtermAndShorttermCombinedAmount, us-gaap:SeniorNotes, us-gaap:NotesPayable]
scale_check:
  ratio: "100"                      # versions of one period this far apart: a scale error
  neighbour_years: 3                # the other years whose median decides which version stands
# market-rules 1.5.0
ev_same_fiscal_year: true           # debt and cash of different fiscal years: the older is missing
```

## Golden tests (Constitution VI)

| Rule | Cases |
|---|---|
| Drawdown / 52-week high | Flat series → 0; 35% crash → −0.35 at the trough; new high → 0; window boundary (day 364 vs 365); split inside the window (4:1, no false drop); reverse split 1:10; young listing → `SINCE_LISTING`; failed bar skipped |
| ADTV | Odd and even counts (median); one block trade does not move it; < 21 bars → null |
| Split factors | None; one; two in one window; split on the trade date itself (excluded) vs on `D` (included) |
| Market cap | Single class; two listed classes; unlisted class with conversion; unlisted common without a rule → one for one, assumed; excluded or preferred → partial; one unmatched cover ticker paired with one unmatched listing, never two; a non-class listing left out; count before a split adjusted to *t* |
| EV | Value; no debt fact → `UNAVAILABLE/NO_TOTAL_DEBT` (never zero); bank → `NOT_MEANINGFUL` |
| Universe | Below 1B for 11 months → kept; 12 months → dropped; one run above resets; no company dropped before 12 months of runs; liquidity 3 months; candidate by float only; never-admitted → change row only |
| Primary | GOOGL vs GOOG at +8% → no switch; +12% → switch with a change row |
| Per-class diluted | Visa instance fixture → class A diluted per year; Berkshire 2009–2013 → class A average |
| FX (backend) | Cross rate EUR→CAD ÷ EUR→USD; weekend date uses Friday; 6-day-old rate → unavailable; rounding half-even |
