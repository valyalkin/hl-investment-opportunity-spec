# Financial facts — what we collect and why

*The raw annual numbers the worker loads from each company's 10-K (feature 002), in plain
language, and what each one feeds later in the pipeline. This page is the source for the in-app
**Metrics guide** page and for the explanations on the company page. The metric keys are the
normalised names used in the worker's metric-mapping configuration and in the API.*

Sources: [approach.md](approach.md) Steps 3, 5–8; [strategy-improvements.md](strategy-improvements.md) §5;
[reports/edgar-coverage-2026-12-04.md](reports/edgar-coverage-2026-12-04.md).

Status: **draft**. The keys are proposed and are fixed in 002's `plan.md` / `data-model.md`.

---

## How to read this page

- In 002 the app only **collects and shows** these numbers: one value per company, metric and fiscal
  year, with the XBRL tag and filing it came from. Nothing is scored yet.
- Ratios and scores (ROIC, margins, F/Z/M scores, valuation) are **computed later** from these facts
  (004, 006, 007, 008), in the worker, and stored with their inputs.
- A missing or invalid value is shown as a **gap with a reason**, never as zero.
- Each company is compared with **its own history** in its own currency and accounting standard.

## 1. Income statement — what the business earned in the year

| Key | Fact | In plain words | What it feeds |
|---|---|---|---|
| `revenue` | Revenue | Total sales to customers. Banks: interest and dividend income plus fee (noninterest) income | Growth rate; denominator of every margin; Piotroski asset turnover; Altman sales / assets; Beneish sales growth (fast growth makes manipulation easier); the starting point of the valuation model |
| `cost_of_revenue` / `gross_profit` | Cost of revenue, or gross profit directly | What it cost to make or deliver what was sold | **Gross margin**: high and stable suggests pricing power, a sign of a moat. Gross profit / assets (strategy §5); Piotroski rising gross margin; Beneish gross margin index |
| `sga` | Selling, general and administrative costs | Overheads: sales staff, offices, management | Beneish: overheads growing faster than sales is a warning |
| `depreciation_amortization` | Depreciation and amortisation | The yearly accounting cost of wearing out equipment and acquired assets | Added back to get **EBITDA** (for net debt / EBITDA). Capex vs D&A shows whether the company only maintains or actually grows. Beneish: slowing depreciation can flatter profit |
| `operating_income` | Operating income (EBIT) | Profit from the core business, before interest and tax | **Operating margin** and its stability; numerator of **ROIC**, the single most important quality number; interest coverage; Altman Z. *Falls back to pre-tax income when not reported (e.g. JNJ)* |
| `interest_expense` | Interest expense | What it pays on its debt | **Interest coverage** = operating income ÷ interest. Below ~6× is a balance-sheet warning; in a panic this decides survival |
| `pretax_income` | Pre-tax income | Profit after interest, before tax | Fallback for operating income; with tax, the effective tax rate |
| `income_tax` | Income tax expense | Tax charged for the year | Effective tax rate, used to turn operating income into after-tax operating profit for ROIC |
| `net_income` | Net income | Bottom-line profit for shareholders | ROE and ROA; **FCF conversion** (is profit backed by cash?); **accruals** (profit well above cash flow is a red flag); Piotroski positive profit; historical P/E for "cheap vs its own history" |
| `preferred_dividends` | Preferred dividends (optional) | Dividends owed to preferred shareholders before common shareholders get anything | Earnings available to common shareholders = net income − preferred dividends, for EPS and P/E of banks and REITs that issue preferreds |
| `goodwill_impairment` | Goodwill impairment (optional) | A write-down admitting that an acquisition was worth less than was paid; shown only in years it happens | Quality and governance flag: repeated impairments mean management overpays for acquisitions (004, 008) |

## 2. Balance sheet — what it owns and owes at year end

