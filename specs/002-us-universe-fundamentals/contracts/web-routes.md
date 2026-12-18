# Contract: hl-invest-frontend routes added in 002

**Feature**: `002-us-universe-fundamentals`. Extends
[001 web-routes.md](../../001-platform-foundation/contracts/web-routes.md); gating, SDK routes,
error boundaries and health routes are unchanged. Research: R-118.

## Pages

| Path | Access | Renders | Backend calls | Spec |
|---|---|---|---|---|
| `/companies` | Protected | `<NotAdviceNotice>`; search box (`q`), filters (exchange, scorecard type, cyclical, status) and sort, all in the URL; table: name (link), primary ticker with exchange, sector, scorecard badge, cyclical badge, public float (compact, with "as of" date; "Size unknown" badge; "Below size threshold (kept)" note when `sizeBuffer`), years available, status (inactive: reason + since). Pagination. Empty states: "No companies loaded yet — see Data status" when the universe job never succeeded; "No companies match" for a filtered empty result | `GET /api/v1/companies`; `GET /api/v1/jobs` (only to choose the empty-state text) | FR-007, FR-026, US1 |
| `/companies/[companyId]` | Protected | `<NotAdviceNotice>`; header (name, primary ticker with exchange, former tickers, sector + SIC, scorecard, cyclical, status banner if inactive, fiscal year end, public float, link to the SEC filing list); "As known on" date picker (`?asOf=`) with "Today" reset and a visible note when not today; facts table (below) | `GET /api/v1/companies/{id}`, `GET /api/v1/companies/{id}/facts[?asOf]`, `GET /api/v1/metrics` | FR-013–FR-015, FR-026, US2 |
| `/metrics` | Protected | Metrics guide: groups in docs/metrics.md order; each entry has `id="<key>"`, name, meaning, "What it feeds", scorecard badges, "optional" note; a short "How to read this" intro (facts are reported numbers; gaps are never zero) | `GET /api/v1/metrics` | FR-022, US4 |
| `/data-status` | Protected | 001's job panels (now three jobs; each panel shows `ruleSetVersion` when set) + **Coverage** section: active companies, companies with 10+ years of core facts, stale, size unknown; "Most missing facts" table (top 10 of `gapsByFact`, fact names linked to the guide); drill-down tabs `?issue=SHORT_HISTORY|GAPS|STALE|SIZE_UNKNOWN` listing companies (linked) with min core years, gaps, last fiscal year end, last annual filing. "No data loaded yet" when `loaded == false` | `GET /api/v1/jobs`, `GET /api/v1/coverage`, `GET /api/v1/coverage/companies?issue=` | FR-020, FR-021, US3 |

Metadata: titles `Companies · HL Invest`, `<Company name> · HL Invest`, `Metrics guide · HL Invest`;
all `robots: noindex`; `robots.ts` disallows `/companies` and `/metrics` as well (FR-027).
Navigation (protected layout): **Home**, **Companies**, **Data status**, **Metrics guide**,
**Sign out**. An unknown or malformed `companyId` renders the not-found page (backend `404` or
`400`).

## Facts table: display rules

- Rows = facts, grouped by statement group in guide order; facts that are not applicable to the
  company's scorecard and have no values are hidden behind a "Show all facts" toggle.
- Columns = `periods` newest first, headed `FY<year>`; when the company's year does not end in
  December the header adds the period ("FY2024 (Feb 2024 – Jan 2025)"); transition periods are
  labelled "Transition (<start> – <end>)".
- First column sticky; table scrolls horizontally; the header row is sticky.
- Fact name: a link to `/metrics#<key>`, with a tooltip showing `shortMeaning` on hover **and**
  keyboard focus (`aria-describedby`).

| Cell `status` | Shown |
|---|---|
| `VALUE` | Compact number with unit (`391.0 B`, `15.41 B sh`, `6.08 USD/sh`); a **F** marker when `fallback`; an **R** marker when `restated`; an **S** marker when `splitAdjusted` ("Adjusted for a stock split (×<ratio>) in a later filing"). Activating the cell opens a disclosure: exact value, currency/unit, concept, "fallback for <fact>" if any, "filled from a secondary line (most years use <primaryConcept>)" when the concept differs from the row's `primaryConcept`, "derived from <concepts>" if derived, form, accession number, filed date, period dates, link to the filing; and, when restated or split-adjusted, each earlier value with its filing, its change kind and, for splits, the ratio |
| `GAP` | An em-dash in a hatched cell with a text label (`Not reported`, `No mapped line`, `Failed check: <check>`), never `0`; the disclosure shows the raw value and filing for failed checks |
| `UNKNOWN_AS_OF` | "Not known on <asOf>" (muted) |

Markers carry text or `aria-label`, not colour only (jsx-a11y). Negative values use a minus sign,
not colour only.

## `<NotAdviceNotice>`

A non-dismissable banner at the top of `/companies` and `/companies/[id]`: "Decision support, not
financial advice. Figures are as reported to the SEC and may contain errors; check the linked
filing." (Constitution II, FR-026).

## Generated types

`contracts/api.yaml` is copied from the backend after its 002 changes and `pnpm generate:api`
regenerates `app/lib/api-schema.d.ts` (001 R-011 pattern). No hand-written API types.
