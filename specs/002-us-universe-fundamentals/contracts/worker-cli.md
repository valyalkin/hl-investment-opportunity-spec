# Contract: hl-invest-worker jobs added in 002

**Feature**: `002-us-universe-fundamentals`. Extends
[001 worker-cli.md](../../001-platform-foundation/contracts/worker-cli.md): the command, run
lifecycle (lock, orphan sweep, `RUNNING` → `SUCCEEDED`/`FAILED`), exit codes, signal handling and
log format are unchanged. Research: R-102 … R-112, R-120.

## Command

```text
python -m main run universe-refresh
python -m main run fundamentals-refresh
```

Locally: `make run JOB=universe-refresh` (replay mode by default).

| Job | Reads | Writes | `rule_set_version` |
|---|---|---|---|
| `universe-refresh` | EDGAR tickers file, `EntityPublicFloat` frames (8 quarters), `submissions` for size candidates | `companies`, `listings`, `listing_ticker_history`, `job_runs` | `universe-rules@<version>` |
| `fundamentals-refresh` | `companies` (active), EDGAR `companyfacts` for companies needing a load | `filings`, `financial_facts` (insert only), `fact_gaps`, `company_coverage`, `companies.facts_loaded_*`, `job_runs` | `fact-rules@<version>` |

## Environment (added)

| Variable | Secret | Required | Default | Purpose |
|---|---|---|---|---|
| `EDGAR_MODE` | no | no | `replay` | `live` calls SEC EDGAR; `replay` serves `EDGAR_FIXTURES_DIR` files and never touches the network |
| `EDGAR_FIXTURES_DIR` | no | no | `tests/fixtures/edgar` | Replay source |
| `SEC_USER_AGENT` | **yes** | yes when `live` | — | `"<app name> <contact email>"`; validated to contain `@`; never logged |
| `EDGAR_MAX_RPS` | no | no | `8` | Must be ≤ 10 (validated) |
| `EDGAR_MAX_IN_FLIGHT` | no | no | `4` | |
| `RULES_DIR` | no | no | `rules` | Location of `universe-rules.yaml` and `fact-rules.yaml` |

Invalid values (e.g. `EDGAR_MAX_RPS=12`, `live` without `SEC_USER_AGENT`, a rule file failing
validation) → exit `2` before connecting, message naming the variable or rule path.

## `universe-refresh` steps

1. Load `universe-rules.yaml`; record `rule_set_version`.
2. Fetch the tickers file; keep rows on the configured exchanges whose ticker matches no excluded
   pattern; group by CIK (SEC order kept).
3. Fetch the last 8 quarterly `EntityPublicFloat` frames; take each CIK's latest USD value.
4. Size candidates = listed CIKs with float ≥ threshold, plus every currently `ACTIVE` company
   (so drop-outs are detected and size-unknown is flagged).
5. For each candidate (rate-limited, concurrent up to the in-flight cap): fetch `submissions`,
   evaluate rules (research R-105), classify (R-107), then in **one transaction per company**:
   upsert the company, upsert its single primary listing and ticker history (R-106), set
   `latest_annual_accession`.
6. Finish: counts and the detail log line.

## `fundamentals-refresh` steps

1. Load `fact-rules.yaml`; record `rule_set_version`.
2. Select active companies where `latest_annual_accession` ≠ `facts_loaded_accession`, or
   `facts_loaded_rules_version` ≠ the current version, or never loaded.
3. For each (one at a time per worker task, up to the in-flight cap): fetch `companyfacts`; map,
   check and derive periods (R-109 … R-111) in memory; then in **one transaction per company**:
   insert filings and new fact rows, replace gaps, upsert coverage, set `facts_loaded_*`.
4. Active companies **not** selected keep their coverage row; their `fundamentals_stale_after`
   still makes them stale on time, since staleness is read-time.
5. Finish: counts and the detail log line.

## Counts and outcome

| Job | `records_fetched` | `records_written` | `records_rejected` |
|---|---|---|---|
| `universe-refresh` | CIKs evaluated (step 5) | companies added + changed + made inactive + reactivated | companies whose fetch failed after retries |
| `fundamentals-refresh` | companies loaded | fact rows inserted | companies whose fetch or parse failed |

Outcome `FAILED` when `records_rejected / candidates > fetch_failure_share` (0.05), with reason
"`N` of `M` companies could not be fetched"; or on a second SEC rate-limit response (reason "SEC
rate limit reached"); or on any unexpected error (safe message, as in 001). Otherwise
`SUCCEEDED`. Companies finished before a failure or SIGTERM stay committed.

## Logs (added events)

| `event` | Fields |
|---|---|
| `edgar_request_retry` | `endpoint` (`tickers`/`frames`/`submissions`/`companyfacts`), `cik`, `status`, `attempt`, `delayMs` |
| `edgar_rate_limited` | `pauseSeconds` |
| `company_fetch_failed` | `job`, `cik`, `reason` (short, no URL query, no secret) |
| `universe_summary` | `runId`, `evaluated`, `added`, `inactivated`, `reactivated`, `unchanged`, `sizeUnknown`, `rulesVersion` |
| `fundamentals_summary` | `runId`, `companiesLoaded`, `companiesSkipped`, `factsInserted`, `restatements`, `gaps` (by reason), `rulesVersion` |

`job_run_finished` keeps 001's shape and adds `ruleSetVersion`.

## Database access rules

- The worker writes only the tables listed above and `job_runs`; it reads `jobs` and
  `fact_definitions`. 001's table-access test is extended to this list.
- `financial_facts` and `filings`: `INSERT … ON CONFLICT DO NOTHING` only, never `UPDATE` or
  `DELETE` (a test asserts no such statement targets them).
- No DDL; the schema is the backend's Flyway migrations (`make sync-schema`, 001 R-016), now
  including the repeatable `R__fact_definitions.sql`.
