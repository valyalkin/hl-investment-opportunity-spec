# Data Model: Prices and FX

**Feature**: `003-prices-fx` | **Plan**: [plan.md](./plan.md) | **Research**: [research.md](./research.md)

Same database `hl_invest`. Every change is a Flyway migration in `hl-invest-backend`
(Constitution IV); the worker runs no DDL and its schema copy is synced from the backend
(`make sync-schema`, as in 002). Conventions as in 002: `timestamptz` UTC, UUID keys generated
by the writer, `varchar` + `CHECK` for enums, `numeric` for every amount, price, count and ratio.

| Migration | Contents |
|---|---|
| `V6__create_market_data.sql` | `trading_days`, `price_bars`, `price_bar_revisions`, `corporate_actions`, `listing_market_measures`, `company_market_measures`, `company_market_latest`, `price_coverage`, `fx_rates` |
| `V7__extend_universe_for_market_data.sql` | `companies` and `listings` columns, `listing_primary_changes`, `class_share_counts`, `universe_run_changes`, `financial_facts.share_class_basis`, widened `CHECK`s |
| `V8__add_market_jobs.sql` | `jobs` rows `prices-daily`, `fx-daily`; `job_runs.outcome_detail`, `job_runs.provider_calls` |
| `R__fact_definitions.sql` (edited) | Metrics guide entries in the new `MARKET` group |

| Table | Rows written by | Read by |
|---|---|---|
| `trading_days`, `price_bars`, `price_bar_revisions`, `corporate_actions` | worker (`prices-daily`) | backend, worker |
| `listing_market_measures`, `company_market_measures`, `company_market_latest`, `price_coverage` | worker (`prices-daily`) | backend, worker (universe) |
| `fx_rates` | worker (`fx-daily`) | backend |
| `class_share_counts` | worker (`fundamentals-refresh`) | worker (measures), backend |
| `listing_primary_changes`, `universe_run_changes` | worker (`universe-refresh`) | backend |
| `users.base_currency` | backend (`PATCH /users/me`) | backend |

`source` values widen from `('EDGAR')` to `('EDGAR', 'EODHD', 'ECB')` on the new tables only;
002's tables keep `EDGAR`.

---

## `trading_days`

| Column | Type | Null | Rule |
|---|---|---|---|
| `market` | `varchar(8)` | no | `CHECK IN ('US')` |
| `trade_date` | `date` | no | |
| `source` | `varchar(16)` | no | `EODHD` |
| `retrieved_at` | `timestamptz` | no | |

PK `(market, trade_date)`. Insert only (R-208).

## `price_bars` — one listing, one trading day (latest version)

| Column | Type | Null | Rule |
|---|---|---|---|
| `listing_id` | `uuid` | no | FK `listings` |
| `trade_date` | `date` | no | |
| `open`, `high`, `low`, `close` | `numeric(18,6)` | no | As traded, never split-adjusted (R-202) |
| `volume` | `bigint` | no | |
| `currency` | `char(3)` | no | The listing's currency |
| `source` | `varchar(16)` | no | `EODHD` |
| `received_at` | `timestamptz` | no | When this version arrived |
| `revision` | `smallint` | no | 0 = original; +1 per provider correction |
| `check_failed` | `varchar(32)` | yes | Name of the failed check (R-207); null = valid |

PK `(listing_id, trade_date)`. Index `(trade_date)` for the daily measure pass. An update is
allowed **only** together with an insert of the replaced version into `price_bar_revisions`, in
the same transaction (R-206). A worker repository test asserts that no other update path exists.

## `price_bar_revisions` — every replaced version

Same value columns as `price_bars` (`open … volume`, `currency`, `source`, `received_at`,
`revision`, `check_failed`) plus `replaced_at timestamptz`. PK `(listing_id, trade_date,
revision)`. Insert only. Data status lists rows from the last 30 days as "provider corrections".

## `corporate_actions`

