# Validation results: Prices and FX

Recorded for T116 (first runs), T117 (quickstart §5, after deploy) and T118 (the 4-week watch,
quickstart §6). Dates: 2026-12-24 onward. All checks ran against the homelab deployment.

## Deployed versions

| Service | Image |
|---|---|
| backend | `hl-invest-backend:14-aff8f00` (Flyway V1–V11) |
| frontend | `hl-invest-frontend:11-fcb7c17` |
| worker | `hl-invest-worker:38-790fef0` (universe-rules 2.0.0, fact-rules 1.5.0, market-rules 1.6.0) |

Fixes after the first release, all deployed:

| Fix | Why |
|---|---|
| worker #10 | A single cover-page ticker with no class letter wasn't matched to any class, so 153 multi-class companies got a partial market cap |
| worker #11 | The 50% one-day move check rejected real crashes (AIG 2008: 4,599 of 5,027 days). Now only a one-day spike that reverses is rejected; volume-only changes to recent days no longer count as corrections (market-rules 1.2.0, R-206, R-207) |
| worker #12 | A ticker titled just "Common Stock" goes to the class tagged `CommonStockMember` (Regeneron, Expedia, Hershey) |
| backend #6, worker #13 | An unlisted common class counts one for one at the listed price, and the value says so (`assumed_classes`, market-rules 1.3.0, R-210) |
| worker #14 | A cover ticker that matches no live listing (a renamed ticker) is paired with the company's single free listing; Meta's `METAM` is listed in `non_class_listings` as not a share class (market-rules 1.4.0, R-210) |
| worker #15 | `recalculate-company-measures`: the reviewed way to rewrite a company's measures after a rule fix |
| worker #16 | Multi-class companies absent from the SEC frames are sized from their cover page; notes typed "Common Stock" (GOOGM, GOOGN, METAM and 14 others) are removed as listings; debt and cash must come from the same fiscal year (market-rules 1.5.0, R-225) |
| backend #7, worker #17 | More debt concepts (`SeniorNotes`, `NotesPayable`, …) and the scale check: a version ≥100× from the company's neighbouring years is excluded via `fact_exclusions` (fact-rules 1.4.0, R-225) |
| worker #18 | The universe run reads the bulk file of the last trading day; a Sunday run had read Saturday's empty file and could never size a newcomer |
| backend #8, worker #19, frontend #6 | More debt concepts (senior notes, convertible debt, long-term and secured loans, other long-term debt; fact-rules 1.5.0) and a reviewed `debt_free` list of 16 companies, each checked year by year against its 10-Ks: from its `since_fiscal_year`, a cash year with no debt figure counts debt as zero and the EV says "no debt (reviewed)" (market-rules 1.6.0, V11 `debt_reviewed_none`) |

Each worker fix was followed by a one-time repair on the homelab: the affected bars were
re-checked, or the class facts re-read, and the measures were recalculated from the earliest
changed day. The repairs for #10–#13 ran before the frontend release, so nobody saw the
values they replaced. The #14 repair ran on 2026-12-26 after the release: 17 companies (every
company whose cover ticker matches no live listing, plus Meta), 53,920 daily values deleted
and rewritten. Meta went from $1,611.7B (partial) to $1,864.0B, EchoStar $13.5B → $29.7B,
MSG Sports $2.0B → $10.8B, Skydance $0.28B → $9.75B; the 11 others were unchanged.

## T116: first runs

Order as in deployment.md step 4. The scheduled `prices-daily` was suspended until the history
was loaded.

| Run (UTC) | Job | Result | Minutes | EODHD calls | Rows written |
|---|---|---|---|---|---|
| 12-24 17:54 | fx-daily | Succeeded | 0.0 | — (ECB) | 10,232 rates |
| 12-24 17:54 | universe-refresh (2.0.0) | Succeeded | 4.1 | 330 | 1,567 companies |
| 12-24 17:59 | fundamentals-refresh | Succeeded | 12.6 | — (SEC) | 75,256 facts; 3,440 class counts for 171 companies from 1,623 filings |
| 12-24 18:12 | prices-daily | Stopped at the 2-hour limit | 120.0 | ~5,000 | All 6.3M bars stored; measures for 90 listings |
| 12-25 01:59 | prices-daily | Succeeded | 36.5 | 700 | 3,408,874 (measures for the rest) |
| 12-26 01:30 | prices-daily (scheduled) | Succeeded | 1.4 | 500 | 4,531 |

- The run that hit the limit lost nothing. The next run marked it failed and calculated only
  the days that weren't stored yet. Calculating 20 years of measures per listing takes about
  13 s each; a normal day takes about 1.5 minutes.
- The most EODHD calls on any day was about 5,300 (24 Dec: 330 for the universe and an
  estimated 5,000 for the run that hit the limit, which recorded no count), under the 10,000
  limit (SC-012).