| Key | Fact | In plain words | What it feeds |
|---|---|---|---|
| `total_assets` | Total assets | Everything the company owns | Return on assets; asset turnover; gross profit / assets; Altman Z denominators; REIT gearing (debt ÷ assets) |
| `current_assets` | Current assets | What turns into cash within a year | Working capital (Altman); current ratio (Piotroski rising liquidity) |
| `current_liabilities` | Current liabilities | What must be paid within a year | Same as above: short-term solvency in a crisis |
| `cash` | Cash and equivalents | Money in the bank and near-cash | Subtracted from total debt for **net debt** and from invested capital in ROIC. A cash cushion lets a company wait out a recession |
| `receivables` | Accounts receivable | Money customers owe but have not paid yet | Beneish: receivables growing faster than sales suggests sales booked too early; the "customers paying slower" red flag |
| `ppe_net` | Property, plant and equipment (net) | Factories, equipment, buildings | Beneish asset quality; how capital-heavy the business is |
| `goodwill` | Goodwill (optional) | The premium paid for acquired companies above the value of their net assets; many companies have none | **Tangible book value** (equity − goodwill − intangibles) for **price-to-tangible-book**, the standard bank valuation; **return on tangible equity**; **ROIC excluding goodwill**, which separates business quality from acquisition prices |
| `intangibles` | Intangible assets, excluding goodwill (optional) | Acquired brands, customer lists, patents and similar | Same as goodwill: tangible book value, return on tangible equity, ROIC excluding goodwill |
| `total_liabilities` | Total liabilities | Everything it owes | Altman market value vs liabilities; Beneish leverage index |
| `long_term_debt` | Long-term debt (non-current) | Borrowings due after one year, excluding the part due this year. When a company's debt can't be split into current and non-current, its total long-term debt is shown, marked **F** (fallback), and total debt doesn't add the current portion to it again. Not a core fact: a debt-free company has none | Piotroski falling leverage (long-term debt ÷ assets); part of total debt |
| `current_debt` | Current portion of long-term debt | The slice of long-term borrowings that falls due within a year | Part of total debt; a large amount due during a credit freeze is a real danger |
| `short_term_borrowings` | Short-term borrowings | Commercial paper and other loans taken for less than a year (optional: many companies have none) | Part of total debt; short-term funding can vanish in a panic |
| `total_debt` | Total debt | All interest-bearing borrowings: long-term, its current portion and short-term loans (derived when not reported as one line) | **Net debt = total debt − cash**; **net debt / EBITDA** (want below ~2.5×); invested capital in ROIC; subtracted from company value to get value per share. Excludes operating leases (next row); 004 decides whether to add them |
| `operating_lease_liabilities` | Operating lease liabilities (optional) | Rent commitments the company has signed (stores, offices, aircraft), on the balance sheet since 2019 | **Lease-adjusted net debt and leverage** for retailers, restaurants and airlines; Altman Z and invested capital; aligning US figures with IFRS filers (Canada), where leases are counted as debt |
| `equity` | Shareholders' equity | Book value: assets minus liabilities, owned by shareholders (partners' capital for partnerships) | Invested capital (equity + debt − cash) in ROIC; **ROE**; price-to-book (key for banks) |
| `preferred_equity` | Preferred stock (optional) | The part of equity that belongs to preferred shareholders | Common book value = equity − preferred equity, for book and tangible book value per common share (banks, REITs) |
| `retained_earnings` | Retained earnings | All profits ever kept rather than paid out | Altman Z: a long record of kept profits means a mature, resilient business |

## 3. Cash flow statement — where cash actually moved