| Column | Type | Null | Rule |
|---|---|---|---|
| `id` | `uuid` | no | |
| `listing_id` | `uuid` | no | FK |
| `kind` | `varchar(16)` | no | `SPLIT`, `CASH_DIVIDEND` |
| `effective_date` | `date` | no | Split: first day on the new basis. Dividend: ex-date |
| `ratio_numerator`, `ratio_denominator` | `numeric(12,0)` | split only | 4:1 → 4/1; 1:10 reverse → 1/10. Both > 0 |
| `amount`, `currency` | `numeric(18,6)`, `char(3)` | dividend only | Per share, as traded |
| `source`, `retrieved_at` | | no | |

Unique `(listing_id, kind, effective_date)`. Insert only. A changed provider value is a coverage
issue (`CORPORATE_ACTION_CHANGED`), not an overwrite.

Split factor from trade date *t* to basis date *D* =
`Π (numerator / denominator)` over splits with `t < effective_date ≤ D`. A split-adjusted price
is `price ÷ factor`, and a split-adjusted share count is `shares × factor` (R-202, R-212).

## `listing_market_measures` — daily, per listing (FR-007, FR-009)

| Column | Type | Null | Rule |
|---|---|---|---|
| `listing_id`, `trade_date` | | no | PK; the bar the measures describe |
| `close` | `numeric(18,6)` | no | As traded |
| `high_52w` | `numeric(18,6)` | no | Split-adjusted to `trade_date`'s basis |
| `high_52w_date` | `date` | no | |
| `drawdown` | `numeric(9,6)` | no | `close / high_52w − 1`, ≤ 0, e.g. `-0.321456` |
| `high_window_kind` | `varchar(16)` | no | `FULL`, `SINCE_LISTING` |
| `adtv_usd` | `numeric(20,2)` | yes | Median close × volume, 63 trading days; null with < 21 bars |
| `computed_at` | `timestamptz` | no | |
| `rules_version` | `varchar(32)` | no | `market-rules@1.0.0` |

Insert only: a row is never recomputed (R-206). Index `(listing_id, trade_date DESC)` is the PK
order.

## `company_market_measures` — daily, per company (FR-008, FR-008a)

| Column | Type | Null | Rule |
|---|---|---|---|
| `company_id`, `trade_date` | | no | PK |
| `market_cap` | `numeric(22,2)` | yes | Null only when no class has both shares and a price |
| `market_cap_currency` | `char(3)` | no | `USD` |
| `market_cap_partial` | `boolean` | no | |
| `missing_classes` | `text[]` | no | XBRL members left out; empty when not partial |
| `assumed_classes` | `text[]` | no | Unlisted common classes counted one for one at the primary close (R-210, 1.3.0); default `{}` |
| `shares_as_of` | `date` | yes | Oldest share-count date used |
| `shares_accessions` | `text[]` | no | Filings the counts came from |
| `enterprise_value` | `numeric(22,2)` | yes | Set only when `ev_status = 'VALUE'` |
| `ev_status` | `varchar(16)` | no | `VALUE`, `UNAVAILABLE`, `NOT_MEANINGFUL` |
| `ev_reason` | `varchar(32)` | yes | `NO_TOTAL_DEBT`, `NO_CASH`, `NO_MARKET_CAP`, `BANK`, `INSURANCE`; null iff `VALUE` |
| `total_debt`, `cash` | `numeric(22,2)` | yes | Inputs used |
| `debt_fiscal_year`, `cash_fiscal_year` | `smallint` | yes | |
| `primary_listing_id` | `uuid` | no | Primary on that date |
| `computed_at`, `rules_version` | | no | |

`CHECK ((enterprise_value IS NOT NULL) = (ev_status = 'VALUE'))`,
`CHECK ((ev_reason IS NULL) = (ev_status = 'VALUE'))`. Insert only.

## `company_market_latest` — one row per company, for the list and sorting (SC-010)