- Postgres after the load: `hl_invest` is 4.4 GB, and the volume has 189 GB free of 233 GB.
- Price history: 1,566 of 1,567 active primary listings are `LOADED`. `OGN` isn't covered by
  EODHD.
- **Not met, accepted as a known limit:** "no multi-class company has a partial market cap on
  any day". Checked again on 2026-12-29, after every fix (worker 38): 3 companies are partial
  today (Moog, Clearway Energy, Black Stone Minerals), and 17 have partial days somewhere in
  their history. Every one of those days carries the `partial` flag, so the app shows it rather
  than passing it off as a full value.

  | Company | Partial days | From | To |
  |---|---|---|---|
  | Moog | 3,790 | 2011-11-30 | 2026-12-28 |
  | Liberty Media | 2,927 | 2014-07-08 | 2026-02-25 |
  | Watsco | 2,865 | 2012-03-02 | 2026-12-24 |
  | Constellation Brands | 2,761 | 2012-04-30 | 2023-04-19 |
  | Clearway Energy | 2,724 | 2016-02-29 | 2026-12-28 |
  | Black Stone Minerals | 2,718 | 2016-03-08 | 2026-12-28 |
  | Lamar Advertising | 2,265 | 2013-02-28 | 2022-02-24 |
  | Visa | 2,009 | 2011-11-18 | 2019-11-13 |
  | John Wiley & Sons | 1,921 | 2012-06-26 | 2026-11-06 |
  | Molson Coors | 1,770 | 2015-02-12 | 2022-02-22 |
  | Liberty Global | 758 | 2014-02-13 | 2017-02-15 |
  | HEICO | 751 | 2011-12-22 | 2014-12-17 |
  | American Homes 4 Rent | 484 | 2014-03-26 | 2016-02-25 |
  | Rush Enterprises | 251 | 2012-03-15 | 2015-02-23 |
  | Shopify | 251 | 2025-02-11 | 2026-02-10 |
  | Greif | 12 | 2012-04-27 | 2014-08-20 |
  | Crawford & Co | 2 | 2023-02-14 | 2025-10-28 |

  Causes for today's 3 are under "Open issues". The historical ones haven't been traced one by
  one; the usual causes seen so far are a class with no close that day, a 10-K whose cover page
  doesn't name every class, or a class that isn't listed. Fixing one is a rules change followed
  by `recalculate-company-measures` for that company.
- Postgres on 2026-12-29: `hl_invest` 4.5 GB, 188 GB free of 233 GB, the pod using 346 MiB.

## Results