| Key | Fact | In plain words | What it feeds |
|---|---|---|---|
| `operating_cash_flow` | Cash from operations | Cash the business really generated | **Free cash flow**; Piotroski positive cash flow and cash flow > profit; accruals. "Profit is an opinion, cash is a fact" |
| `capex` | Capital expenditure | Cash spent on equipment and buildings | **FCF = operating cash flow − capex**, the base of the intrinsic-value (DCF) estimate; reinvestment rate (ROIC × reinvestment ≈ growth) |
| `share_repurchases` | Share buybacks | Cash spent buying back its own shares | Buyback signal (008); shareholder yield. Buying back while the price is down signals management confidence |
| `dividends_paid` | Dividends paid | Cash returned as dividends | Shareholder yield; payout ratio. A dividend cut is a stress sign |
| `stock_based_compensation` *(optional)* | Stock-based compensation | Pay given as shares rather than cash | "True" FCF: a real cost that cash flow hides. Large for technology companies |

## 4. Shares and cover-page facts

| Key | Fact | In plain words | What it feeds |
|---|---|---|---|
| `diluted_shares` | Diluted weighted-average shares | Average share count, counting options and convertibles (units for partnerships). Where no diluted count is reported, it is estimated as net income ÷ diluted EPS (when EPS is at least $0.50), or else the basic count is shown; both are marked **F**. For companies with several share classes the estimate counts shares of the class the EPS is for (e.g. class A equivalents). Shown as filed: years before a stock split stay on the old basis until 003 brings split history | Per-share values (EPS, FCF per share, value per share); **share count trend**: shrinking = buybacks (good), growing = dilution (bad); Piotroski no new shares |
| `shares_outstanding` | Shares outstanding (cover page, `dei`) | Share count at the latest date | × price (003) = **market capitalisation**, for valuation multiples and Altman Z |
| `public_float` | Public float (cover page, `dei`) | Market value of shares held by the public | **Universe size filter in 002** (≥ ~US$2B) until prices arrive in 003 |

## 5. Extra facts for the special scorecards

| Key | Fact | Scorecard | In plain words | What it feeds |
|---|---|---|---|---|
| `net_interest_income` | Net interest income | Banks | A bank's core earnings: interest earned minus interest paid on deposits | Bank scorecard (004): the core earnings line; its trend and its share of revenue |
| `credit_loss_provision` | Provision for credit losses | Banks | Money set aside for loans expected to go bad; rising provisions are the early stress signal for a bank | Bank scorecard (004): provisions rising faster than loans are the early stress signal |
| `noninterest_expense` | Non-interest expense | Banks | Running costs, for the **efficiency ratio** (costs ÷ revenue, lower is better) | Bank scorecard (004): efficiency ratio (non-interest expense ÷ revenue, lower is better) |
| `real_estate_depreciation` | Depreciation of real estate | REITs | Needed for **FFO** (funds from operations ≈ net income + property depreciation − gains on property sales), the REIT equivalent of earnings. Where no real-estate line is reported, total depreciation and amortisation is shown, marked **F** | REIT scorecard (004): FFO ≈ net income + property depreciation − gains on property sales |
| `gain_on_property_sales` | Gains on sale of real estate | REITs | Subtracted in FFO, so one-off sales don't look like recurring earnings | REIT scorecard (004): subtracted in FFO so one-off sales do not count as recurring earnings |

Known limits:

