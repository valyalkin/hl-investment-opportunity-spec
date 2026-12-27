# Contract: hl-invest-worker jobs in 003

**Feature**: `003-prices-fx`. Extends [002 worker-cli.md](../../002-us-universe-fundamentals/contracts/worker-cli.md):
the command, run lifecycle, exit codes, signals and log format are unchanged. Research: R-201 …
R-222.

## Commands

```text
python -m main run prices-daily        # new
python -m main run fx-daily            # new
python -m main run universe-refresh    # universe-rules 2.0.0
python -m main run fundamentals-refresh  # + class-facts step
```

| Job | Reads | Writes | `rule_set_version` |
|---|---|---|---|
| `prices-daily` | EODHD (`/api/user`, bulk last day, per-listing `eod`/`splits`/`div`), `listings`, `companies`, `class_share_counts`, `financial_facts` (`total_debt`, `cash`, `shares_outstanding`) | `trading_days`, `price_bars`, `price_bar_revisions`, `corporate_actions`, `listing_market_measures`, `company_market_measures`, `company_market_latest`, `price_coverage`, `listings.history_loaded_at`, `job_runs` | `market-rules@<v>` |
| `fx-daily` | Frankfurter | `fx_rates`, `job_runs` | `market-rules@<v>` |
| `universe-refresh` | as 002 + EODHD symbol list, one bulk last day, ≤ 40 candidate `eod` calls, SEC shares-outstanding frames, `company_market_latest` | as 002 + `listing_primary_changes`, `universe_run_changes`, the new `companies`/`listings` columns | `universe-rules@2.0.0` |
| `fundamentals-refresh` | as 002 + SEC Archives filing index and XBRL instances (selected filings) | as 002 + `class_share_counts`, derived `diluted_shares` facts | `fact-rules@1.3.0` |

## Environment (added)

| Variable | Secret | Required | Default | Purpose |
|---|---|---|---|---|
| `EODHD_MODE` | no | no | `replay` | `live` or `replay` (fixtures only, no network) |
| `EODHD_FIXTURES_DIR` | no | no | `tests/fixtures/eodhd` | |
| `EODHD_API_TOKEN` | **yes** | no | — | Missing in `live` → the price jobs end `SUCCEEDED` with `NO_PROVIDER_KEY` (FR-026), and the universe keeps 002's rules |
| `EODHD_DAILY_CALL_BUDGET` | no | no | `9000` | Upper bound per day for this worker, ≤ 10000 (validated) |
| `EODHD_CALL_RESERVE` | no | no | `300` | Left unspent by `prices-daily` for the weekly universe run |
| `EODHD_MAX_RPS` | no | no | `10` | Client-side throttle (EODHD allows ~1,000/min) |
| `FX_MODE` | no | no | `replay` | `live` calls Frankfurter |
| `FX_FIXTURES_DIR` | no | no | `tests/fixtures/frankfurter` | |

The token is sent only as a query parameter added in a request hook. It is never logged or
recorded (R-222). `EODHD_DAILY_CALL_BUDGET > 10000` → exit `2`.

## `prices-daily` steps

1. Load `market-rules.yaml`; record the version. No token in `live` → record `NO_PROVIDER_KEY`,
   exit 0.
2. Budget: `GET /api/user` → `remaining`; `allowed = min(remaining − reserve, budget)`. Every
   request goes through `CallBudget.spend(cost)`. If the next request would cross `allowed`,
   the job raises `BudgetReached`, which ends the run cleanly (step 8) after committing finished
   units.
3. Calendar: if `trading_days` is empty, one `eod` call for the reference symbol.
4. **Daily bulk** for each date in {trailing 5 trading days} ∪ {missed trading days since the
   last bulk date, up to 20}: bulk last day (100), then bulk splits and dividends for dates not
   yet read (100 each). Per date, in one transaction: upsert bars for known listings (insert
   new; on difference, write the revision and update, R-206); run checks; insert corporate
   actions; add the trading day. More than 20 missed days → mark affected listings
   `history_loaded_at = null`.
5. **Backfill** listings with `history_loaded_at IS NULL` (active companies first, by market
   cap or float desc): `eod` from `history_start`, `splits`, `div` (3 calls). One transaction per
   listing, then set `history_loaded_at`.