`company_id` (PK), `trade_date`, `primary_listing_id`, `close`, `currency`, `drawdown`,
`high_52w`, `high_52w_date`, `high_window_kind`, `market_cap`, `market_cap_partial`,
`market_cap_assumed` (backend V9, default false),
`enterprise_value`, `ev_status`, `ev_reason`, `adtv_usd` (of the most-traded listing),
`updated_at`. Upserted at the end of each `prices-daily` run. Indexes: `(drawdown)`,
`(market_cap DESC)`, `(enterprise_value DESC)`.

## `price_coverage` — per listing, replaced each run

`listing_id` (PK), `first_bar_date`, `last_bar_date`, `last_valid_bar_date`, `years` (decimal
years between first and last bar, 1 decimal), `gap_days` (trading days without a bar between
first and last), `failed_bars`, `corrections_30d`, `history_status` (`LOADING`, `LOADED`,
`NOT_IN_PRICE_PROVIDER`), `split_mismatch` (boolean: a split in `corporate_actions` with no
matching `SPLIT` change in share facts within 15 months, or the reverse), `symbol_pending`
(boolean: `provider_symbol` ≠ `<current ticker>.US` after a ticker change, R-205), `computed_at`.
"Stale" is decided at read time against `trading_days` (R-208).

## `fx_rates`

| Column | Type | Null | Rule |
|---|---|---|---|
| `base` | `char(3)` | no | `EUR` (as the ECB publishes) |
| `quote` | `char(3)` | no | `USD`, `CAD` |
| `rate_date` | `date` | no | ECB date |
| `rate` | `numeric(18,8)` | no | > 0 |
| `source` | `varchar(16)` | no | `ECB` |
| `retrieved_at` | `timestamptz` | no | |

PK `(base, quote, rate_date)`. Insert only (`ON CONFLICT DO NOTHING`). A changed ECB value is
logged as a warning, not written (the ECB does not revise published reference rates).

---

## Changes to 002 tables (`V7`)

### `companies`

| Column | Type | Null | Rule |
|---|---|---|---|
| `size_measure` | `varchar(16)` | no, default `PUBLIC_FLOAT` | `MARKET_CAP`, `PUBLIC_FLOAT` (R-214) |
| `size_below_since` | `date` | yes | First run with market cap below retain; null when at or above |
| `liquidity_below_since` | `date` | yes | Same, for ADTV < threshold |
| `share_class_basis` | `varchar(96)` | yes | XBRL member whose splits apply to share facts; null = primary listing's class |
| `class_facts_loaded_at` | `timestamptz` | yes | Set by `fundamentals-refresh` after reading per-class counts; company measures wait for it when the company needs class counts (R-210) |

`inactive_reason` `CHECK` adds `BELOW_LIQUIDITY_THRESHOLD`.

State transitions (additions to 002):

```text
ACTIVE ──(market cap < 1B on a run)──▶ ACTIVE + size_below_since ──(12 months, all runs below)──▶ INACTIVE (BELOW_SIZE_THRESHOLD)
   ▲                                          │ (one run ≥ 1B: since = null)
   └──────────────────────────────────────────┘
ACTIVE ──(ADTV < 10M on a run)──▶ ACTIVE + liquidity_below_since ──(3 months)──▶ INACTIVE (BELOW_LIQUIDITY_THRESHOLD)
INACTIVE ──(meets admission: cap ≥ 2B and ADTV ≥ 10M)──▶ ACTIVE (REACTIVATED change; history kept)
```

### `listings`

| Column | Type | Null | Rule |
|---|---|---|---|
| `security_type` | `varchar(24)` | no, default `COMMON_STOCK` | From the provider's type (R-205) |
| `share_class_member` | `varchar(96)` | yes | XBRL class member from the cover page, when known |
| `share_class_label` | `varchar(64)` | yes | e.g. "Class A", "Class C" |
| `provider_symbol` | `varchar(24)` | yes | e.g. `BRK-B.US`; null when not in the provider |
| `history_loaded_at` | `timestamptz` | yes | Null = history still loading (FR-027) |
| `primary_reason` | `varchar(24)` | no, default `SEC_FIRST_LISTED` | `SEC_FIRST_LISTED`, `MOST_TRADED`, `ONLY_LISTING` |

