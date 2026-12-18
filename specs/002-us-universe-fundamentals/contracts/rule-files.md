# Contract: worker rule files

**Feature**: `002-us-universe-fundamentals`. Named, versioned configuration (Constitution II,
architecture §5) in `hl-invest-worker/rules/`. Each file is validated by a pydantic model at
start; any change to its content requires a version bump (a unit test compares the file's hash
with a committed `rules/VERSIONS.lock` entry). Research: R-105, R-107, R-109, R-111, R-112, R-114.

## `rules/universe-rules.yaml` (v1.0.0, shape)

```yaml
version: 1.0.0
size_threshold_usd: "2000000000"     # admission
retain_threshold_usd: "1000000000"   # an admitted company stays while at or above this
retain_consecutive_reports: 2        # ...or until this many consecutive annual floats below it
public_float_lookback_quarters: 8
max_annual_report_age_months: 18
exchanges:                       # SEC tickers-file name -> ISO 10383 MIC
  NYSE: XNYS
  Nasdaq: XNAS
annual_report_forms: ["10-K", "10-K/A", "10-KT", "10-KT/A"]
excluded_sic_codes: [6770, 6722, 6726, 6221]
exclude_missing_sic: true     # BDCs such as ARCC have no SIC (R-105, open item)
allowed_entity_types: [operating]
excluded_ticker_patterns: ['-WT$', '-WS$', '-U$', '-UN$', '-R$', '-RT$', '-P[A-Z]*$']
primary_listing_rule: SEC_FIRST_LISTED
classification:                  # first match wins; default GENERAL
  - { scorecard: REIT,      sic: [[6798, 6798]] }
  - { scorecard: BANK,      sic: [[6020, 6036], [6141, 6141]] }   # 1.1.0: banks, thrifts, consumer lenders
  - { scorecard: INSURANCE, sic: [[6300, 6411]] }   # 6200–6299 (brokers, exchanges) fall to GENERAL
classification_exceptions:       # versioned; applied before the SIC table
  - { cik: 886982,  scorecard: BANK, name: Goldman Sachs,  reason: bank holding company filed as SIC 6211 }
  - { cik: 895421,  scorecard: BANK, name: Morgan Stanley, reason: bank holding company filed as SIC 6211 }
  - { cik: 316709,  scorecard: BANK, name: Charles Schwab, reason: savings and loan holding company filed as SIC 6211 }
  - { cik: 4962,    scorecard: BANK, name: American Express, reason: bank holding company filed as SIC 6199 }
  - { cik: 1601712, scorecard: BANK, name: Synchrony Financial, reason: savings and loan holding company filed as SIC 6199 }
  - { cik: 1818874, scorecard: BANK, name: SoFi Technologies, reason: bank holding company filed as SIC 6199 }
listing_overrides:               # 1.2.0; used only while the SEC tickers file has no row for the CIK
  - { cik: 34088, ticker: XOM, exchange: NYSE, name: Exxon Mobil, reason: missing from the SEC tickers files since at least 2026-12 }
cyclical_sic_ranges:
  - [1000, 1499]
  - [1520, 1531]
  - [2600, 2631]
  - [2810, 2821]
  - [2900, 2999]
  - [3310, 3399]
  - [3711, 3716]
  - [4400, 4499]
  - [4512, 4512]
```

## `rules/fact-rules.yaml` (v1.0.0, shape)