- **CET1** (a bank's core capital ratio) is usually not tagged in 10-K XBRL. It shows as a gap and the
  bank scorecard must work without it.
- **FFO** is not a standard reported line; we compute an approximation from the facts above.
  `real_estate_depreciation` often comes from total D&A, which also includes non-property
  depreciation, so FFO is slightly overstated; 004 states this next to the figure.
- **Utilities** (SIC 4900–4999) are on the general scorecard here. Regulated utilities carry high
  debt by design, so general leverage thresholds would mark them all risky; 004 decides whether
  they get their own thresholds or scorecard type.

## 6. Market measures — what the stock market says, every trading day

*Added in 003. These are computed daily from prices (EODHD), not loaded from filings. A fall in
price says nothing about value on its own: drawdown shows where to look, valuation (007) decides.*

| Key | Measure | In plain words | What it feeds |
|---|---|---|---|
| `latest_close` | Latest close | The last closing price of the primary share class, as traded, with its date. On a past "as known on" date, the close of the last trading day up to that date | Market capitalisation; drawdown; the price in every valuation multiple (007) |
| `high_52w` | 52-week high | The highest close in the last 52 weeks (364 calendar days), adjusted for splits so a split never looks like a fall. For a company listed less than a year, the highest close since listing, marked "since listing" | Drawdown |
| `drawdown` | Drawdown from the 52-week high | Shows how far the price fell from a recent peak, not whether the stock is cheap: latest close ÷ 52-week high − 1, so −35% means 35% below the high. A stock far below a bubble peak can still be expensive; whether it is cheap is the valuation's question (007). Spin-offs and special dividends are not adjusted for and can overstate the fall | Where to look in the opportunity scan (006): a fall of 20–25% or more marks a candidate for a closer look, never a reason to buy on its own |
| `market_cap` | Market capitalisation | What the stock market values all the company's shares at: each class's shares outstanding (from the latest filing) × its close, added up across every class, including unlisted ones valued through the classes they convert into. An unlisted common class with no stated conversion rate counts one for one at the listed price, and the value says so. Marked "partial" when a class could not be counted | Universe size rule from 003 (admit at US$2B, drop after 12 months below US$1B); enterprise value; valuation multiples (007); Altman Z (004) |
| `enterprise_value` | Enterprise value | What buying the whole business would cost: market capitalisation + total debt − cash, using the latest annual figures filed by the price date. Excludes operating leases, preferred equity and minority interests. Not meaningful for banks and insurers, whose debt and cash are part of how they operate | EV / EBIT and EV / FCF multiples in the valuation model (007) |
| `adtv` | Typical daily traded value | How much of the stock trades on a typical day: the median of close × volume over the last 63 trading days (about 3 months), in USD. A median, so a single huge day (an index rebalance, a block trade) does not inflate it. Shown once at least 21 trading days exist | Universe liquidity rule from 003 (admit at US$10M, drop after 3 months below); which share class is primary (the most traded) |
| `split_adjustment` | Split adjustment | Past prices and share counts put on today's share basis: each split (e.g. 4-for-1) divides earlier prices and multiplies earlier share counts by its ratio. Stored values stay as traded or as filed; the adjustment is applied on display, and "As traded" shows the original numbers | Charts, the 52-week high and drawdown; share count trends (004) and per-share values |

## 7. How the facts combine into the decision

| Question the system asks | Built from | Feature |
|---|---|---|
| Is it a wonderful business? (moat, profitability) | ROIC (also excluding goodwill) and its trend, gross and operating margins and their stability, FCF conversion, gross profit / assets, goodwill impairments | 004 |
| Will it survive a panic? | Net debt / EBITDA, interest coverage, current ratio, Altman Z | 004 |
| Is it getting better or worse? | Piotroski F-score (year-over-year changes in nine facts) | 004 |
| Are the numbers trustworthy? | Beneish M-score, accruals, receivables vs sales | 004 |
| Is management treating owners well? | Share count trend, buybacks, dividends, stock-based compensation | 004, 008 |
| Is it cheap vs its own history? | Net income, FCF and book value per share (tangible book value for banks), with prices | 006 |
| What is it worth, and is there a margin of safety? | FCF, growth, ROIC × reinvestment, net debt, diluted shares | 007 |

One wrongly mapped fact (for example debt missing because a company uses an unusual tag) changes a
company's quality score, its survival check and its value at once. That is why 002 stores every fact
with its source tag and filing, and shows gaps instead of guessing.

## 8. In the app

Feature 002 adds a **Metrics guide** page built from this document:

- one entry per metric: name, plain-language meaning and what it feeds, grouped as above;
- the company page's facts table links each metric name to its entry (and shows the short meaning on
  hover);
- later features add their computed measures (ROIC, F/Z/M scores, margin of safety, …) to the same
  guide, so every number the app shows has one place that explains it.
