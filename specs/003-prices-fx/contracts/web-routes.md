# Contract: hl-invest-frontend changes in 003

**Feature**: `003-prices-fx`. Extends [002 web-routes.md](../../002-us-universe-fundamentals/contracts/web-routes.md).
Gating, metadata, `noindex` and error boundaries are unchanged. Research: R-216, R-218.

## Pages

| Path | Changes | Backend calls | Spec |
|---|---|---|---|
| `/companies` | New columns: latest close (with date), drawdown (%), market cap (with "partial" marker), EV (value, "n/m" for banks and insurers, "—" with reason when unavailable), ADTV. Converted amounts appear under the native ones when base ≠ USD, with "@ rate, date (ECB)" on hover. New sorts: drawdown, market cap, EV; the **default stays name**. Notes "Below size threshold (kept)" and "Below liquidity threshold (kept)" with the since-date. Market-data-unavailable banner when no company has `market` | `GET /api/v1/companies` | US1, US2, US4, FR-020 |
| `/companies/[companyId]` | **Price section** above the facts table: close and date, 52-week high and date (or "high since listing (N weeks)"), drawdown with formula tooltip and the fixed note "A fall in price says nothing about value on its own", market cap (inputs and share-count date on hover; "partial: unlisted class not counted"), EV with inputs or reason, ADTV, stale badge, source and retrieval time; `<PriceChart>`; **Listings** panel (every class, primary marked with reason, primary history). The as-of picker (`?asOf=`) now also drives the price section and chart, with the note "Prices by trading date; may include later provider corrections" when not today. Facts table share rows show `adjustedValue` with an **S+** marker ("Adjusted to <asOf> basis: <splits>") and the as-filed value in the disclosure; `shareClassBasis` shown as "in Class A equivalents" | `getCompany`, `getCompanyFacts`, `getCompanyMarketMeasures?asOf`, `getListingPrices?range&basis&asOf` (primary listing), `listMetrics` | US1–US4, FR-007a, FR-015, FR-020 |
| `/settings` (new, protected) | Base currency radio (USD, CAD); saves with `PATCH /api/v1/users/me` via a server action, then revalidates. Linked from the navigation | `PUT /api/v1/users/me` (read), `PATCH /api/v1/users/me` | US4, FR-018 |
| `/data-status` | Job panels show `outcomeDetail` ("Stopped at the daily call budget: continues next run", "No price provider key: market data unavailable") and `providerCalls`. New **Prices** section: counts from `coverage.prices`, latest trading day, FX latest rate date and stale flag; tabs `?priceIssue=STALE|GAPS|FAILED_BARS|CORRECTIONS|SPLIT_MISMATCH|HISTORY_LOADING|NOT_IN_PRICE_PROVIDER`. New **Universe review** section: changes of the latest universe run grouped by kind (`?changeKind=`), each with rule, measured value vs threshold, since-date; never-admitted companies are plain text (not links) | `listJobs`, `getCoverage`, `listCoverageListings`, `listUniverseChanges` | US2, US5, FR-014, FR-021 |
| `/metrics` | New "Market" group, rendered from the API like the others | `listMetrics` | FR-023 |

Navigation: **Home**, **Companies**, **Data status**, **Metrics guide**, **Settings**,
**Sign out**. `robots.ts` disallows `/settings`.

## `<PriceChart>` (R-218)

- Server component that renders an inline SVG with a `viewBox`, so it scales to the container
  width. A polyline of closes, a dashed horizontal line at the 52-week high, split markers
  (vertical line plus the label "4:1 split"), and Y-axis ticks in the listing currency.
- Controls are links that change `?range=` (1Y, 5Y, 10Y, MAX) and `?basis=` (Adjusted, As
  traded). With `basis=AS_TRADED` a caption explains the steps at splits.
- A client island (`price-chart-hover.tsx`) shows date, close and drawdown from the high under
  the pointer. Arrow keys move the same read-out when the chart has focus. A visually hidden
  `<table>` summary (first, last, high, low, splits) is there for screen readers.
- Empty states: "Price history loading" (listing `historyStatus = LOADING`), "Not covered by the
  price provider", "Market data unavailable" (no measures and the job reported
  `NO_PROVIDER_KEY`).

## Formatting

- Drawdown: percentage with 1 decimal and a minus sign (`−32.1%`), never colour only.
- Prices: 2 decimals (4 under 1.00). Market cap, EV, ADTV: compact (`3.66 T`, `412 M`). Converted
  amounts get the currency code (`CAD 5.02 T`).
- Every amount links its inputs (tooltip on hover and focus, `aria-describedby`).

## `<NotAdviceNotice>`

Unchanged text. It now also appears in the price section of `/companies/[id]` (FR-024; it was
already on the page) and on `/data-status` above the universe review list.

## Generated types

`contracts/api.yaml` is re-copied from the backend after its 003 changes, then
`pnpm generate:api`. No hand-written API types.
