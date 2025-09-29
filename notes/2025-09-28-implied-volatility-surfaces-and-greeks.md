---
layout: default
title: "Reading Implied-Volatility Surfaces and Delta-Gamma Hedging Drift"
date: 2025-09-28
permalink: /notes/2025-09-28-implied-volatility-surfaces-and-greeks/
---

# Reading Implied-Volatility Surfaces and Delta-Gamma Hedging Drift

*Date: September 28, 2025*

Black-Scholes assumes volatility is a single constant number across every strike and expiration. The moment you invert the formula on real equity index or ETF option prices using Newton-Raphson (with a Brent fallback for deep out-of-the-money contracts where Vega is tiny), you immediately see that constant volatility is a fiction. Plotting implied volatility against strike (moneyness) and time to expiration gives a curved 3D sheet—the **implied-volatility surface**.

On equity index ETFs like `SPY` or `QQQ`, two structural shapes stand out almost all the time:

1. **Volatility skew across strikes:** Out-of-the-money puts trade at noticeably higher implied volatility than at-the-money calls. Markets crash faster than they rally, and institutions consistently pay up for downside crash protection, which pushes left-tail IV higher.
2. **Term structure across maturities:** In calm markets, longer-dated options usually carry slightly higher implied volatility than 1-week or 1-month options (contango). During a panic selloff, short-dated implied volatility spikes above long-dated volatility (backwardation), because traders expect huge swings *right now* and eventual calm later.

To understand what shifting volatility regimes actually do to an options book, I built a small **discrete delta-hedging simulator** on top of my Black-Scholes Greeks module. The textbook theory says that if you buy an option and continuously delta-hedge with the underlying, your P&L comes cleanly from the gap between realized volatility and implied volatility (Gamma scalping vs. Theta decay).

In discrete daily hedging, reality is messier:

- **Gamma and Vega shift across regimes:** When implied volatility jumps, at-the-money options lose a bit of Gamma while out-of-the-money options gain Delta and Vega. A book that looked delta-neutral yesterday morning is no longer neutral after a 2% gap down and a 5-point jump in implied volatility.
- **Hedging frequency vs. transaction costs:** Re-hedging delta every single day tracks the theoretical Black-Scholes P&L closely, but racks up underlying share turnover costs; hedging only when delta drifts past a tolerance band cuts costs dramatically while adding a small amount of path-dependent variance.

Even though my primary paper-trading system focuses on linear ETF portfolios for now, building the pricer, IV surface builder, and Greeks analyzer gave me a much sharper handle on how volatility regimes show up in option markets. The short-vs-long IV term structure is a cleaner forward-looking check to compare against the backward-looking HMM state from the [July regime note](/notes/2025-07-01-two-state-hmm-regime-detection/).

---

[← Back to Research Notes](/notes/)