The partial unique index `uq_listings_one_primary` is unchanged: still exactly one primary.

### `listing_primary_changes`

`id`, `company_id`, `changed_on`, `previous_listing_id`, `new_listing_id`, `previous_adtv_usd`,
`new_adtv_usd`, `rules_version`. Insert only.

### `class_share_counts` (R-211)

| Column | Type | Null | Rule |
|---|---|---|---|
| `id` | `uuid` | no | |
| `company_id` | `uuid` | no | FK |
| `accession_number` | `varchar(20)` | no | FK `filings` |
| `filed_on` | `date` | no | |
| `class_member` | `varchar(96)` | no | e.g. `us-gaap:CommonClassAMember`, `goog:CapitalClassCMember` |
| `trading_symbol` | `varchar(16)` | yes | null for an unlisted class |
| `shares` | `numeric(20,0)` | no | > 0 |
| `as_of` | `date` | no | The cover-page date of the count |
| `source`, `retrieved_at` | | no | `EDGAR` |

Unique `(company_id, accession_number, class_member)`. Insert only.

### `financial_facts`

Adds `share_class_basis varchar(96) NULL`: set on values expressed in equivalents of one class
(Visa, Berkshire, R-211). Rows stay append-only.

### `universe_run_changes` (FR-014)

| Column | Type | Null | Rule |
|---|---|---|---|
| `id` | `uuid` | no | |
| `job_run_id` | `uuid` | no | FK `job_runs` |
| `cik` | `integer` | no | |
| `company_id` | `uuid` | yes | null for `NOT_ADMITTED` |
| `name` | `varchar(255)` | no | |
| `kind` | `varchar(24)` | no | `ADMITTED`, `NOT_ADMITTED`, `KEPT_BELOW_SIZE`, `KEPT_BELOW_LIQUIDITY`, `DROPPED`, `REACTIVATED`, `PRIMARY_CHANGED` |
| `rule` | `varchar(32)` | yes | `SIZE_MARKET_CAP`, `SIZE_PUBLIC_FLOAT`, `LIQUIDITY`, `PRIMARY_MOST_TRADED`, … |
| `measured_value`, `threshold` | `numeric(22,2)` | yes | USD |
| `below_since` | `date` | yes | For the `KEPT_*` kinds |

Index `(job_run_id, kind)`. Insert only.

### `fact_definitions`

`statement_group` `CHECK` adds `MARKET`; `unit_kind` adds `PRICE`, `RATIO`. New entries in
`R__fact_definitions.sql`: `latest_close`, `high_52w`, `drawdown`, `market_cap`,
`enterprise_value`, `adtv`, `split_adjustment`. They describe measures, not facts, and no
`financial_facts` row uses them. The drawdown entry says it is not a cheapness measure (FR-023).

### `jobs` / `job_runs` (`V8`)

- `jobs` rows: `prices-daily` (stale after 4 days, max 2 hours), `fx-daily` (4 days, 15 minutes),
  each with a comment on the trading-week exception (R-220).
- `job_runs.outcome_detail varchar(24) NULL CHECK IN ('BUDGET_REACHED', 'NO_PROVIDER_KEY', 'OVER_HALF_BUDGET')`,
  allowed only when `status = 'SUCCEEDED'`. `job_runs.provider_calls integer NULL CHECK >= 0`.

---

## Read paths (backend)

| View | Source |
|---|---|
| Companies list columns and sort | `companies` ⋈ `company_market_latest` (+ `fx_rates` for `converted`) |
| Company header, as of D | `company_market_measures` and `listing_market_measures` at the latest `trade_date ≤ D` |
| Price chart | `price_bars` (`check_failed IS NULL`) for the listing and range ≤ D; adjusted with `corporate_actions` splits ≤ D (R-202) |
| Share facts, adjusted | 002's as-of facts × split factor `(filed_on, D]` of the basis class (R-212) |
| Data status, prices | `price_coverage`, `trading_days`, `price_bar_revisions` (30 days), `job_runs` |
| Universe review | `universe_run_changes` by `job_run_id` |
