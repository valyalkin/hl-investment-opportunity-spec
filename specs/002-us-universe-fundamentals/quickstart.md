# Quickstart: validating US Universe and Fundamentals

**Feature**: `002-us-universe-fundamentals` | Builds on
[001 quickstart](../001-platform-foundation/quickstart.md) (local setup, Auth0 test tenant,
deploy pipeline). This guide lists only what is new and how to prove the feature works.

## 1. Prerequisites

- 001 running locally (Postgres via the backend's `compose.yaml`, backend, frontend, worker).
- Each service repo on branch `002-us-universe-fundamentals` (research R-101).
- For recording fixtures only: a contact string for `SEC_USER_AGENT`
  (`"HL Invest you@example.com"`). Nothing else in this guide calls the SEC.

## 2. Gates (every touched repo)

| Repo | Command | Must show |
|---|---|---|
| hl-invest-backend | `./gradlew check` | Green; migrations V3–V5 + `R__fact_definitions` validate; Kover ≥ 80/75, 75 per package |
| hl-invest-worker | `make sync-schema && make check` | Green; ruff, `mypy --strict`, pytest incl. integration on the Flyway schema; coverage ≥ 90% line+branch, 80% per package |
| hl-invest-frontend | `pnpm generate:api && pnpm typecheck && pnpm lint && pnpm test` | Green; Playwright specs `companies`, `company-facts`, `metrics-guide`, `data-coverage` pass |
| hl-helm | `helm template charts/apps/hl-invest -f charts/apps/hl-invest/ci/default-values.yaml` | Three CronJobs, each with `concurrencyPolicy: Forbid` and its own schedule and memory |

## 3. Local end-to-end on recorded data

```bash
# worker, replay mode (default): no network calls
make run JOB=universe-refresh
make run JOB=fundamentals-refresh
make run JOB=fundamentals-refresh     # second run: idempotency
```

Expected:

1. First universe run `SUCCEEDED`; `universe_summary` shows the fixture companies added; the SPAC,
   BDC, 20-F filer and below-threshold fixtures are not admitted.
2. First fundamentals run `SUCCEEDED` with facts inserted; second run: `companiesLoaded = 0`,
   `factsInserted = 0` (nothing new), outcome `SUCCEEDED` (SC-006).
3. In the app (`http://localhost:3000`), signed in:
   - **Companies** lists the fixture companies once each; Alphabet shows only GOOGL and
     JPMorgan only JPM (no preferred, note or fund tickers); search "googl" finds Alphabet (search matches a whole ticker or part of a name); the
     notice is visible (US1).
   - **Apple** company page: years newest first, values with provenance; the filing link opens
     the SEC archive folder (US2-AS1/2).
   - **Johnson & Johnson**: operating income cells carry the **F** marker naming pre-tax income
     (US2-AS3).
   - **JPMorgan**: cost of revenue is hidden as not applicable; a missing applicable fact shows a
     labelled gap, never `0` (US2-AS4).
   - **Restatement fixture**: the restated cell shows **R** and its earlier value; with
     **As known on** set before the restating filing, the original value is shown (US2-AS5/6,
     SC-005).
   - **Data status**: three jobs with `ruleSetVersion`; Coverage shows counts; the short-history,
     gaps and stale lists contain the expected fixture companies (US3).
   - **Metrics guide**: every fact on the company page has an entry; clicking a fact name opens
     it; hover and keyboard focus show the one-line meaning (US4).

## 4. Recording fixtures (operator, rarely)

```bash
SEC_USER_AGENT="HL Invest you@example.com" uv run python scripts/record_edgar.py
git diff --stat tests/fixtures/edgar
```

Re-run only when adding fixture companies or new concepts; review the diff, then run
`make check`. The script respects the same 8 requests/second limit. The frames assumption
(research R-102) was confirmed live on 2026-12-11; the script prints the frame counts again so a
change at the SEC is noticed.

## 5. After deploy (homelab)

1. Vault: `kv/apps/hl-invest/worker` has `sec_user_agent` (deployment.md).
2. Start the first runs by hand (deployment.md "Rollout order"), then check with
   `homelab:hl-deploy-status`.
3. Check:
   - Universe run `SUCCEEDED` in under 1 hour; active companies between 800 and 2,000 (SC-001);
     note the count in `validation.md`.
   - Fundamentals run `SUCCEEDED` in under 1 hour (SC-007); the worker log shows no
     `edgar_rate_limited` event.
   - Hand-check the 30-company universe sample (SC-001) and 50 random values against their
     filings (SC-003); record results in `validation.md`.
   - The Phase 0 US companies have at least the Phase 0 report's years per fact (SC-002).
   - Companies list and a company page load in under 2 s; search under 1 s (SC-009).
4. Re-run both jobs by hand: no new rows (SC-006).

## 6. Observation

For 4 consecutive weeks (SC-008): each Sunday both jobs run without action, appear on Data
status within 1 minute of finishing, and neither is flagged stale. Record dates in
`validation.md`.
