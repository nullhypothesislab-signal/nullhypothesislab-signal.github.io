---
layout: default
title: Archive
---

# NullHypothesisLab-Signal

Independent quantitative research archive focused on market microstructure, statistical arbitrage, and systematic trading systems. Running since January 2025.

The live site is a dated log of hypotheses, tests, negative results, and the risk rules that survived those tests.

## Sections

- **[Research Notes](/notes/)** — 15 dated notes on backtest leakage, stationarity, cointegration, momentum, volatility targeting, HMM regimes, derivatives, and post-trade attribution.
- **[Empirical Studies](/studies/)** — 4 reproducible studies: Kalman pairs trading, sector ETF momentum, two-state HMM volatility regimes, and Black-Scholes / CRR options pricing.
- **[Open-Source Tools](/tools/)** — [`purged-wf`](https://github.com/nullhypothesislab-signal/purged-wf), the walk-forward, purged K-fold, and CPCV validation library.
- **[Paper-Trading System](/paper-trading/)** — Sample equity curve and the institutional-style risk controls: 10% vol target, 1% trade risk, -2% daily halt, and -8% / -12% drawdown breakers.
- **[About](/about/)** — Background, methodology principles, and contact.

## Recent Highlights

- [Study 04: Black-Scholes & CRR Binomial Options Pricer + IV Surfaces](/studies/options-pricing-iv-surfaces/) — CRR convergence, American put early-exercise premia at `r = 4.5%`, and ATM Greeks under 15% vs. 35% IV.
- [Study 03: Two-State Gaussian HMM for Volatility Regimes](/studies/hmm-volatility-regimes/) — Causal filtered regime probabilities and unthrottled vs. hard on/off vs. soft-throttle `SPY` overlays.
- [Paper-trading sample log, Jan–Nov 2025](/paper-trading/) — `$100,000` starting capital, daily CSV, and the risk-control specification.
- [Study 02: Cross-Sectional Sector ETF Momentum (12-1)](/studies/cross-sectional-etf-momentum/) — Long-only sector beta vs. dollar-neutral long-short after 5 bps costs.
- [Study 01: Pairs Trading with Static OLS, Rolling OLS, and Kalman Filters](/studies/pairs-cointegration-kalman/) — `XLF` / `KBE` hedge-ratio methods and out-of-sample drawdowns.
- [Early Notes on Order-Book Queue Position and Online Signal Weight Updates](/notes/2025-11-29-order-book-queue-and-online-updates/) — Queue risk, adverse selection, and slow online weight updates.
