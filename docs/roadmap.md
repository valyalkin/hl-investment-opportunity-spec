# Roadmap

*The order in which features are specified and built. Each row becomes one Spec Kit feature
(`specs/NNN-name/`), started with `/speckit-specify`. Each is a user-visible, deployable
increment (constitution Principle I). Update the status column as features ship.*

Sources: [approach.md](approach.md) (pipeline steps), [strategy-improvements.md](strategy-improvements.md)
(US first, journal and benchmark from day one), [architecture.md](architecture.md),
[metrics.md](metrics.md) (the financial facts and what each one feeds).

## MVP — rule-based pipeline, US first

| # | Feature | What you can see when it's done | Approach step | Status |
|---|---|---|---|---|
| 001 | Platform foundation | Sign in; the frontend, backend and worker skeleton are deployed to the homelab; a no-op worker job runs on schedule and its last run shows on a status page | — | Done (2026-12-09) |
| 002 | US universe and fundamentals | A companies list (US, filtered by size; liquidity moves to 003; deduplicated) and a company page with 10+ years of financial facts; a Metrics guide page explains each fact ([metrics.md](metrics.md)); the data status page shows coverage, gaps and stale data | 1, 2 | Done (2026-12-18); 4-week watch of the weekly jobs until 2027-01-10 ([validation](../specs/002-us-universe-fundamentals/validation.md)) |
| 003 | Prices and FX | Price history and drawdown from the 52-week high on each company page; amounts shown in your base currency. Also from 002: the liquidity filter, split-adjusted share series, per-class diluted shares from the full XBRL filings (Visa, Berkshire), other share classes as listings, and the most-traded class as primary | 2, 5.1 | Not started |
| 004 | Quality scoring | The "wonderful companies" list with each score's inputs, rule-set version and the scorecards (general, banks, insurers, REITs; decide utility thresholds; see metrics.md "Known limits") | 3 | Not started |
| 005 | Market mood | The fear panel: index drawdown, VIX, high-yield spread, breadth | 4 | Not started |
| 006 | Opportunity scan | Daily candidates: wonderful companies that fell, how cheap vs their own history, market vs company share of the decline; every flagged candidate is recorded automatically | 5 | Not started |
| 007 | Valuation and margin of safety | Intrinsic value range, reverse DCF and margin of safety on each candidate; ranked candidate table | 7, 8 | Not started |
| 008 | Insider and buyback signals | Insider buying and buybacks on candidates, as a ranking bonus | 6 | Not started |
| 009 | Journal and benchmark | Record decisions with the written pre-buy checklist; track flagged candidates and your decisions at 6/12/36 months against an index ETF | 10, 11 | Not started |

## Planned data extensions

- **Quarterly facts and trailing-twelve-month values arrive with 006.** 002 loads annual facts
  only, so in a panic the newest figures can be up to ~15 months old. 006 adds 10-Q facts and
  TTM earnings and cash flow for "cheap vs its own history"; `financial_facts.period_kind` gains
  `QUARTER` and the API's period kind gains a value in that feature's migration and contract
  (planned, not a surprise).
- **Split history arrives with 003** (price provider); per-share series are computed
  split-adjusted from then on (002 labels split adjustments, research R-110).

## After the MVP

| Feature | Notes |
|---|---|
| Canada | SEC-filing Canadian companies (us-gaap and IFRS), TSX listings |
| Alerts | Notifications for high-conviction candidates |
| Backtest | Rules fixed first, tested on 2009–2026 point-in-time data (strategy-improvements §11) |
| AI analysts | Only on daily candidates; only if the journal shows it helps (strategy-improvements §9) |
| Singapore and Hong Kong | Price-only watchlist first; fundamentals when a paid feed is justified |

## Before starting 003

- ~~Finish the Phase 0 EODHD coverage check (`../hl-investmetment-advice/phase0`) and save its
  report in [`reports/`](reports/).~~ Done 2026-12-21:
  [`eodhd-coverage-2026-12-21.md`](reports/eodhd-coverage-2026-12-21.md).