```yaml
version: 1.0.0
annual_forms: ["10-K", "10-K/A", "10-KT", "10-KT/A"]
annual_duration_days: [350, 380]
instant_fye_tolerance_days: 3
stale_after_months: 15
fetch_failure_share: "0.05"
split_ratios: ["2", "3", "4", "5", "7", "8", "10", "15", "20", "3/2",
               "1/2", "1/3", "1/4", "1/5", "1/10", "1/20"]   # forward and reverse splits
split_ratio_tolerance: "0.005"

facts:
  revenue:
    period: duration
    unit: MONEY
    concepts:
      - us-gaap:Revenues
      - us-gaap:RevenueFromContractWithCustomerExcludingAssessedTax
      - us-gaap:RevenueFromContractWithCustomerIncludingAssessedTax
      - us-gaap:SalesRevenueNet
      - us-gaap:SalesRevenueGoodsNet
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, MAGNITUDE]
  operating_income:
    period: duration
    unit: MONEY
    concepts: [us-gaap:OperatingIncomeLoss]
    fallback_fact: pretax_income          # value marked is_fallback = true
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, MAGNITUDE]
  long_term_debt:                         # non-current only
    period: instant
    unit: MONEY
    concepts: [us-gaap:LongTermDebtNoncurrent, us-gaap:LongTermDebtAndCapitalLeaseObligations]
    derive: {minus: [us-gaap:LongTermDebt, us-gaap:LongTermDebtCurrent]}   # only when no concept above
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, MAGNITUDE]
  goodwill:
    period: instant
    unit: MONEY
    concepts: [us-gaap:Goodwill]
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, NOT_ABOVE_TOTAL_ASSETS, MAGNITUDE]
  intangibles:
    period: instant
    unit: MONEY
    concepts: [us-gaap:IntangibleAssetsNetExcludingGoodwill]
    derive:
      sum: {required: [us-gaap:FiniteLivedIntangibleAssetsNet],
            optional: [us-gaap:IndefiniteLivedIntangibleAssetsExcludingGoodwill]}
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, NOT_ABOVE_TOTAL_ASSETS, MAGNITUDE]
  goodwill_impairment:
    period: duration
    unit: MONEY
    concepts: [us-gaap:GoodwillImpairmentLoss]
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, MAGNITUDE]
  operating_lease_liabilities:          # kept separate from total_debt (R-109)
    period: instant
    unit: MONEY
    concepts: [us-gaap:OperatingLeaseLiability]
    derive:
      sum: {required: [us-gaap:OperatingLeaseLiabilityNoncurrent],
            optional: [us-gaap:OperatingLeaseLiabilityCurrent]}
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, NOT_ABOVE_TOTAL_ASSETS, MAGNITUDE]
  preferred_dividends:
    period: duration
    unit: MONEY
    concepts: [us-gaap:PreferredStockDividendsIncomeStatementImpact, us-gaap:DividendsPreferredStock]
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, MAGNITUDE]
  preferred_equity:
    period: instant
    unit: MONEY
    concepts: [us-gaap:PreferredStockValue, us-gaap:PreferredStockValueOutstanding]
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, NOT_ABOVE_TOTAL_ASSETS, MAGNITUDE]
  total_debt:
    period: instant
    unit: MONEY
    derive:
      sum: {required: [long_term_debt], optional: [current_debt, short_term_borrowings]}
      prefer: {sum: [us-gaap:DebtCurrent, long_term_debt]}   # when DebtCurrent is reported
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, NON_NEGATIVE, MAGNITUDE]
  diluted_shares:
    period: duration
    unit: SHARES
    concepts:
      - us-gaap:WeightedAverageNumberOfDilutedSharesOutstanding
      - us-gaap:WeightedAverageNumberOfShareOutstandingBasicAndDiluted
    checks: [UNIT_MATCHES, POSITIVE, MAGNITUDE]
  public_float:
    period: cover                     # dated at fiscal Q2 end; attached to its 10-K's fiscal year
    unit: MONEY
    concepts: [dei:EntityPublicFloat]
    checks: [UNIT_MATCHES, SINGLE_CURRENCY, POSITIVE]
  # … every key in docs/metrics.md (≈ 35 entries)

core_facts:
  GENERAL:   [revenue, operating_income, pretax_income, net_income, operating_cash_flow, capex,
              total_assets, equity, cash, diluted_shares]   # 1.1.0: long_term_debt not core
  BANK:      [revenue, net_income, total_assets, equity, diluted_shares, net_interest_income,
              credit_loss_provision]
  INSURANCE: [revenue, net_income, total_assets, equity, diluted_shares]
  REIT:      [revenue, net_income, operating_cash_flow, total_assets, equity, cash, diluted_shares,
              real_estate_depreciation]   # 1.1.0: no operating/pre-tax income, no long_term_debt

not_applicable:                   # facts that produce no gaps for this scorecard
  BANK:      [cost_of_revenue, gross_profit, current_assets, current_liabilities, capex, ppe_net,
              total_debt, operating_lease_liabilities, real_estate_depreciation,
              gain_on_property_sales]
  INSURANCE: [cost_of_revenue, gross_profit, current_assets, current_liabilities, capex, ppe_net,
              net_interest_income, credit_loss_provision, noninterest_expense,
              real_estate_depreciation, gain_on_property_sales]
  GENERAL:   [net_interest_income, credit_loss_provision, noninterest_expense,
              real_estate_depreciation, gain_on_property_sales]
  REIT:      [cost_of_revenue, gross_profit, ppe_net, retained_earnings, net_interest_income,
              credit_loss_provision, noninterest_expense]
optional_facts: [stock_based_compensation, short_term_borrowings, goodwill, intangibles,
                 goodwill_impairment, operating_lease_liabilities, preferred_dividends,
                 preferred_equity]   # never produce NO_MAPPED_LINE / NOT_REPORTED gaps
```

