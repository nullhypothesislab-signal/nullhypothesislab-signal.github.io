---
layout: default
title: "What Happened When I Added Trading Costs to My Reversal Strategy"
date: 2025-02-02
permalink: /notes/2025-02-02-transaction-costs-kill-mean-reversion/
---

# What Happened When I Added Trading Costs to My Reversal Strategy

*Date: February 2, 2025*

Nothing humbles a backtest faster than adding trading costs. Earlier this month I tested a few quick "buy the dip, sell the bounce" rules on daily ETF prices. Buy after a sharp 2-day or 3-day drop, sell as soon as it bounced. With zero costs the charts climbed from bottom-left to top-right. Then I added 0.05% (5 basis points) per trade for spread and slippage, and almost every fast reversal rule went flat or negative. I just realized how little room those rules had in the first place.

If a fast rule flips in and out 80 times a year, that is 160 one-way trades. At 0.05% per side you lose 0.10% on every round trip, which is 8% a year. Pairs are worse: every entry trades two ETFs and every exit trades two ETFs, so four fills. Even at 0.03% per fill on liquid ETFs, that is 0.12% per round trip. When the average winner only makes 0.25% to 0.35%, nearly half the profit is gone. I think 5 bps is a fair starting guess for these ETFs. Still not sure if I am being too kind or too harsh.

There is also a sneaky daily-close problem. Sometimes an ETF finishes one day on the bid and the next day on the ask, even if nothing really happened. In a close-price spreadsheet that looks like a bounce a fast mean-reversion script loves to trade. In real life you usually pay the other side of the spread. So part of the zero-cost "profit" was never real.

I updated the backtester so every run prints three things:

- Before-cost return and Sharpe, just to see if the pattern exists at all.
- After-cost return at 5 bps and 10 bps per trade, counting every pair leg.
- Breakeven cost per trade: how much the strategy makes per dollar traded before costs.

That last number is the most useful check I have added. If a 2-day rule only makes 4 bps per trade before costs, it is basically dead unless you have professional execution. A slower rule that holds a spread for a few weeks, or rotates sectors once a month, and makes 25 to 40 bps per trade, might have room. This might be wrong, but I am dropping ultra-fast daily reversals and looking at slower signals with lower turnover.

## Open questions

- Is 5 bps even close for sector ETFs on a normal day, or do I need a wider number around opens and news?
- If I only trade slower signals, am I just hiding the cost problem by trading less often?

---

[← Back to Research Notes](/notes/)
