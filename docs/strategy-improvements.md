# Strategy Improvements — Proposed Changes to the Approach

*Proposed changes to [approach.md](approach.md), not yet built into it. They are listed in order of
expected impact on the likelihood of profit and of beating a broad index fund.*

> **Not financial advice.** These are design proposals for the screening tool and the process around it.

The biggest gains come from cutting what drags returns down: idle cash, selling winners too early,
and owning too few stocks. Extra signals help less.

---

## The three changes that matter most

### 1. Don't hold cash while you wait. Hold quality instead

*Affects: Step 4 (regime), Step 10 (buying).*

This is the biggest drag in the current plan. Change the satellite so it is **always invested**:

- In calm markets, hold the top-ranked quality companies at fair prices, or a quality ETF (e.g. QUAL).
  Use that holding as your "parking spot".
- When a panic candidate appears, **switch** from the parking spot into it. Don't wait in cash for
  the panic.
- New rule: a candidate must offer a clearly higher expected return than the parking spot. Being
  cheap is not enough on its own.

You still earn the quality premium in calm years, and you still get to buy in panics. Cash drag
mostly disappears.

### 2. Stop selling at "base intrinsic value"

*Affects: Step 10 (selling).*

The current rule ("price reached full value → sell") cuts off your biggest winners. Those are the
few stocks that produce most long-term returns. A quality compounder's value **grows every year**,
so a sell target fixed at today's estimate falls further behind each year. Change it to:

- Re-estimate intrinsic value every year. Don't sell at the original target.
- Sell for valuation only at an extreme, for example price above **~150% of base value**.
- Otherwise sell only when the thesis breaks or a clearly better use for the money appears.

You also trade less and pay less tax.

### 3. Scale the required margin of safety to quality

*Affects: Step 7 (margin of safety), Step 8 (ranking).*

A flat 25–35% margin of safety means you will almost never own the best businesses, because they
rarely get that cheap even in panics. Buffett's later approach was "a wonderful company at a fair
price". Tier it:

| Quality tier | Required margin of safety |
|---|---|
| Top 10% (exceptional, durable ROIC) | 10–15% |
| Rest of the wonderful list | 25–35% |
| HK, state-controlled, VIE structures | 40%+ or exclude |

---

## Changes to the strategy rules

### 4. Own 20–30 stocks, not 5–15

*Affects: Step 10 (sizing and diversification).*

Equal-weight them, cap each position at 5% and each sector at 25%. Expected return barely changes,
but the chance of a disastrous result falls a lot. This raises the *likelihood* of profit more than
any signal does.

### 5. Check whether quality is improving or fading, not just its average

*Affects: Step 3 (quality score).*

Ten-year medians miss moats that are eroding. Add:

- **ROIC trend**: last 3 years compared with the 10-year median. A falling ROIC is an early sign of
  moat erosion.
- **Gross profit / assets**: in academic tests this has been a more reliable profitability measure
  than ROIC.
- **Accruals**: when earnings run well ahead of cash flow, future returns have tended to be poor.
- **Reinvestment**: ROIC × reinvestment rate ≈ growth. A 25% ROIC with nothing to reinvest in
  compounds slowly.

### 6. Confirm before buying the second and third tranches

*Affects: Step 10 (staged entry).*

Don't add just because the price fell further. Add after an earnings report confirms the thesis, and
only if the company-specific part of the decline (Step 5.3) isn't growing. Avoid a 12-month momentum
filter: momentum strategies have crashed at panic bottoms, such as 2009.

### 7. Set panic buying rules in advance, tied to the regime panel

*Affects: Step 4 (regime), Step 10 (buying).*

For example: deploy ⅓ of new money into candidates at an index drawdown of −15%, ⅓ at −25%, ⅓ at
−35% or after 6 months, whichever comes first. If you pre-commit, fear can't change the plan in the
moment.

---

## Scope and cost

### 8. Start with the US only

*Affects: Step 1 (universe), roadmap.*

That is where data quality, insider data and governance are strongest. Add Canada next. Keep HK and
SG on the watchlist until the US satellite has a track record, and don't pay ~$50–60/month for their
fundamentals before then.

### 9. Add AI only if the journal shows it helps

*Affects: Step 9 (AI analysts), Step 11 (journal).*

Track whether its bear cases actually predicted value traps. Every dollar a month you spend raises
the bar the strategy has to beat.

### 10. Keep trading low

*Affects: Step 10.*

Hold for years, use a low-cost broker, and check where your holdings are domiciled for dividend
withholding tax. Tax and trading costs are a guaranteed loss of return.

---

## Validation, before real money

### 11. Write the rules down first, then backtest on data never used to set them

Fix the rules, then test them on 2009–2026 using only the numbers known at each date. Tune nothing
using that period. If a factor doesn't improve the result, remove it.

### 12. Paper-trade for 6–12 months

Use the journal, with the ETF comparison running from day one (see "Benchmark and expectations" in
[approach.md](approach.md)).

---

## One honest caveat

The likelihood of *any* profit depends mostly on how long you hold. Over most 10–15 year periods,
diversified US equities have been positive. The likelihood of *beating the index* depends on having a
real edge and keeping costs low. Changes 1–4 improve both. The rest mainly improve the odds of beating
the index, or help you find out sooner whether the system has an edge.