## Validation rules (pydantic, at start)

- `version` is semantic; every fact key exists in `fact_definitions` (checked by an integration
  test against the Flyway schema, research R-113), and every `core_facts`/`not_applicable` key is
  a defined fact.
- Concepts are `us-gaap:` or `dei:` names; no duplicates within a fact.
- A `fallback_fact` exists and has no fallback of its own (no chains).
- `fallback_concepts` (1.1.0): lines with a nearby meaning, tried per period only when neither
  `concepts` nor `derive` gave a value; values are marked `is_fallback` (**F**). Not allowed on a
  derive-only fact or repeating a concept. Used for `long_term_debt` (total `LongTermDebt`, or
  `LongTermDebtAndCapitalLeaseObligationsIncludingCurrentMaturities` from 1.2.0, when it cannot be
  split), `diluted_shares` (basic shares or units when no diluted line) and
  `real_estate_depreciation` (plain D&A).
- `derive` is `minus: [a, b]`, `sum: {required, optional}` (with optional `prefer`) or `divide`;
  inputs are concepts or fact keys that are not derived themselves (no chains); a fact with
  `derive` and no `concepts` is derive-only.
  - `sum.not_with_fallback` (1.2.0) names optional parts left out when a required part is a
    fallback value: `total_debt` doesn't add `current_debt` to a long-term debt that is already a
    total.
  - `divide: {numerator: [...], denominator, min_abs_denominator}` (1.2.0): the first numerator
    reported in the same filing over the denominator, whose unit must be `<numerator unit>/<result
    unit>`. Skipped when the denominator is closer to zero than `min_abs_denominator`; the result
    is rounded to a whole number and marked `is_fallback` (**F**) as an estimate. Used for
    `diluted_shares` = net income ÷ diluted EPS where no diluted line is reported.
- `unit` is a unit kind matching `fact_definitions.unit_kind`: `MONEY` (any ISO 4217 code, e.g.
  `USD`, `EUR`), `SHARES` (`shares`) or `PER_SHARE` (`<code>/shares`). Amounts are never
  converted in this feature.
- Check names are from the fixed set `UNIT_MATCHES`, `SINGLE_CURRENCY`, `NON_NEGATIVE`,
  `POSITIVE`, `NOT_ABOVE_TOTAL_ASSETS`, `MAGNITUDE`. Every `MONEY` and `PER_SHARE` fact carries
  `SINGLE_CURRENCY`.
- SIC ranges are ordered pairs within 100–9999.
- `split_ratios` are positive rationals (`n` or `n/m`), no duplicates; `split_ratio_tolerance`
  is between 0 and 0.05.

## Golden tests

Every mapping and check has fixed, hand-checked expected outputs (Constitution VI) on the
fixture companies in research R-108: per company and fiscal year, the expected value, concept,
fallback flag and gap reason for each core fact; plus the restatement, 52/53-week, transition and
failed-check synthetic cases.
