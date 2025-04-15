---
layout: default
title: Open-Source Tools
permalink: /tools/
---

# Open-Source Tools

Core Python backtesting and validation infrastructure maintained under [github.com/nullhypothesislab-signal](https://github.com/nullhypothesislab-signal).

## [purged-wf](https://github.com/nullhypothesislab-signal/purged-wf)

Leakage-free validation and analytics library built on `pandas`, `NumPy`, and `statsmodels`:

- **Splitters (`purged_wf.splitters`)** — `WalkForwardSplit`, `PurgedKFold`, and `CombinatorialPurgedCV` with label-overlap purging, post-test embargo windows, and out-of-sample path reconstruction.
- **Backtest Engine (`purged_wf.backtest`)** — Next-bar vectorized execution with explicit transaction costs (bps), rolling volatility targeting, and gross leverage caps.
- **Analytics (`purged_wf.analytics`)** — Sharpe, Sortino, max drawdown, Calmar, 95% VaR/CVaR, OLS alpha/beta attribution, and breakeven cost per unit of turnover.
