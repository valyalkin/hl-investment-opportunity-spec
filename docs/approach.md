# Buying Quality in a Panic — How the System Works, End to End

*A plain-language guide to the investment approach behind this project, with an analyst's commentary on every step.*

> **Not financial advice.** This document describes how a tool generates and filters ideas. The tool
> narrows thousands of stocks down to a few worth studying. The decision to buy is always yours.

---

## Contents

1. [The idea in one page](#1-the-idea-in-one-page)
2. [Why panics create opportunities](#2-why-panics-create-opportunities)
3. [The pipeline at a glance](#3-the-pipeline-at-a-glance)
4. [Step 1 — Choose the universe](#step-1--choose-the-universe)
5. [Step 2 — Build a trustworthy data foundation](#step-2--build-a-trustworthy-data-foundation)
6. [Step 3 — Score business quality](#step-3--score-business-quality-the-wonderful-companies-list)
7. [Step 4 — Read the market's mood](#step-4--read-the-markets-mood-regime)
8. [Step 5 — Scan for opportunities](#step-5--scan-for-opportunities-the-daily-loop)
9. [Step 6 — Check what insiders are doing](#step-6--check-what-insiders-and-the-company-are-doing)
10. [Step 7 — Estimate intrinsic value and margin of safety](#step-7--estimate-intrinsic-value-and-margin-of-safety)
11. [Step 8 — Rank and present on the dashboard](#step-8--rank-and-present-on-the-dashboard)
12. [Step 9 — AI analysts (later phase)](#step-9--ai-analysts-later-phase)
13. [Step 10 — Your decision: buying, sizing, selling](#step-10--your-decision-buying-sizing-and-selling)
14. [Step 11 — The journal](#step-11--the-journal-learning-from-every-call)
15. [A complete worked example](#a-complete-worked-example)
16. [Risks and limitations](#risks-and-limitations-an-honest-list)
17. [Benchmark and expectations: this system vs a broad index fund](#benchmark-and-expectations-this-system-vs-a-broad-index-fund)
18. [Technology and cost summary](#technology-and-cost-summary)
19. [Glossary](#glossary)

---

## 1. The idea in one page

Every few years markets panic. Recessions, banking scares, pandemics, rate shocks and trade wars all do it.
When that happens, investors sell almost everything at once, and **excellent businesses fall in
price together with weak ones.** A company whose long-term earning power has not changed can
suddenly trade 30–40% cheaper than it did a few months earlier.

The system has a simple job. Every day it answers:

> *"Which genuinely high-quality businesses are now priced well below what they are worth, and did
> they fall because of the market or because of something wrong with the business?"*

It does this in two loops that run at different speeds:

| Loop | How often | Question it answers |
|---|---|---|
| **Quality loop** | Weekly / after earnings | *Which companies would I be happy to own for 10 years?* This is the "wonderful companies" list |
| **Opportunity loop** | Daily | *Which of those wonderful companies are on sale right now, and why?* |

This mirrors how Warren Buffett and similar investors work. First decide **what** you would like to
own, independent of price. Then be patient and act when the price becomes attractive.

> **Analyst's note.** The most important decision in this design is separating quality from price.
> Most screeners do the opposite: they look for "cheap stocks" first, and most of those are cheap for
> a reason (the value trap). Starting from quality means the system mostly asks "is this good business
> temporarily cheap?" and not "is this cheap thing secretly good?". The first question is far more
> likely to produce a good answer.

---

## 2. Why panics create opportunities

Prices in a panic often fall further than the change in business value justifies. That is not
because investors are foolish. It is because of the **structure** of the market:

- **Forced selling.** Funds facing redemptions must sell what they *can*, not what they *should*.
  The most liquid, highest-quality stocks often get sold first because they are easy to sell.
- **Margin calls and leverage.** Borrowed money must be repaid when prices drop, which causes more selling
  regardless of value.
- **Index and ETF flows.** When money leaves an index fund, every company in that index is sold in
  proportion, good and bad alike.
- **Career risk.** Professional managers are judged quarterly. Holding a stock that keeps falling is
  painful even if it is right in the long run, so many sell.
- **Recency bias.** People project the latest bad news far into the future. A bad year gets priced as
  a bad decade.

A private investor with patience has an advantage here that professionals often lack. You have no
redemptions, no quarterly reviews and no margin calls if you don't borrow. This is called
**time arbitrage**: being willing to wait longer than the seller.

> **Analyst's note: be realistic about the evidence.** Buying quality companies after big market
> declines has historically rewarded patient investors, but two warnings matter:
>
> 1. **You will not buy the bottom.** Prices usually fall further after you first buy. Plan for it
>    (see staged buying in Step 10).
> 2. **"Value" can underperform for a long time.** Cheap stocks as a group lagged expensive growth
>    stocks for much of 2010–2020. Combining value with quality, as we do, has generally been more
>    robust than value alone, but no approach works every year.

---

## 3. The pipeline at a glance

```
                ┌─────────────────────────────────────────────┐
                │ Step 1  Universe: US, Canada, SG, HK stocks │
                └──────────────────────┬──────────────────────┘
                                       ▼
                ┌─────────────────────────────────────────────┐
                │ Step 2  Data: financial statements + prices │
                └──────────────────────┬──────────────────────┘
                                       ▼
   WEEKLY  ┌──────────────────────────────────────────────────────┐
           │ Step 3  Quality score → "wonderful companies" list   │
           │         (~300–500 names)                             │
           └──────────────────────┬───────────────────────────────┘
                                  ▼
   DAILY   ┌──────────────────────────────────────────────────────┐
           │ Step 4  Market regime: how scared is the market?     │
           │ Step 5  Opportunity scan: drawdown, valuation vs own │
           │         history, WHY it fell (market vs company)     │
           │ Step 6  Insider buying and buybacks                  │
           │ Step 7  Intrinsic value range + margin of safety     │
           └──────────────────────┬───────────────────────────────┘
                                  ▼
           ┌──────────────────────────────────────────────────────┐
           │ Step 8  Ranked dashboard (a handful of candidates)   │
           │ Step 9  (later) AI analysts: news, bear case, thesis │
           └──────────────────────┬───────────────────────────────┘
                                  ▼
           ┌──────────────────────────────────────────────────────┐
           │ Step 10 YOU decide: buy / wait / pass, size, sell    │
           │ Step 11 Journal: record every call, measure later    │
           └──────────────────────────────────────────────────────┘
```

A funnel of roughly **10,000 listed stocks → ~400 wonderful companies → ~5–20 daily candidates →
the 1–3 you actually research deeply.**

---

## Step 1 — Choose the universe

**What happens.** We decide which stocks the system looks at:

- **Markets:** US (NYSE, Nasdaq), Canada (TSX), Singapore (SGX) and Hong Kong (HKEX).
- **Size filter:** a minimum market capitalisation, for example above US$2 billion. This keeps the focus
  on established businesses.
- **Liquidity filter:** a minimum average daily trading value, so you can actually buy and sell
  without moving the price.
- **Deduplication:** many companies are listed twice, for example a Canadian bank on both the TSX
  and the NYSE. We keep one record per company.
- **Excluded or separately handled types:** funds, ETFs, SPACs, and early-stage companies with no
  profits.

**Why it helps.** A clean universe stops the system from flooding you with obscure micro-caps that
look cheap only because their data is poor or nobody can trade them.

> **Analyst's note.**
> - Small companies are *more* often mispriced, but their data is worse and their risks are higher.
>   Starting with large and mid caps is sensible. The size threshold can be lowered later once you
>   trust the data.
> - **Currency matters.** A Hong Kong stock priced in HKD and a Canadian one in CAD are compared on
>   *their own* history in their own currency. We convert to a common currency only for display.
>   Your returns, however, will include currency moves. A 20% gain in a stock can be partly erased
>   if that currency falls against yours.
> - **Hong Kong specifics.** Many HK-listed companies are controlled by a family or the state, and
>   some Chinese companies use "VIE" structures, where foreign shareholders own a contract rather than
>   the business itself. These deserve a governance flag. In HK, "cheap" is often cheap because of
>   these risks.

**MVP status.** Full fundamentals are available for US companies and for the large Canadian
companies that also file with the SEC. Singapore and Hong Kong begin as a *price-only watchlist*
until a paid fundamentals feed is added.

---

## Step 2 — Build a trustworthy data foundation

**What happens.** Two kinds of data are collected and stored in our own database (Postgres):

| Data | Source (MVP) | Refresh |
|---|---|---|
| Financial statements (income, balance sheet, cash flow), 10+ years | **SEC EDGAR**: the official US regulator database, free | Weekly / after each filing |
| Insider transactions (Form 4), material events (8-K) | SEC EDGAR | Daily |
| Daily prices with long history, all four markets | **EODHD** (free tier in development, ~US$20/month in production) | Daily |
| Market-stress indicators (volatility index, credit spreads, rates) | FRED (US Federal Reserve database), free | Daily |
| Currency rates | ECB / Frankfurter, free | Daily |

**Why it helps.** Every later step is only as good as this data. A single wrong number, such as debt
missing because a company tags it differently, can turn a solid company into a "distressed" one, or
the other way round.

**What Phase 0 already taught us.** We tested EDGAR on 13 companies and found:

- US companies typically have **15–20 years** of clean annual data.
- Canadian companies reporting under IFRS (the international accounting standard) have about
  **10 years** in EDGAR.
- Companies **label the same item differently**, and labels change over time. For example,
  revenue was relabelled after a 2018 accounting change. We need a mapping table that tries several
  labels for each metric.
- Some Canadian filers put their annual numbers in a different form type (6-K) than expected.
- Some companies simply don't report certain lines. Johnson & Johnson doesn't report "operating
  income", so we fall back to pre-tax income.

> **Analyst's note: the professional's concerns about data.**
> - **Point-in-time data.** When testing on the past, you must only use numbers that were *known at
>   that date*. Companies restate past results. Using today's corrected numbers for a 2015 decision
>   is cheating, called look-ahead bias. EDGAR keeps filing dates, which lets us do this properly.
> - **Survivorship bias.** If you only test on companies alive today, you ignore those that went
>   bankrupt. Results then look better than reality.
> - **GAAP vs IFRS.** The two accounting standards differ in places that matter. Leases are treated
>   differently, and interest paid can sit in different sections of the cash flow statement. Comparing a
>   company with *its own history* (same standard) is safer than comparing across standards.
> - **Development without burning API calls.** The paid price provider is accessed through a
>   record/replay cache: each real response is saved once and reused. Tests use *synthetic* price
>   series, for example "a quality stock drops 35% in a market crash", to check the logic without
>   any API calls.

---

## Step 3 — Score business quality (the "wonderful companies" list)

This is the heart of the Buffett approach: **only consider businesses you would be happy to own if
the stock market closed for ten years.**

**What happens.** For every company we calculate a set of quality measures over the last 10 years
and combine them into one quality score. We use **10-year medians**, not just last year, because one
year can flatter or punish any business.

### 3.1 The measures, explained

**Return on invested capital (ROIC): the single most important number**

```
ROIC = operating profit after tax / (equity + debt − cash)
```

*Meaning:* for every dollar the business has tied up, how many cents of profit does it earn each
year? A company earning 20% on its capital and able to reinvest at that rate compounds value
quickly. One earning 5% barely covers its cost of money.

*What we look for:* median ROIC above ~12–15%, and stable rather than erratic.

> **Analyst's note.** High and *stable* ROIC is the best quantitative sign of a **moat**, meaning a
> durable competitive advantage such as a brand, network effect, switching costs or low cost
> production. Without a moat, competition drives returns down to average over time.

**Free cash flow (FCF) and cash conversion**

```
FCF            = cash from operations − capital expenditure
FCF conversion = FCF / net income
```

*Meaning:* profits are an accounting opinion; cash is a fact. FCF is the cash that is truly
left over for owners after keeping the business running and growing. Conversion near or above 100%
means reported profits are backed by real cash.

*Red flag:* profits growing while cash flow stagnates. This often means aggressive accounting or
customers paying slower.

**Margins and their stability**

- **Gross margin** = (revenue − cost of goods) / revenue. A high, stable gross margin suggests
  pricing power.
- **Operating margin** = operating profit / revenue.
- **Stability** = how much these margins vary over 10 years. Stable margins through recessions are
  a hallmark of a strong business.

**Balance-sheet strength**

```
Net debt / EBITDA   = (debt − cash) / earnings before interest, tax, depreciation & amortisation
Interest coverage   = operating profit / interest expense
```

*Meaning:* how many years of earnings would it take to repay the debt, and how comfortably does
the company pay its interest?

*What we look for:* net debt/EBITDA below ~2.5×, interest coverage above ~6×.

> **Analyst's note: in a panic, this is what separates opportunity from disaster.** A company
> with little debt can wait out a recession. A heavily indebted one may have to refinance at
> terrible rates or issue shares at the bottom, permanently destroying shareholder value. **The
> balance sheet decides whether you get to see the recovery.** We also want to check *when* the debt
> is due. A large bond maturing during a credit freeze is a real danger.

**Share count trend (dilution vs buybacks)**

*Meaning:* is the number of shares shrinking (buybacks, so each share owns more of the company) or
growing (dilution, so each share owns less)? A business that keeps issuing shares is transferring
value away from you.

### 3.2 Composite health scores (well-known academic tools)

| Score | What it detects | How it works (simplified) |
|---|---|---|
| **Piotroski F-score** (0–9) | Is the business *improving or deteriorating*? | Nine yes/no tests: positive profit, positive cash flow, rising return on assets, cash flow > profit, falling leverage, rising liquidity, no new shares, rising gross margin, rising asset turnover. 7–9 = strong, 0–3 = weak |
| **Altman Z-score** | Bankruptcy risk within ~2 years | Weighted mix of working capital, retained earnings, operating profit, market value vs debt, and sales relative to assets. Below ~1.8 = distress zone, above ~3 = safe |
| **Beneish M-score** | Likelihood of earnings manipulation | Eight ratios that tend to move when companies flatter their numbers, such as receivables growing faster than sales. Above ~ −1.78 = warning |

> **Analyst's note.** These scores are *screens*, not verdicts. Altman's Z was designed for
> manufacturers and doesn't apply to banks or insurers. Beneish's M-score gives false alarms for
> fast-growing companies. Their value is in catching what you would otherwise miss. A great-looking
> company with a deteriorating F-score and a rising M-score deserves a very close look before you buy.

### 3.3 Different businesses need different scorecards

Applying industrial metrics to a bank produces nonsense. Banks have no "gross margin", and their
debt is their raw material. So there are three models:

| Model | Who | Key measures |
|---|---|---|
| **General** | Industrials, consumer, tech, healthcare, etc. | ROIC, FCF, margins, net debt/EBITDA, F/Z/M scores |
| **Financials** | Banks, insurers | Return on equity (ROE), return on assets, capital ratio (CET1), credit losses, efficiency ratio, price-to-book vs ROE |
| **REITs** (property trusts, important in Singapore) | Real-estate investment trusts | Funds from operations (FFO), distribution yield vs history, gearing (debt / assets, which Singapore caps by regulation at around 50%), interest coverage, debt maturities |

> **Analyst's note: cyclicals and commodities.** Miners, energy producers and similar companies
> (common on the TSX) look *cheapest at the peak of the cycle*, when earnings are temporarily high,
> and *most expensive at the bottom*. A low P/E there is often a trap. Buffett mostly avoids them.
> Our options are to exclude them or score them on **normalised, mid-cycle earnings** (an average
> over a full cycle). Starting by excluding them is the safer default.

### 3.4 The output

A ranked **"wonderful companies" list of ~300–500 names**, refreshed weekly. Only these names
proceed to the daily opportunity scan.

> **Analyst's note: what numbers can't tell you.** A moat, management integrity and capital
> allocation skill are only partly visible in the numbers. The quality score is a powerful *filter*,
> but a professional would still read the annual report of any company before buying. Later, the AI
> layer helps with this reading.

---

## Step 4 — Read the market's mood (regime)

**What happens.** Every day, the dashboard opens with a **market fear panel** per region:

| Indicator | What it measures | Rough reading |
|---|---|---|
| **Index drawdown** (e.g. S&P 500, TSX, Straits Times, Hang Seng) | How far the market is below its recent high | −10% correction, −20% bear market, −30%+ deep panic |
| **VIX** (US volatility index) | Expected market turbulence, often called the "fear gauge" | ~12–20 calm, 30+ fearful, 40+ panic |
| **High-yield credit spread** | Extra interest risky companies must pay over government bonds | Widening fast = credit markets are scared; this often matters more than stocks |
| **Market breadth** | % of stocks trading above their 200-day average | Below ~20% = widespread capitulation |

**Why it helps.** The regime tells you **how aggressive to be**, not when to buy. In calm markets few
quality companies are cheap, and the right action is usually to wait. In panics many are,
and you should have cash and a plan ready.

> **Analyst's note.** Nobody can time the bottom: not you, not me, not the system. The regime panel
> helps you *pace* your buying: deploy a portion of cash in the first leg down, more if fear
> deepens, and keep a reserve. Credit spreads deserve special respect. When companies can't borrow,
> weak balance sheets break, which is exactly why Step 3 is strict about debt.

---

## Step 5 — Scan for opportunities (the daily loop)

For each company on the wonderful list, every day, the system asks four questions.

### 5.1 How far has it fallen?

**Drawdown** = how far the price is below its 52-week high. We flag meaningful declines, for example
more than 20–25%.

### 5.2 Is it cheap compared with its own history?

We calculate today's valuation multiple and compare it with the company's own last 10 years:

| Multiple | Used for | Meaning |
|---|---|---|
| **EV / EBIT** | General businesses | What you pay for the whole business (including its debt) per dollar of operating profit. Better than P/E because it accounts for debt |
| **FCF yield** = FCF / market value | General businesses | The cash return you'd get if you owned the whole company. Higher = cheaper |
| **Price / book** vs ROE | Banks | What you pay per dollar of net assets, judged against how well the bank earns on them |
| **Distribution yield** / P/FFO | REITs | Cash return vs the trust's own history |

The output is a **percentile**: "today's EV/EBIT is lower than on 95% of days in the last 10 years."

> **Analyst's note: why compare with its own history, not with peers?** Each business has a
> "normal" valuation reflecting its quality and growth. A premium consumer brand always trades above
> a steel producer. Comparing it with itself asks the right question: *is this business cheaper than
> usual?*
>
> **The big caveat:** sometimes a business is permanently worth less. Its growth has ended,
> technology has disrupted it, or regulation has changed its economics. Its "normal" multiple is then
> history, not a guide. This is the classic value trap, and Steps 5.3, 6 and 9 exist to catch it.

### 5.3 *Why* did it fall? (The most important signal)

We split each stock's decline into three parts:

```
Total decline =  market part        (the whole market fell)
              +  sector part        (its industry fell more or less than the market)
              +  company-specific   (what's left: something about THIS company)
```

How: from two years of daily prices we measure how sensitive the stock usually is to the market
and to its sector (its "beta"). We then calculate how much it *should* have fallen given what the
market and sector did. The rest is company-specific.

| Pattern | Interpretation |
|---|---|
| Fell 30%, market and sector explain ~25% | **Ideal candidate.** It was mostly dragged down with everything else |
| Fell 30%, market explains only 5% | **Caution.** The market is reacting to something specific. Find out what before going further |

> **Analyst's note.** This decomposition is the system's most distinctive and most useful feature.
> It turns "the stock is down 30%" into "the stock is down 30%, of which 25 points were the
> market's mood and 5 points were company-specific." It can't tell you whether the
> company-specific part is justified. It tells you *where to look*. A large company-specific
> component plus bad news means more research before buying, often a pass.

### 5.4 What is the market assuming? (Reverse DCF)

Instead of guessing the future, we ask: **what growth rate does today's price imply?** We take the
current enterprise value and solve for the long-term growth in free cash flow that would justify it,
at a reasonable required return (e.g. 8–10%).

*Example:* a company that grew cash flow 7% a year for a decade, priced as if it will grow 0% forever.
Either the market knows something, or it is too pessimistic. That gap is the opportunity.

> **Analyst's note: stress the earnings, not just the price.** In a recession, earnings often
> drop too. A stock that looks cheap on last year's earnings may look normal on next year's. A
> professional always asks: *"If earnings fall 20% next year, is it still cheap?"* The system
> recalculates valuation under a stressed-earnings case so you see both numbers.

---

## Step 6 — Check what insiders and the company are doing

**What happens.** For US filers, the system reads SEC **Form 4** filings, the legally required reports
of share purchases and sales by executives and directors, and tracks the company's **buybacks**
(falling share count).

**Why it helps.**

- **Insider buying, especially several insiders buying at once after a fall, is one of the
  strongest signals available.** Executives know their business better than anyone. When the CEO and
  CFO spend their own money on shares after a 30% drop, they are telling you they think the market
  is wrong.
- **Buybacks at depressed prices** show that management allocates capital sensibly, buying their
  own stock when it is cheap.

> **Analyst's note.** Insider *buying* is informative. Insider *selling* mostly isn't: executives
> sell for taxes, diversification, houses and school fees. Weight buys heavily and sells lightly,
> and ignore small, routine or pre-scheduled transactions. Also, buybacks done at *any* price,
> especially at the top with borrowed money, are a negative, not a positive.

**MVP status.** US filers only. Canadian (SEDI), Singapore and Hong Kong insider data come later.

---

## Step 7 — Estimate intrinsic value and margin of safety

**What happens.** For each candidate the system estimates a **range** of intrinsic value, meaning
what the business is worth based on the cash it will produce. It does this under three scenarios:

| Scenario | Assumptions (example) |
|---|---|
| **Conservative** | Low growth, margins below average, higher required return |
| **Base** | Growth and margins in line with the company's 10-year history |
| **Optimistic** | History continues at its better end |

```
Margin of safety = (base intrinsic value − price) / base intrinsic value
```

We look for a **margin of safety of roughly 25–35% or more**.

**Why it helps.** The margin of safety is Benjamin Graham's (Buffett's teacher) core idea: buy at a
price low enough that **even if you are somewhat wrong, you still don't lose much.** It is a buffer
against errors in your own analysis.

> **Analyst's note.** Treat any single intrinsic value number with suspicion. Small changes in
> growth or discount rate swing a DCF wildly. That's why we show a **range**, and why the most
> convincing candidates are cheap *even in the conservative case*. If a stock is only attractive in
> the optimistic scenario, it is not a margin-of-safety investment.

---

## Step 8 — Rank and present on the dashboard

**What happens.** Candidates are ranked by a combined score built from:

1. **Quality** (Step 3): must pass, and higher is better.
2. **Cheapness vs own history** (Step 5.2).
3. **Market-driven share of the decline** (Step 5.3): higher is better.
4. **Margin of safety** (Step 7).
5. **Insider buying / buybacks** (Step 6): a bonus.
6. **Red flags**: high debt, deteriorating F-score, high M-score, large company-specific decline.
   These are penalties, not just score reductions.

Scores are combined using **ranks**, not raw numbers, so that one extreme value (e.g. a 300% FCF
yield caused by a data error) can't dominate.

**The dashboard shows:**

- **Top:** market fear panel per region (Step 4).
- **Middle:** the ranked candidate table, with each row showing quality score, drawdown, valuation
  percentile, market vs company split of the decline, margin of safety and flags.
- **Detail page per company:** 10-year charts of revenue, margins, ROIC, FCF, debt, share count and
  valuation multiple vs its historical range, plus the decline decomposition and insider activity.

> **Analyst's note.** Resist the urge to add more and more factors. Each extra factor adds a chance
> of overfitting, which means fitting the past rather than predicting the future. A small number of
> economically sensible, well-understood measures is more robust than a complex black box. If you
> can't explain why a factor should work, leave it out.

---

## Step 9 — AI analysts (later phase)

Once the numerical pipeline is trusted, AI agents add the **judgment and reading** layer that numbers
can't provide. They run only on the handful of daily candidates, never on the whole universe.

| Agent | Job |
|---|---|
| **News & filings analyst** | Reads recent news, SEC filings and announcements: *why did it fall? Is the cause temporary (a bad quarter, a market panic, a one-off) or permanent (lost key customer, disruption, fraud, regulation)?* |
| **Fundamentals analyst** | Interprets the numbers in context: *are margins falling because of a temporary cost spike or competition?* |
| **Valuation analyst** | Reviews the intrinsic value assumptions and stress cases |
| **Bear-case agent** | **Argues against buying.** Its only job is to find the reason this is a value trap |
| **Portfolio-manager agent** | Weighs bull vs bear and writes a short thesis: why it's cheap, why that's temporary, what it's worth, **what would prove the thesis wrong** |

> **Analyst's note: how to trust AI here.**
> - **Numbers come from code, never from the AI.** The AI interprets; it doesn't calculate.
> - **The bear-case agent is essential.** Language models tend to agree with whatever framing
>   they're given. A dedicated sceptic counterbalances that.
> - **Testing is harder.** An AI asked about a 2020 stock already "knows" what happened afterwards,
>   so you can't honestly test it on the past. Its usefulness is judged going forward, through the
>   journal (Step 11).
> - **Cost:** roughly US$20–40/month when used only on new candidates and with batch processing.

---

## Step 10 — Your decision: buying, sizing and selling

The system produces candidates; **you** make decisions. This is where returns are actually won or
lost, and where most investors make mistakes.

### Before buying, answer in writing

1. Why is it cheap?
2. Why is that reason temporary?
3. What is it worth (range), and what's my margin of safety?
4. **What would make me wrong?** Name specific, observable things, such as "market share falls two
   quarters in a row" or "debt/EBITDA rises above 3×".
5. Would I be comfortable if it fell another 30% after I buy?

### Buying

- **Stage your entry.** Buy in parts, for example a third now, a third if it falls further or
  after the next earnings report confirms the thesis, and a third later. You won't hit the bottom,
  so don't try.
- **Keep a cash reserve** for deeper panics. The best opportunities often come after the first wave
  of selling.

### Sizing and diversification

- Limit any single position, for example to 5–10% of the portfolio at cost.
- **Watch sector concentration.** Panics are often sector-specific: in a banking scare, *every*
  candidate may be a bank. Ten cheap banks is one bet, not ten.
- Spread across markets and currencies deliberately, not by accident.

### Selling (decide the rules *before* you buy)

Good reasons to sell:

- **The thesis is broken:** one of your "what would make me wrong" conditions happened.
- **The price reached full value:** the margin of safety is gone, and the stock is now at or above
  your base intrinsic value.
- **A clearly better opportunity** needs the capital.

A bad reason to sell: **the price went down.** If the business is intact, a lower price makes it a
better buy, not a worse one.

> **Analyst's note.** Buffett's edge was not only analysis. It was **temperament**: buying when
> others were terrified, and doing nothing for long periods. The written checklist above is the most
> valuable part of the process, because it forces you to separate a falling price (noise) from a
> deteriorating business (signal) *before* emotions take over.

---

## Step 11 — The journal: learning from every call

**What happens.** From day one, every flagged candidate is recorded: the date, price, scores, reason
flagged and, later, the AI thesis. Your own decisions are recorded too: bought, passed, and why.

Over time the system measures:

- Returns of flagged candidates after 6 months, 1 year and 3 years vs the market index.
- Hit rate: how many flagged names recovered, how many kept falling, and why.
- **Which signals actually helped.** Did insider buying improve results? Did a large company-specific
  decline predict value traps?

**Why it helps.** Without measurement, you can't tell skill from luck, or improve the model. The
journal turns the system into something that learns from its own history.

> **Analyst's note.** Be patient with the journal. Buffett-style investing is measured in years. A
> few months of data, especially in a calm market with few candidates, tells you very little. Judge
> the process over at least one full market cycle.

---

## A complete worked example

*Hypothetical company and round numbers, for illustration only.*

**"Northbridge Rail"**, a freight railway on the wonderful companies list.

**Step 3, quality (weekly):**

| Measure | Value | Verdict |
|---|---|---|
| 10-year median ROIC | 14% | Strong; railways are natural monopolies on their routes |
| FCF conversion | 95% | Profits are real cash |
| Operating margin, 10y range | 36–40% | Very stable |
| Net debt / EBITDA | 2.1× | Acceptable for an asset-heavy business |
| Interest coverage | 9× | Comfortable |
| Piotroski F-score | 7 | Healthy |
| Altman Z | 3.4 | Safe zone |
| Share count, 10 years | −12% | Consistent buybacks |

**Step 4, regime (daily):** market down 20% from its high, VIX at 34, credit spreads widening.
→ *Fearful market, so opportunities are likely and some cash can be deployed.*

**Step 5, opportunity scan:**

- Price fell from **$100 to $68 (−32%)**.
- Transport sector fell 25%. Northbridge usually moves one-for-one with its sector, so the expected
  fall was −25%, and the **company-specific part is only −7%**. → *Mostly market-driven.*
- EV/EBIT is **12×** vs a 10-year range of 13×–22× (median 17×). → *Cheaper than at any point in a
  decade.*
- FCF yield 6.5% vs 10-year median 4.5%.
- Reverse DCF: today's price implies **~1% annual growth**, vs 6% achieved over the past decade.
- **Stress test:** if a recession cuts operating profit by 15%, EV/EBIT at today's price becomes
  12 / 0.85 ≈ **14×**. That's still below the 17× median. → *Cheap even on depressed earnings.*

**Step 6, insiders:** the CFO bought $500k of shares last week; buybacks continued last quarter.

**Step 7, intrinsic value:** conservative $85 / base $100 / optimistic $115.
Margin of safety at $68 = (100 − 68) / 100 = **32%**. Below the conservative value too.

**Step 8:** ranks near the top of the dashboard.

**Step 9 (later), bear case:** "Freight volumes fall in recessions. A large customer
contract is up for renewal next year. Rail regulators are reviewing pricing." The PM agent's
conclusion: the volume risk is cyclical and already priced in. The regulatory review is the key thing
to monitor. **Thesis-breaker:** an adverse pricing ruling, or loss of the customer contract.

**Step 10, your decision:** buy one-third of the intended position now, add after the next
earnings report if volumes are in line, keep the rest in reserve. Written sell triggers: regulatory
ruling against, or price reaches ~$100.

**Step 11:** everything above is recorded in the journal for later review.

---

## Risks and limitations: an honest list

| Risk | What it means | Mitigation |
|---|---|---|
| **Value traps** | Cheap for a good reason; the business is permanently impaired | Quality-first design, decline decomposition, bear-case agent, written thesis-breakers |
| **Catching a falling knife** | Prices keep falling after you buy | Staged entry, cash reserve, strong balance-sheet requirement |
| **Data errors** | A wrong number creates a false signal | Multiple label mappings, sanity checks, rank-based scoring, always check the filing before buying |
| **Earnings falling with the price** | Looks cheap on last year's numbers only | Stressed-earnings valuation |
| **Overfitting** | Rules tuned to the past that fail in the future | Few, economically sensible factors; judge over a full cycle |
| **Concentration** | All candidates come from one sector in a sector-specific panic | Sector limits in Step 10 |
| **Currency risk** | Returns affected by exchange rates | Diversify deliberately; be aware of it |
| **Governance (esp. HK)** | Controlling shareholders, VIE structures | Governance flag, higher margin of safety required |
| **Taxes** | Dividend withholding taxes differ by country and by where you live | Check the treatment for your situation before investing abroad |
| **Behaviour** | Panic-selling, or abandoning the process after a bad year | Written checklist and rules, journal, long horizon |
| **The system is a tool** | It can't know everything, and markets can stay irrational for years | You make the final decision; read the annual report |

---

## Benchmark and expectations: this system vs a broad index fund

The simplest alternative to everything above is to buy a broad ETF (an S&P 500 or global index fund)
every month and never sell. This system must be judged against that alternative, after all costs.

### What the system does well

- **It uses factors with evidence behind them.** Quality (high, stable profitability and low debt)
  and value have each earned a premium over long periods. Quality combined with value has held up
  better than value alone.
- **Insider buying is a real signal.** Clustered buying after a fall has predicted returns in
  academic studies.
- **The decline decomposition (Step 5.3)** targets the main way this strategy fails: value traps.
- **It controls behaviour.** The written thesis, rules set before buying, and the journal are what
  most stock pickers lack.

### Why the index fund is hard to beat

1. **Base rates.** Over 15-year periods, roughly 85–90% of professional US large-cap funds trail the
   S&P 500. Stock returns are also highly skewed: about 4% of US stocks produced all of the market's
   net wealth creation since 1926, and the median stock did worse than T-bills. A 10–20 stock
   portfolio is more likely than not to miss some of those few big winners. The index holds them
   automatically.
2. **Waiting in cash is expensive.** A "cash reserve for panics" is a form of market timing. Drawdowns
   of 20% or more come about every 5–7 years, while the market rises in about 70% of years. Studies
   of "buy the dip" find that even an investor who knew exactly where every bottom was usually
   trailed plain monthly investing, because the cash sat idle between crashes.
3. **Most of the panic rebound is the market itself.** The ideal candidate fell *because the market
   fell*. When the market recovers, an index fund bought in the same panic recovers with it, without
   any single-company risk. The system's only extra return comes from picking better companies
   *within* the market. That is a few percentage points a year at best, and it comes unevenly.
4. **Quality exposure is already available cheaply.** Quality and value-tilted ETFs cost about
   0.15–0.30% a year. The system must beat those too, not only the S&P 500.
5. **Fixed costs only make sense above a certain portfolio size.** $30–40/month is $360–480/year:

   | Portfolio | System cost as % per year | Broad ETF |
   |---|---|---|
   | $25k | ~1.7% | 0.03–0.07% |
   | $100k | ~0.4% | 0.03–0.07% |
   | $500k | ~0.08% | 0.03–0.07% |

   That excludes your time, trading and currency-conversion costs, and dividend withholding taxes.
6. **The odds of beating the index are worse than they look.** Assume a strong result: 2% a year
   above the index, with 8% tracking error (normal for about 15 stocks). The chance of beating the
   index over 10 years is then only about 75–80%. If the true edge is 0–1%, the chance is roughly a
   coin flip, and you won't know which case you are in for 5–10 years.
7. **Some risks are specific to the markets chosen.** Hong Kong and Singapore have had long periods of
   weak index returns. There, "cheap compared with its own history" is often a permanent re-rating
   rather than a buying chance.
8. **The quality list looks backwards.** Ten-year medians show what *was* a great business. The index
   automatically adds the companies that are *becoming* great.

### Side by side

| | Continuous broad ETF | This system |
|---|---|---|
| Expected return | Market (~7–10% nominal over the long run) | Market ± a few %, with a wide range of outcomes |
| Odds of beating the index over 10 years | n/a (you get the index) | ~50–75%, depending on the true edge |
| Cost | ~0.05% / year | 0.1–2% / year, plus your time |
| Behavioural risk | Panic-selling | Panic-selling, overconfidence, giving up after a bad stretch |
| Effort | Minutes a year | Hours a week |

### How to use the system: keep the ETF as the core, run the system on a satellite

1. **Core: 70–90% in broad ETFs, bought continuously.** Never hold this back waiting for panics.
2. **Satellite: 10–30% run by this system.** Fund the panic reserve from new savings, not from the
   core.
3. **Use the regime panel on the core too.** In a deep panic, put extra new money into the *index*.
   That captures most of the panic rebound with no single-company risk.
4. **Make the journal compare every buy with the ETF (Step 11).** For each purchase, record what the
   same money would have earned in the benchmark ETF over the same dates. Compare against a quality
   ETF as well as the S&P 500.
5. **Set a stop rule now.** For example: if the satellite trails the index after costs over a full
   cycle (about 5 years), move it back into the core.
6. **Backtest before putting money in.** EDGAR's filing dates allow a backtest that uses only the
   numbers known at each date, from about 2009 onwards. One caveat: EDGAR only covers companies that
   filed recently or survived, so the backtest will look better than reality. If the results don't
   clearly beat a quality ETF and the S&P 500, take that seriously.

> **Analyst's note.** The system is a good tool for disciplined, well-researched satellite bets and
> for learning how businesses and markets behave. It is not a reliable replacement for a low-cost
> index fund. Its job is to earn its place against the index, measured honestly over a full cycle.

---

## Technology and cost summary

| Component | Choice | Monthly cost |
|---|---|---|
| Financial statements, insider trades, filings | SEC EDGAR | Free |
| Daily prices, all four markets | EODHD (free tier with record/replay cache in development) | $0 → ~$20 in production |
| Market stress indicators, FX rates | FRED, ECB/Frankfurter | Free |
| Data processing & scoring | Python worker, scheduled job on the homelab | $0 |
| Database | Postgres (existing homelab) | $0 |
| API | Kotlin / Spring Boot (existing homelab stack) | $0 |
| Dashboard | Next.js | $0 |
| AI analysts (later) | Claude Haiku for triage, Sonnet for analysis, batch processing; LangGraph orchestration | ~$20–40 |
| Singapore/HK fundamentals (later) | EODHD Fundamentals | ~$50–60 |

**Roadmap**

1. **Phase 0 — data validation.** EDGAR verified; EODHD check pending.
2. **MVP:** quality loop, daily opportunity scan, market fear panel, dashboard, journal. No AI.
3. **Alerts:** notifications for high-conviction candidates.
4. **AI analysts:** news, fundamentals, valuation, bear case, PM thesis.
5. **Full Asia coverage:** Singapore and Hong Kong fundamentals, REIT and bank models in full.

---

## Glossary

| Term | Meaning |
|---|---|
| **Beta** | How much a stock typically moves when the market (or its sector) moves. Beta 1.2 = moves 12% when the market moves 10% |
| **Book value** | Assets minus liabilities: the accounting net worth of a company |
| **Capex** | Capital expenditure: money spent on buildings, equipment and other long-lived assets |
| **CET1 ratio** | A bank's highest-quality capital as a share of its risk-weighted assets; higher = safer |
| **DCF** | Discounted cash flow: valuing a business as today's value of its future cash |
| **Drawdown** | How far a price is below its previous high |
| **EBIT / EBITDA** | Operating profit before interest and tax / additionally before depreciation and amortisation |
| **EDGAR** | The US Securities and Exchange Commission's public filings database |
| **Enterprise value (EV)** | Market value of shares + debt − cash: the price of the whole business |
| **FFO** | Funds from operations: the standard cash-earnings measure for REITs |
| **Free cash flow (FCF)** | Operating cash flow minus capex: cash truly available to owners |
| **GAAP / IFRS** | US and international accounting standards |
| **Intrinsic value** | What a business is worth based on the cash it will produce, regardless of its current price |
| **Margin of safety** | The discount of price to intrinsic value: your buffer against being wrong |
| **Moat** | A durable competitive advantage that protects a company's profits |
| **Percentile** | Position within a range. "5th percentile valuation" = cheaper than 95% of its history |
| **REIT** | Real estate investment trust: owns income-producing property and pays out most of its income |
| **ROE / ROIC** | Return on equity / return on invested capital: profitability relative to the money tied up |
| **Value trap** | A stock that looks cheap but keeps falling because the business is genuinely deteriorating |
| **VIX** | Index of expected US stock market volatility: the "fear gauge" |
| **XBRL** | Machine-readable tagging used in financial filings, which lets us read statements automatically |
