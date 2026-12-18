# Validation results: US universe and fundamentals

Recorded for T103 (quickstart §5, after deploy) and T104 (the 4-week watch, quickstart §6).
Dates: 2026-12-16 to 2026-12-18. All checks ran against the homelab deployment.

## Deployed versions

| Service | Image |
|---|---|
| backend | `hl-invest-backend:4-5304789` |
| frontend | `hl-invest-frontend:6-c79e9e5` |
| worker | `hl-invest-worker:14-878a324` (universe-rules 1.2.0, fact-rules 1.2.0) |

Getting the first runs through took three fixes after the release, all deployed:

| Fix | Why |
|---|---|
| worker #5 | The image didn't contain `rules/`, so the first universe run stopped before any SEC call |
| worker #6 | asyncpg's statement cache got the shared Postgres killed for lack of memory |
| worker #7 | Rules 1.1.0 from the live coverage probe: more lines, fallbacks, bank revenue, narrower BANK class, new core facts (research R-107, R-114) |
| worker #8 | Rules 1.2.0 from this validation: ExxonMobil listing override, JPMorgan's total-debt line, diluted shares from net income ÷ diluted EPS |

The frontend also had `/metrics` open without sign-in (frontend #4).

## Results

| Criterion | Result | Evidence |
|---|---|---|
| SC-001 count | **Pass** | 1,346 active companies after the first load (1,347 after the 2026-12-18 run admitted Photronics). Within 800–2,000 |
| SC-001 sample | **Pass, 30 of 30** after universe-rules 1.2.0 | 29 of 30 before: ExxonMobil was missing; see below |
| SC-002 | **Pass** after fact-rules 1.2.0 | Every fact meets the Phase 0 years. Before 1.2.0, JPMorgan long-term debt had 6 years against 18; see below |
| SC-003 | **Pass, 50 of 50** | Random stored values, each matched to the same concept, filing and period in SEC company facts |
| SC-004 | **Pass** | 0 stored facts without a filing, date or source. The 20,660 zero values are all reported zeros (preferred equity, goodwill impairment, buybacks…), none derived |
| SC-005 | **Pass** | Apple FY2009 revenue: as known on 2010-01-01 shows 36.5 B (10-K, filed 2009-10-27); on 2010-02-01 shows 42.9 B (10-K/A, filed 2010-01-25) |
| SC-006 | **Pass** | Re-run 2026-12-18: 1,339 companies unchanged, 0 rows. The 8 written were real changes: 6 companies filed a 10-K on 2026-12-17, 1 newly admitted, 1 reloaded with no new facts |
| SC-007 | **Pass** | Universe 2 min 58 s, fundamentals 6 min 1 s (full reload under 1.1.0; the first load took 10 min 38 s). Every SEC request answered 200; no `edgar_rate_limited` event |
| SC-008 | In progress | See T104 below |
| SC-009 | **Pass** | Signed in on the home network, 3 runs each: Companies list 357–450 ms, Apple's company page 837–1,021 ms, search 89–273 ms |
| SC-010 | **Pass** | 42 fact keys stored, all 42 have a Metrics guide entry |

### SC-001 sample

Members (20): Apple, Microsoft, Coca-Cola, Johnson & Johnson, Visa, JPMorgan, Berkshire Hathaway,
Alphabet, **ExxonMobil**, Walmart, Realty Income, Prologis, Chubb, Progressive, Bank of America,
Goldman Sachs, American Express, Coinbase, NextEra, Caterpillar.

- 19 are active with the expected type: banks (JPMorgan, Bank of America, Goldman Sachs, AmEx),
  REITs (Realty Income, Prologis), insurers (Berkshire, Chubb, Progressive), the rest general.
  Coinbase is general since universe-rules 1.1.0.
- **ExxonMobil (CIK 34088) is missing.** Its public float is in the CY2025Q2I frame
  (US$460B), but the SEC's `company_tickers_exchange.json` has no row for its CIK, so the worker
  never sees it as listed. Of 40 large companies checked by ticker, it is the only one missing.
  Its own submissions file and `company_tickers.json` have no ticker either. Fixed in
  universe-rules 1.2.0 with a listing override (XOM, NYSE), used only while the SEC lists no
  ticker for it. Since the 2026-12-18 run it is active: GENERAL, cyclical, 17 years of core facts.
- Caterpillar isn't flagged cyclical: SIC 3531 (construction machinery) isn't in the cyclical
  ranges of universe-rules. That follows the rules as written; whether it should be cyclical
  is a rules question.

Exclusions (10), none in the companies table: SPDR S&P 500 ETF and Invesco QQQ (funds), Ares
Capital (BDC), Toyota, ASML, TSMC, Novo Nordisk (20-F filers), Alexander's (below US$2B), a SPAC
(CIK 2040475).

Shopify was meant as an 11th exclusion as a Canadian company, but it is admitted. It has filed
10-Ks since fiscal 2024, and the SEC lists its country as US. That is right under the rules,
which exclude 20-F and 40-F filers, not Canadian companies as such.

### SC-002 years against the Phase 0 report

| Company | Result |
|---|---|
| Apple | All facts ≥ Phase 0 |
| Coca-Cola | All ≥ Phase 0 (pre-tax income 18 against 17) |
| Johnson & Johnson | All ≥ Phase 0 (operating income 19 against 5, net income 19 against 13) |
| Visa | All ≥ Phase 0. Diluted shares: 0, as in Phase 0 |
| JPMorgan | All ≥ Phase 0 (cash 11 against 4, operating income 19 against 0) **except long-term debt: 6 (2008–2013) against 18** |

JPMorgan's long-term debt: Phase 0 counted total `LongTermDebt` as long-term debt. The rules
define it as the non-current part, derived as total minus current portion, and fall back to
the total only when it can't be split. From 2013 JPMorgan reports its total as
`LongTermDebtAndCapitalLeaseObligationsIncludingCurrentMaturities` instead of `LongTermDebt`.
fact-rules 1.2.0 adds that line as a fallback, giving 18 years (2008–2025). total_debt no longer
adds the current portion to such a total.

Diluted shares for companies with several share classes: fact-rules 1.2.0 estimates them as net
income ÷ diluted EPS where no count is reported (marked F). Alphabet goes from 4 to 12 years.
**Still open: Visa (0 years) and Berkshire (8, basic-shares fallback).** Visa reports EPS only
per class and Berkshire only basic EPS for 2009–2013; the SEC's company facts leave per-class
figures out. Fixing them needs the full XBRL filings.

### Coverage after fact-rules 1.1.0

995 of 1,346 companies have 10 or more years of every core fact (662 under 1.0.1). Under
fact-rules 1.2.0 (2026-12-18): 1,000 of 1,348.

| Type | Companies | 10+ years |
|---|---|---|
| General | 1,107 | 801 |
| Bank | 89 | 77 |
| REIT | 80 | 63 |
| Insurance | 70 | 54 |

Of the 351 short, 254 have filings going back less than 10 years. 97 with a longer history are
short because of an unmapped line.

## T104: 4-week watch (SC-008)

The schedules run Sunday 02:00 UTC (universe) and 04:00 UTC (fundamentals). For each Sunday,
record start and finish, outcome, whether Data status showed the run within 1 minute of its
finish, and that neither job is flagged stale.

| Sunday | Universe | Fundamentals | On Data status within 1 min | Not stale |
|---|---|---|---|---|
| 2026-12-20 | | | | |
| 2026-12-27 | | | | |
| 2027-01-03 | | | | |
| 2027-01-10 | | | | |
