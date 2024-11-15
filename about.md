---
layout: default
title: About
permalink: /about/
---

# About NullHypothesisLab-Signal

**NullHypothesisLab-Signal** is an independent quantitative research archive focused on market microstructure, statistical arbitrage, and systematic trading systems. The archive started in January 2025 as a public log to keep my research honest: every hypothesis, test, negative result, and code module is written down with dates and reproducible scripts.

## Author

I am **Sami-ur-Rahman Saqib**, a high-school senior on an applied mathematics track in New York. My coursework and self-study focus on calculus, probability and statistics, stochastic processes, time-series econometrics, and portfolio theory.

## Research Focus

The archive covers four main areas:

1. **Statistical Arbitrage & Pairs Trading** — Dollar-neutral long-short equity and ETF portfolios built on Engle-Granger cointegration, Kalman filter dynamic hedge ratios, and spread mean-reversion models with realistic transaction costs.
2. **Validation & Backtesting Infrastructure** — Open-source Python tools for data ingestion, signal generation, walk-forward validation, combinatorial purged cross-validation (CPCV), and automated performance attribution.
3. **Regime Detection & Derivatives** — Simple Hidden Markov Models for volatility and correlation regime switching, alongside Black-Scholes and binomial-tree options pricers for implied-volatility surfaces and Greeks analysis.
4. **Live Paper-Trading & Risk Controls** — A live paper-trading loop tracked with a public equity curve under strict risk rules: volatility-targeted position sizing, hard max risk per trade, daily loss limits, and drawdown circuit breakers.

## Active & Planned Modules

- Order-book simulation experiments for studying queue position, spread capture, and market impact.
- Simple online learning updates for adapting signal weights as cross-sectional correlations shift.
- Cross-sectional momentum screens across liquid sector ETFs.

## Methodology Principles

- **Default to the null hypothesis.** Most trading ideas fail out-of-sample. A clean negative result is worth publishing if it prevents overfitting later.
- **No leakage.** Purging, embargoing, and walk-forward splits are mandatory before looking at Sharpe ratios.
- **Costs are part of the signal.** Every backtest includes explicit commission and slippage assumptions.
- **Reproducible Python.** All experiments rely on standard scientific Python (`pandas`, `NumPy`, `statsmodels`, `Matplotlib`, `scikit-learn`) so anyone can clone and re-run them.

## Links

- **GitHub:** [github.com/NullHypothesisLab-Signal](https://github.com/NullHypothesisLab-Signal)
- **Archive Site:** [nullhypothesislab-signal.github.io](https://nullhypothesislab-signal.github.io)
- **Contact:** samiurrahmansaqib@gmail.com

*Disclaimer: Nothing in this archive is investment advice. All strategies, code, and paper-trading results are for educational and quantitative research purposes only.*
