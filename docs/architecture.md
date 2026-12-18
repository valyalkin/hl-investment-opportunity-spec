# Architecture — the decisions that are expensive to change

*This page records only the system-wide decisions that every feature builds on. Each feature's
`plan.md` makes the detailed choices (tables, endpoints, libraries) inside these lines. The rules
behind them are in the [constitution](../.specify/memory/constitution.md); the investment logic
is in [approach.md](approach.md).*

Status: **draft**. Items marked *Open* are decided in the feature named next to them.

---

## 1. Services

```
  EDGAR · EODHD · FRED · Frankfurter
                 │  (scheduled pulls, record/replay cache in dev)
                 ▼
        ┌──────────────────┐   writes market data,      ┌──────────────┐
        │  worker (Python) │ ─ scores, candidates, ───▶ │   Postgres   │
        │  K8s CronJobs    │   job runs                 │ one database │
        └──────────────────┘                            └──────┬───────┘
                                                               │ reads all, writes user data
                                                        ┌──────┴───────┐
   browser ──▶ frontend (Next.js, `/`) ── server-side ─▶│ backend      │
               Auth0 session cookie       Bearer JWT    │ Kotlin, /api │
                                                        └──────────────┘
```

| Service | Repository *(proposed names)* | Owns |
|---|---|---|
| Frontend | `hl-invest-frontend` | UI only. Calls the backend from the server with the user's Auth0 token |
| Backend | `hl-invest-backend` | The HTTP contract (OpenAPI), user data, the database schema (Flyway) |
| Worker | `hl-invest-worker` | Pulling data from providers, normalising it, computing every score and valuation |

- **All financial calculations live in the worker.** Scores, valuations, drawdowns and rankings
  are computed once, in Python, covered by golden tests, and stored with their inputs. The backend
  serves stored results and MUST NOT recompute them; it only filters, sorts, paginates and
  converts currency for display.
- **The worker has no user-facing API.** The backend learns about worker output only through the
  database (including a `job_runs` table it can show on a status page).
- *Open (001):* hostname, e.g. `invest.<your-domain>`, and the hl-helm chart name.

## 2. Data ownership in the shared database

One Postgres database; one schema owner: **Flyway migrations in the backend repository**. A
feature that needs a new worker table adds its migration to the backend first.

| Area | Written by | Examples |
|---|---|---|
| Reference & market data | worker | companies, listings, financial facts, prices, FX rates, macro series |
| Computed results | worker | quality scores, valuations, regime readings, daily candidates |
| Operations | worker | job runs (start, end, status, counts, rule-set version) |
| User data | backend | watchlists, journal entries, decisions, user settings |

The worker never writes user data; users never write market data.

## 3. Identity of companies and securities

- **Company (issuer)**: internal UUID; SEC CIK when it has one; country; reporting standard
  (`US_GAAP`, `IFRS`); scorecard model (`GENERAL`, `BANK`, `INSURANCE`, `REIT`, from the SIC code
  plus a versioned exceptions list) and a `cyclical` flag (excluded from scoring at first, see
  approach Step 3.3). Companies that leave the universe are marked inactive with a reason, never
  deleted.
- **Listing (security)**: internal UUID; exchange as ISO 10383 MIC (`XNYS`, `XNAS`, `XTSE`,
  `XSES`, `XHKG`) + ticker; trading currency; belongs to one company.
- A company listed twice (e.g. a Canadian bank on TSX and NYSE) is **one company with two
  listings**. One listing is marked primary and is used for price-based analysis in its own
  currency. In 002 each US company has one listing: the first NYSE/Nasdaq ticker the SEC lists
  for it; other share classes are added in 003, which also makes the most-traded class primary.
- Tickers change and are reused; they are attributes, not keys.

## 4. Point-in-time storage

- **Financial facts** are stored one value per row: company, normalised metric
  (`revenue`, `operating_income`, …), period (start, end, fiscal year/quarter), value, unit and
  currency (as reported, never converted), the source concept (XBRL tag), the provider
  (`EDGAR`), the filing (accession number, form type) and its **filed date**, and when we
  retrieved it. Fiscal year = the period-end year, or the year before for January–May year ends.
