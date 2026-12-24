# Quickstart: validating Prices and FX

**Feature**: `003-prices-fx` | Builds on
[002 quickstart](../002-us-universe-fundamentals/quickstart.md). This guide lists only what is
new and how to prove the feature works.

## 0. Before any worker code: the Phase 0 EODHD check (task T001)

docs/roadmap.md requires it before 003 starts. Run it with the operator's key against the sample
in research R-223, save the report to `docs/reports/eodhd-coverage-<date>.md`, and confirm
every **[verify P0]** item in [research.md](./research.md):

| Item | How | If it differs |
|---|---|---|
| History from 2007 on this plan | `eod` for KO, AAPL, JPM from 2007-01-01 | Move `history_start`; note SC-001 impact |
| OHLC raw vs split-adjusted | AAPL close 2020-08-28 vs 2020-08-31 (≈ ×4 drop if raw) | Loader un-adjusts (R-202) |
| Bulk last day available, its cost | One bulk call; compare `/api/user` `apiRequests` before and after | Per-listing fallback (R-204) |
| Bulk splits and dividends | `type=splits` / `type=dividends` for 2020-08-31 | Per-listing on Saturdays (R-204) |
| `/api/user` is free | Call twice; `apiRequests` unchanged | Count it in the budget |
| Security type strings | `exchange-symbol-list/US` rows for GOOG, GOOGL, BRK-A, BRK-B, FOX, FOXA, NWS, NWSA, JPM-PC, AMJB | Update `listings.security_types` |
| Plan's monthly cost | Operator's EODHD account | Record it in plan.md "Recurring cost" |

The check uses about 310 calls (each bulk request costs 100). Update research.md and plan.md
with what it shows before task T010 (the EODHD client).

**Done 2026-12-21** (`docs/reports/eodhd-coverage-2026-12-21.md`): every item matched the
documentation, so no fallback applies. Script: `phase0/src/phase0/eodhd_003_check.py`
(`uv run eodhd-003-check`).

## 1. Prerequisites

- 002 running locally; each service repo on branch `003-prices-fx`.
- Recording fixtures only: `EODHD_API_TOKEN` and `SEC_USER_AGENT` in the shell. Nothing else in
  this guide calls a provider.

## 2. Gates (every touched repo)

| Repo | Command | Must show |
|---|---|---|
| hl-invest-backend | `./gradlew check` | Green; V6–V8 and `R__fact_definitions` validate; Kover ≥ 80/75, 75 per package; FX conversion and split-basis golden tests pass |
| hl-invest-worker | `make sync-schema && make check` | Green; golden tests in [rule-files.md](./contracts/rule-files.md); budget, idempotency, correction and table-access integration tests; coverage ≥ 90 / 80 per package; no fixture contains `api_token=` |
| hl-invest-frontend | `pnpm generate:api && pnpm typecheck && pnpm lint && pnpm test` | Green; Playwright `company-prices`, `companies-market-columns`, `settings-base-currency`, `data-status-prices` pass |
| hl-helm | `helm template … -f ci/default-values.yaml` | Five CronJobs, `Forbid`, schedules and deadlines as in [deployment.md](./contracts/deployment.md) |

## 3. Local end-to-end on recorded data

```bash
make run JOB=fx-daily
make run JOB=universe-refresh        # rules 2.0.0: all common classes as listings (float fallback)
make run JOB=fundamentals-refresh    # class counts (Visa, Berkshire, Alphabet fixtures)
make run JOB=prices-daily            # backfill + bulk + measures (complete market caps)
make run JOB=universe-refresh        # now on market cap and liquidity
make run JOB=prices-daily            # third run: idempotency
EODHD_DAILY_CALL_BUDGET=450 make run JOB=prices-daily   # budget test: stops at 400 calls
```

Expected:

1. Third `prices-daily`: `written = 0` apart from the trailing re-read finding nothing (SC-008).
   The budget run ends `SUCCEEDED` with `outcome_detail = BUDGET_REACHED`, and the following
   run finishes the work without duplicates (FR-027).
2. In the app, signed in:
   - **Apple**: price section with close, 52-week high and drawdown. The 1Y/5Y/MAX chart has no
     step at 2020-08-31, and a "4:1 split" marker; **As traded** shows the step. Drawdown equals
     close ÷ high − 1 by hand (US1, SC-002, SC-003). The note "a fall in price says nothing about
     value" is visible.
   - **Synthetic young listing**: "high since listing (N weeks)". **Synthetic halted listing**:
     stale badge with the last price date. **Bad tick fixture**: not on the chart; listed on
     Data status.
   - **Alphabet**: listings GOOGL (primary, "most traded") and GOOG; market cap includes class B
     through the conversion rule; EV shown with inputs. **Berkshire**: BRK-A and BRK-B. **JPMorgan**:
     no preferred listings; EV "not meaningful (bank)" (US2, SC-005, SC-013).
   - **NVIDIA** facts: diluted shares FY2015–2024 on one basis (S+ marker); with As known on
     2024-01-01 the old basis returns (US3, SC-003). **Visa**: ≥ 10 years of diluted shares
     marked "Class A equivalents" (SC-004).
   - **As known on 2020-03-23** on any page: the chart ends there; close, high, drawdown, market
     cap and EV are for that day; the trading-date note is visible (FR-007a).
   - **Companies**: opens sorted by name; sorting by drawdown works; companies without market
     data come last.
   - **Settings** → CAD: header and list amounts show CAD with rate and date; the facts table,
     drawdown and chart are unchanged; back to USD removes them (US4, SC-007).
   - **Data status**: `prices-daily` and `fx-daily` panels with calls used; Prices section counts;
     Universe review lists the thin fixture under `NOT_ADMITTED / LIQUIDITY` and the
     below-threshold fixture under `KEPT_BELOW_SIZE` with its since-date (US5, FR-014).

## 4. Recording fixtures (operator, rarely)

```bash
read -rs EODHD_API_TOKEN && export EODHD_API_TOKEN
make record-eodhd                                          # ~960 calls
uv run python scripts/record_frankfurter.py
SEC_USER_AGENT="HL Invest you@example.com" make record-edgar ARGS=--instances
git diff --stat tests/fixtures
grep -r "api_token" tests/fixtures && echo "LEAK" || echo ok
```

## 5. After deploy (homelab)

1. Storage check and Vault key (deployment.md), then the rollout order.
2. `prices-daily` by hand until Data status shows `historyLoading = 0` (expect 1–2 days); check
   `providerCalls` never exceeds 10,000 a day (SC-012).
3. Check and record in `validation.md`:
   - ≥ 98% of active primary listings have a bar for the last trading day and ≥ 10 years (or
     since listing) (SC-001).
   - 30 listings and dates against a public source, within 0.5% (SC-002).
   - The 5 splits in SC-003, the multi-class sample (SC-005), Visa and Berkshire (SC-004), and
     10 EV values (SC-013).
   - The first 2.0.0 universe run's change list: count by kind, and hand-check 10 (SC-006).
   - 20 converted amounts against ECB rates (SC-007).
   - Company page with chart < 2 s; drawdown sort < 1 s (SC-010).
   - Every new measure has a Metrics guide entry (SC-011).
4. Re-run `prices-daily` and `fx-daily`: no changed rows (SC-008).

## 6. Observation (4 weeks)

Each trading day: prices and drawdown are in the app by 06:00 UTC (≥ 95% of days, SC-009), and
neither new job is stale. Each Sunday: universe review list checked. Record in `validation.md`.