| Criterion | Result | Evidence |
|---|---|---|
| SC-001 | **Pass** | 1,564 of 1,567 active primary listings (99.8%) have a bar for 24 Dec and ≥ 10 years of history or a first bar after Dec 2016 (listed since). MKTX and IRDM have had no EODHD bar since 22 and 17 Dec; OGN isn't covered |
| SC-002 | **Pass** | 30 primary listings and dates (Jul–Dec 2026, sampled by hash): every stored close equals Yahoo's close (0.0% difference); every 52-week high, its date and the drawdown equal a hand calculation from the stored bars and splits |
| SC-003 | **Pass** (data); chart to look at | All 5 splits stored with the right ratio (AAPL 4:1, TSLA 3:1, NVDA 10:1, WMT 3:1, CMG 50:1); 52-week high and drawdown run straight through each split day (e.g. CMG −4.2% → −3.9%). The chart and "as known on" basis are covered by `PriceSeriesIT` and `FactControllerIT`; not yet looked at in the live app |
| SC-004 | **Pass** (after backend #7, worker #17) | Visa: 18 fiscal years of diluted shares (2009–2026), each citing its 10-K. Berkshire: the 2011 and 2012 10-Ks tagged FY2008–2011 ×1,000,000 (e.g. 1,548,960,000,000); those versions are now in `fact_exclusions`, and the current values are the class A equivalents from the other filings (FY2008 1,548,960; FY2009 1,551,174; checked 2026-12-29) |
| SC-005 | **Pass** (after worker #16, #18) | Checked 2026-12-29: Alphabet GOOGL (primary, most traded) and GOOG, the notes gone; Berkshire BRK-B (primary) and BRK-A; Fox FOXA and FOX, US$29.2B; News Corp NWSA and NWS, US$15.1B. None partial. Fox's and News Corp's primary reason reads "first listed", not "most traded"; not yet looked into |
| SC-006 | **Pass**, reviewed with the user 2026-12-26 | See below |
| SC-007 | **Pass** (data); display to look at | 20 sampled market caps: the stored EUR→USD and EUR→CAD rates equal the ECB's own history file on the rate date, and amount × the USD→CAD cross rate (6 decimals, half-even) is the same to the cent. That rate, source and date are shown is covered by the backend contract and e2e tests; not yet looked at in the live app |
| SC-008 | **Pass** (tests) | `test_prices_daily_idempotent` and `test_idempotency` re-run on unchanged fixtures and write 0 rows. Live, the 25 Dec `fx-daily` run (no ECB rate that day) wrote 0. The 26 Dec `prices-daily` run had no new trading day but EODHD had revised the last 4 days (4,136 bars: volume on almost all, open/high/low on a third, close on 31 by under 0.1%), so it was not a re-run on unchanged data |
| SC-010 | **Pass** | Signed-in browser check by the user on the home network, 2026-12-29: company pages with the chart and the drawdown sort all fine. Server side on the homelab's real data (warm): list sorted by drawdown 3.4 ms; Coca-Cola's full price series (5,028 bars) 2.5 ms (11.3 ms cold), its measure series 6.4 ms; Alphabet's listings panel 2.0 ms. HTTPS from the home network: first page 0.06–0.29 s |
| SC-011 | **Pass** | All six new measures have a Metrics guide entry (`fact_definitions`, group MARKET): latest close, 52-week high, drawdown, market capitalisation, enterprise value, typical daily traded value; plus the split adjustment |
| SC-013 | **Pass** (arithmetic), with a finding | Every stored EV (3,466,767 rows) equals market cap + total debt − cash exactly, and 0 of 734,220 bank and insurer rows has one. Sample of 10 (BBAI, CMS, FCN, FDX, DLR, DOC, EPR, VTR, GOOGL, V) checked against the cited facts. But 126 of 1,191 latest EVs use total debt two or more years older than the cash (DLR: fiscal 2011 debt) |
| SC-012 | **Pass so far** | At most ~5,300 calls a day, and 500 on a normal day |

### SC-006: the first 2.0.0 universe run

Run `c8d20614` on 2026-12-24: 1,897 companies evaluated, 1,567 active, none dropped.

| Kind | Count | Rule |
|---|---|---|
| ADMITTED | 220 | Market cap ≥ US$2B (US$2.01B to US$800B) |
| NOT_ADMITTED | 9 | Typical daily traded value < US$10M |

The run log's 330 "not admitted" also counts 321 companies turned away by 002's rules: funds,
SPACs, 20-F/40-F filers and no recent 10-K. Those aren't stored per company, and the rules
themselves haven't changed.

**Admitted (220):**
- 21 had no public float in the SEC frames, so 002 couldn't admit them. They include AMD
  ($800B), Imperial Oil ($55B), Dollar Tree ($28B), PPL ($25B), Revvity, Graco, Albertsons,
  Brunswick and FormFactor. That they get in now is the main gain from sizing by market cap.
- Spin-offs and IPOs with no float yet in mid-2025: Sunbelt Rentals, FedEx Freight, Solstice
  Advanced Materials, MiniMed, Skydance, Heartflow, Firefly.
- 199 had a mid-2025 float under US$2B (80 under US$1B) and have grown past US$2B market cap
  since. 49 are pharmaceutical or biological companies.
- 110 are between US$2B and US$3B. 13 are already back below US$2B; they're dropped only after
  12 months below.
- Six REITs, which universe-rules allow.
- The lowest typical daily traded value among the admitted is Bausch & Lomb at US$10.3M.

**Not admitted for liquidity (9):** Netlist (US$8.1M a day), Merchants Bancorp (7.0M), Custom
Truck One Source (6.9M), McGraw Hill (6.5M), Delek Logistics (4.6M), DBV Technologies (3.4M),
Entergy Arkansas (0.6M), Akari Therapeutics (0.15M), Treeline Biosciences (0.02M).

**Hand-checked (12):** AMD, Imperial Oil, Dollar Tree, PPL, Revvity, Sunbelt Rentals, FedEx
Freight, Hyperliquid Strategies and Skydance (admitted), and Netlist, McGraw Hill and Entergy
Arkansas (refused). Each one's measured value, threshold and SIC were checked against the rules.

**Decisions:**
- **Hyperliquid Strategies (PURR)**, a company holding crypto tokens (SIC "Finance Services"),
  stays admitted. No exclusion rule is added; the scorecard will judge it later.
- **Skydance (SKYD)** was admitted on an estimated US$9.1B. Its stored market cap is a partial
  US$0.28B, because its cover page still carries the old ticker `PSKY`. Fixed by worker #14
  on 2026-12-26: now US$9.75B, so it never counted as below the size limit.

Runs after the T117 fixes (2026-12-27, worker 34 then 36):

- Universe run (worker 34): removed the 17 note listings with their data; sized nobody (Saturday bulk file, fixed in #18).
- Annual-report run 04:00: fact-rules 1.4.0 for every company; 633 versions excluded across 221 companies.
- Universe run (worker 36): bulk file of 24 Dec; 21 cover-page estimates, 7 admitted: Fox $29.4B,
  News Corp $15.2B, McCormick $12.9B, Liberty Live $10.7B, Greif $3.3B, Bel Fuse $2.5B, John Wiley $2.4B. Nobody dropped.
- Annual-report run (newcomers) and prices run: 7 companies loaded, 14 listings backfilled, 742 EODHD calls;
  all 7 have market caps from their first day, none partial.
- `recalculate-company-measures` for 352 companies (the 221 with exclusions plus the 164 whose debt
  facts changed): 1,419,498 rows deleted, 1,418,483 written. One market cap moved (Zillow, by $1M).
  Latest EV: 210 still a value (24 changed, e.g. Realty Income $59.4B → $81.0B, Teva $73.0B → $60.2B),
  17 gained one (D.R. Horton, Toll, MAA, NNN …), 33 lost one, 92 unchanged unavailable or not meaningful.

Runs after the debt fix (2026-12-29, worker 38):

- Annual-report run: fact-rules 1.5.0 for 1,574 companies; 1,819 facts inserted (760 `total_debt`
  across 172 companies), 270 restatements, 6 more versions excluded.
- `recalculate-company-measures` for 215 companies (the 33 that lost an EV, the 16 reviewed
  debt-free, and every company with a new debt fact), dry run first: 822,861 rows rewritten.
  Market caps unchanged. Latest EV: 61 gained a value, none lost one, none of the 82 existing
  values moved by more than 1%. 13 carry "no debt (reviewed)" (Copart $29.6B, NYT $12.6B,
  Onto $8.4B, Fabrinet $12.1B …); Equinix now $121.1B with $16.9B debt.
- Still unavailable from the 33: Ford, NVR, Annaly (own debt tags), Graco, Natera, Piper Sandler
  (short-term borrowing only), Interparfums (cash stops in FY2021), Everpure and ePlus (debt-free
  from FY2026; their latest cash year is 2025, so the list applies from their next 10-K).

## Open issues

Partial today (3 of 178 multi-class companies; Watsco's last partial day was 2026-12-24):

| Company | Cause |
|---|---|
| Moog, Watsco | The class B listing had no close that day or isn't in the universe |
| Clearway Energy | Its cover ticker matches no listing and more than one listing is free, so the rule doesn't guess |
| Black Stone Minerals | Preferred units, rightly left out |

Found by the T117 checks (2026-12-27):

| Issue | Effect | Cause |
|---|---|---|
| ~~Multi-class companies missing from the universe~~ fixed by #16/#18 except Bio-Rad, TDS, Under Armour | Fox (~$25B), News Corp, McCormick, Bio-Rad, Liberty Live, TDS, Under Armour, Greif and others never become candidates | They report public float and shares outstanding per class only, so they are absent from the SEC's company-wide frames that candidates come from (002 rule, kept in 2.0.0) |
| ~~Notes stored as share classes~~ fixed by #16 | Alphabet's GOOGM and GOOGN, Meta's METAM are listings with prices and measures | EODHD types these Nasdaq-listed notes as "Common Stock"; `non_class_listings` only keeps them out of the market cap |
| ~~Stale debt in enterprise value~~ fixed by #16/#17 | 126 of 1,191 latest EVs (11%) | The latest annual `total_debt` fact is used however old; the derived fact stopped for these companies when their tagging changed |
| ~~×1,000,000 share-count "restatements"~~ fixed by #7/#17 | Berkshire FY2008–2009 diluted shares; possibly others | A filing's scale error is stored as a restatement and becomes the current value |

After the T117 fixes:

| Issue | Effect |
|---|---|
| ~~EV unavailable for companies with no debt line that year~~ fixed by #19 for 24 of the 33 | 9 stay unavailable: Ford, NVR, Annaly, Graco, Natera, Piper Sandler, Interparfums, Everpure, ePlus (see the runs above) |
| SoundHound market cap US$0.04B, EV negative | Its only shares-outstanding fact is from 2021 (17.5M shares), so its market cap is far too low. Pre-existing, not from the debt fix |
| Bio-Rad, TDS, Under Armour still not candidates | The cover-page step doesn't pick them up |

Also open:
- AGLT and BOBS have no market cap. Not yet looked into.
- Accenture class X (about 300,000 voting-only shares) counts at the ACN price: +0.04%.
- PTC Therapeutics and Damora Therapeutics show a public float of 0.00 from the SEC frames.
  It isn't used now that size is measured by market cap.

## T118: 4-week watch (SC-009)

Starts 2026-12-26 and runs to 2027-01-23.

| Trading day | Run (UTC) | Minutes | `bulk_latest_date` | In the app by 06:00 | Notes |
|---|---|---|---|---|---|
| 2026-12-24 (Thu) | 12-26 01:30 | 1.4 | to check | Yes | First scheduled run |
