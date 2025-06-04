---
layout: default
title: "Volatility-Targeted Position Sizing and Drawdown Control"
date: 2025-06-03
permalink: /notes/2025-06-03-volatility-targeting-position-sizing/
---

# Volatility-Targeted Position Sizing and Drawdown Control

*Date: June 3, 2025*

One pattern kept showing up in both the pairs tests and last month's [sector momentum screens](/notes/2025-05-08-cross-sectional-sector-etf-momentum/): fixed dollar size behaves badly when volatility changes. A $10,000 position in a quiet week where an ETF moves 0.5% a day is not the same trade as $10,000 in a panic week where it swings 3.5%. If dollar size stays fixed, a lot of the worst drawdowns come from a handful of high-vol weeks.

This month I built a simple **volatility-targeting** module between the signal and execution:

`target_weight = target_annual_vol / estimated_annual_vol`

If the portfolio target is 10% annualized vol and trailing 20-day realized vol is 20%, scale to 0.5x. If realized vol drops to 8%, scale toward 1.25x, with a hard leverage cap so quiet stretches cannot lever the book up right before a spike.

To avoid reacting too slowly to a selloff, or too nervously to one noisy day, I tested a two-window blend: the **maximum** of 20-day and 60-day annualized vol as the denominator.

- When vol jumps, the fast 20-day estimate cuts size right away.
- When vol calms down, the slower 60-day estimate keeps size cautious until the calm actually sticks.

On the in-sample window this looked useful. Drawdowns got shallower, and the equity curve was less jumpy. Volatility targeting still does not turn a bad signal into a good one — if the signal has no edge, scaling just loses money more evenly.

The holdout is the problem. I re-ran the same overlay on the later walk-forward slice and the result moved around a lot depending on whether I used 20-day, 60-day, or the max blend, and on the exact vol target. A 15-day vs 25-day lookback changed the path more than I am comfortable with. Some holdout windows cut max drawdown; others just cut return and added rebalance drag. Works on the in-sample window, falls apart on the holdout — too sensitive to the lookback length, not promoting it.

Alongside that messy overlay, I still wrote down the hard risk limits I want in code before any paper-trading loop:

1. **Max risk per trade:** Never risk more than a fixed fraction of equity (e.g., 1% stop-distance risk) on any single spread or leg.
2. **Daily loss limit:** If realized + unrealized daily P&L drops below -2.0%, flatten or halt new entries until the next session.
3. **Drawdown circuit breaker:** If peak-to-trough portfolio drawdown breaches -8%, cut all position sizing in half until the equity curve recovers above -4%; at -12%, pause live trading and review the models.

Those limits are rules I can enforce without claiming the vol-target overlay is stable. The overlay itself stays parked until the lookback sensitivity is less ugly.

---

[← Back to Research Notes](/notes/)