6. **Measures**: for each listing with new or changed bars, compute `listing_market_measures`
   for the new dates (all dates after a backfill; R-209). Then, for each affected company,
   compute `company_market_measures` for every trading day that has a listing measure but no
   company measure yet (R-210), and upsert `company_market_latest`. **Skip** a company that
   needs per-class counts while `class_facts_loaded_at` is null (analysis I1).
7. **Coverage**: replace `price_coverage` for affected listings.
8. Finish: counts (`fetched` = bars received, `rejected` = failed checks, `written` = rows
   inserted or updated), `provider_calls`, `outcome_detail` (`BUDGET_REACHED`, `OVER_HALF_BUDGET` or null). The run logs `bulk_latest_date`, the newest date the bulk download returned, so the first week can confirm the 01:30 UTC schedule (analysis G6).

Log events (JSON, as in 001): `eodhd_budget` (remaining, allowed), `eodhd_request` (path,
symbol or date, cost; never the token), `price_bar_corrected`, `price_bar_failed_check`,
`prices_daily_summary`.

## `fx-daily` steps

1. One request `GET /v1/{last stored date + 1 or history_start}..{today}?base=EUR&symbols=…`.
2. Insert rates (`ON CONFLICT DO NOTHING`). A differing published value → warning
   `fx_rate_changed`, not written.
3. Finish with counts. Frankfurter unreachable → `FAILED`, exit 1.

## `universe-refresh` changes (rules 2.0.0, R-205, R-213, R-214)

After 002's step 2 (tickers file) and before step 5:

- Fetch `exchange-symbol-list/US` (1 call) and keep `Common Stock` codes.
- Fetch the last 8 quarterly SEC frames of `dei:EntityCommonStockSharesOutstanding` (as for
  float) and one bulk last day (100 calls) → market cap estimates for non-members.
- Candidates = (estimate ≥ admission) ∪ (float ≥ admission) ∪ active companies.
- For new candidates that pass 002's rules: `eod` 90 days (1 call) → ADTV.

In each company's transaction: evaluate size and liquidity (R-214); mark listings missing from both the symbol list and the SEC file as delisted (R-205); reconcile listings (all
common classes, R-205); apply the primary rule (R-213); write `universe_run_changes` rows. When
EODHD is unavailable (no token, or the budget is spent), the run uses 002's rules and records
`outcome_detail` accordingly.

## `fundamentals-refresh` change: class-facts step (R-211)

After a company's facts load (same selection rule as 002, plus a new rules version), and only
for companies selected by `class_facts` in `fact-rules.yaml`: list the 10-K filings not yet read
(by `class_share_counts` or derived facts present), fetch each filing's `index.json` and
instance document (2 SEC requests), stream-parse it, and in the company's transaction insert
`class_share_counts` and derived `diluted_shares` rows, and set `companies.class_facts_loaded_at`.

## Recalculating company measures

```sh
python -m main recalculate-company-measures --cik 1326801 [--cik 1415404 ...] [--dry-run]
```

The one reviewed way to rewrite stored measures. Daily jobs never do it (R-206), so after a
rules fix changes how a company's market cap is worked out, its past days stay on the old rule
until this is run for it.

- **Lock:** holds the `prices-daily` advisory lock for the whole run. If `prices-daily` is
  running, it changes nothing and exits 1.
- **Per company:** deletes its `company_market_measures` rows and its `company_market_latest`
  row in one committed transaction, then writes them again from the first day with the same
  measure step `prices-daily` uses (step 6). Listing measures depend on prices only and are
  kept.
- **Interrupted:** a company left with no latest row is written from its first day by the next
  `prices-daily` run, so a stop between the two steps loses nothing.
- **Dry run:** reports the current values and changes nothing.
- **Not a job run:** nothing is written to `job_runs`. It logs `recalculation_started`, one
  `company_recalculated` per company (CIK, ticker, market cap, partial and assumed flags before
  and after, rows deleted and written), and `recalculation_finished`.
- **Exit codes:** 0 done; 1 the lock is held or the database failed; 2 bad arguments, bad
  settings or rule files, or a CIK that names no company (nothing is changed).
- **On the homelab:** run it as a Job built from the `prices-daily` CronJob's template, with
  the command replaced. Each run is recorded in `validation.md` (or the feature's equivalent):
  why, which companies, and the values before and after.

## Table access (extended test)

`test_table_access.py` gains: `prices-daily` and `fx-daily` write only their tables above, and no
job writes `users`, `jobs` or `fact_definitions`. `price_bars` is updated only through
`PriceBarRepository.replace_with_revision`.
