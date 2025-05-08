---
layout: default
title: "Cross-Sectional Momentum Screens Across US Sector ETFs"
date: 2025-05-08
permalink: /notes/2025-05-08-cross-sectional-sector-etf-momentum/
---

# Cross-Sectional Momentum Screens Across US Sector ETFs

*Date: May 8, 2025*

Up until now, almost all of my experiments have been mean-reversion strategies — betting that stretched spreads snap back. This month I wanted to test the opposite: **cross-sectional momentum**, where you rank a basket of assets by recent performance, buy the strongest ones, and either short the weakest (dollar-neutral) or hold only the top tier (long-only).

I used the 11 standard US S&P Select Sector ETFs (`XLK`, `XLF`, `XLE`, `XLV`, `XLI`, `XLP`, `XLY`, `XLU`, `XLB`, `XLRE`, `XLC`) because they are liquid and cheap to trade. Following the usual papers, I ranked them at month-end on trailing 6-month or 12-month return while **skipping the most recent month** (`12-1` or `6-1`). Skipping the last 21 trading days matters because 1-month returns often mean-revert a bit and drag on the medium-term trend.

Still using the same cost assumptions from the [February transaction-cost note](/notes/2025-02-02-transaction-costs-kill-mean-reversion/): 5 bps one-way, next-bar fills, and a breakeven-cost print next to the headline Sharpe. I ran this through the walk-forward pipeline from April.

Turnover is tiny compared with pairs trading. Monthly rebalance means far fewer trades, so costs are not the first thing that kills it. That part held up.

The two books still behave like different animals. Long-only top-3 basically acts like an equity portfolio tilted toward whichever sectors are leading. It made money over the sample, mostly because the US stock market drifts up, and it still took big hits in broad selloffs. Going dollar-neutral (long top 3, short bottom 3) cut volatility, *but* it introduced **momentum crashes**. When beaten-down sectors suddenly rip higher and the leaders sell off, the long-short book gets squeezed on both sides. In a week you can give back months of slow gains.

I also tried scaling each sector inversely by its recent 60-day volatility instead of equal dollars. High-vol sectors like `XLE` or `XLK` move more per day than `XLU` or `XLP`, so equal dollars is not actually risk-neutral. Inverse-vol made the daily P&L less dominated by the jumpy legs. It did **not** turn the long-short book into something I would promote. After 5 bps costs, the dollar-neutral versions finished around flat to slightly negative over the later walk-forward windows, and the inverse-vol version was not better on Sharpe. Long-only still looks like mostly beta.

Doesn't survive realistic costs on the market-neutral book. Parking this for now. The long-only sleeve is a beta tilt, not a standalone signal, and I do not want to dress that up as alpha.

---

[← Back to Research Notes](/notes/)
