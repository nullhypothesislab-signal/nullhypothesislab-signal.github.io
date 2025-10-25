---
layout: default
title: "Post-Trade Performance Attribution: Separating Signal Alpha from Beta and Timing"
date: 2025-10-25
permalink: /notes/2025-10-25-post-trade-performance-attribution/
---

# Post-Trade Performance Attribution: Separating Signal Alpha from Beta and Timing

*Date: October 25, 2025*

Looking only at a strategy's total return or headline Sharpe ratio hides almost everything you need to know to improve it. A strategy that finishes a quarter up 4% could have a genuinely predictive signal—or it could have accidentally drifted net-long `SPY` during a rally while the actual trading signal lost money. This month I added an automated **performance attribution module** to my analytics pipeline so every backtest and paper-trading review breaks P&L into distinct buckets.

At the end of every evaluation window, the attribution report decomposes net returns into five pieces:

1. **Market Beta Exposure:** Regressing the strategy's daily returns against `SPY` tells me how much of the return was just passive market drift. For a supposedly dollar-neutral pairs or long-short momentum book, I want realized beta staying close to zero (ideally inside -0.10 to +0.10). If beta creeps to 0.30, the hedge ratio or vol-scaling layer needs fixing.
2. **Gross Signal Alpha:** The residual return after stripping out market beta, before costs. This is the only number that actually measures whether the entry/exit signal has predictive power.
3. **Volatility & Sizing Contribution:** Comparing the raw equal-weight signal return against the volatility-targeted return shows whether the sizing overlay actually improved the Sharpe ratio and cut max drawdown, or just added extra rebalance drag.
4. **Execution & Slippage Drag:** Comparing theoretical signal-bar close prices against actual next-bar fills (plus modeled spread/commission) isolates how much edge is lost to turnover and execution timing.
5. **Hit Rate vs. Payoff Ratio:** Splitting trades into winners and losers shows whether the strategy wins often with small gains (typical of mean reversion, where one tail loss is the main risk) or wins less than half the time with larger right-tail gains (typical of momentum).

Running this attribution check on my earlier backtests was eye-opening. On one sector-ETF pairs setup that looked decent on raw total return, almost 40% of the profit had come from small unintended beta drift during a strong equity quarter, while the pure spread alpha barely cleared transaction costs. Catching that in attribution saved me from promoting a mediocre pair into the live paper portfolio.

Going forward, every empirical study and monthly paper-trading summary in this archive will report beta-adjusted alpha, cost drag, and drawdown attribution alongside headline Sharpe—never just a single equity curve.

---

[← Back to Research Notes](/notes/)