- **Restatements add rows, never overwrite.** "What was known on date D" = for each metric and
  period, the latest fact filed on or before D. Every calculation uses this view. Each row is
  marked `ORIGINAL`, `RESTATEMENT` or `SPLIT` (a share count re-stated for a stock split).
- **Metric mapping** (normalised metric → ordered list of XBRL concepts, per taxonomy, with
  fallbacks such as pre-tax income for missing operating income) is versioned configuration in
  the worker, as Phase 0 showed labels differ by company and over time: `rules/fact-rules.yaml`
  (facts, concepts, checks, core facts per scorecard) and `rules/universe-rules.yaml` (filters,
  size thresholds, classification) in `hl-invest-worker`. Every run records both versions. The
  facts' plain-language meanings are in [metrics.md](metrics.md) and the app's Metrics guide.
- **Prices**: daily bars per listing, in the listing's currency, with source and retrieval time.
  *Open (003):* whether to store raw prices plus split/dividend adjustment factors or provider-
  adjusted prices; it must allow point-in-time reconstruction.
- Missing or failed-validation values are stored as **flagged gaps**, never zero.

## 5. Rule sets and reproducibility

- Thresholds, weights and model choices for scoring live in a **versioned rule-set file** in the
  worker repository (semantic version; the run also records the git commit).
- Every computed row stores `as_of` (the date it describes) and `rule_set_version`.
- Changing a rule creates a new version. Old results are kept, so the journal can always show
  what the system said at the time and why.

## 6. Currencies

- Every amount is stored in its **native currency** with an ISO 4217 code, as an exact decimal.
- A company is compared with **its own history in its own currency** (approach Step 1).
- Conversion is for display only, into the user's **base currency** (a user setting; *Open (001):*
  default, e.g. CAD), using daily ECB reference rates from Frankfurter. Every converted amount
  states the rate date.

## 7. Scheduling and providers

| Job | Source | Frequency *(times decided per feature)* |
|---|---|---|
| Fundamentals | SEC EDGAR company facts | Weekly, plus after new filings |
| Insider trades and events | SEC EDGAR Form 4 / 8-K | Daily |
| Prices | EODHD end-of-day | Daily, after the markets close |
| Market stress | FRED | Daily |
| FX | Frankfurter (ECB) | Daily |
| Quality scores | computed | Weekly, after fundamentals |
| Regime, opportunity scan, valuation | computed | Daily, after prices |

- Each job is a CronJob with `concurrencyPolicy: Forbid`; jobs are idempotent and safe to re-run.
  In hl-helm they are entries of the `hl-invest` chart's `worker.jobs` list (name, schedule,
  deadline, memory), sharing the image, environment and secrets under `worker:`. Universe refresh
  runs Sunday 02:00 UTC and fundamentals refresh Sunday 04:00 UTC.
- Provider credentials come from Vault as environment variables: `SEC_USER_AGENT` (contact
  string required by the SEC), `EODHD_API_TOKEN`, `FRED_API_KEY`.
- Development and tests use **recorded responses** (record/replay cache) and synthetic price
  series, never live calls.

## 8. Universe, in stages

Following [strategy-improvements.md §8](strategy-improvements.md):

1. **US** (NYSE, Nasdaq): full fundamentals from EDGAR.
2. **Canada**: companies that file with the SEC (us-gaap or ifrs-full, ~10 years for IFRS).
3. **Singapore and Hong Kong**: price-only watchlist until a paid fundamentals feed is justified.

## 9. Open questions, and where they get decided

| Question | Decided in |
|---|---|
| Hostname, chart name, repository names, default base currency | 001 |
| Universe filters and primary listing: public float ≥ US$2B to admit, dropped after two annual floats below US$1B; first SEC-listed ticker as primary (002). Liquidity filter and most-traded class as primary | 003 |
| Raw vs adjusted price storage; EODHD plan tier (pending Phase 0 check) | 003 |
| Which [strategy-improvements](strategy-improvements.md) proposals are adopted (quality trend metrics §5, tiered margin of safety §3, parking spot §1) | 004, 007, 009 |
| Python data-access library and project layout | the Python development skill |
