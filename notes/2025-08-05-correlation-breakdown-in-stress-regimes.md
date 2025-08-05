---
layout: default
title: "Correlation Regime Shifts: Why Dollar-Neutral Pairs Correlate in Selloffs"
date: 2025-08-05
permalink: /notes/2025-08-05-correlation-breakdown-in-stress-regimes/
---

# Correlation Regime Shifts: Why Dollar-Neutral Pairs Correlate in Selloffs

*Date: August 5, 2025*

Following up on last month's HMM regime note, I wanted to understand a painful pattern that keeps showing up in my multi-pair backtests: on paper, running five or six dollar-neutral ETF pairs at once looks nicely diversified. During normal markets, the individual spreads barely correlate with each other—when one spread is underwater, another is reverting and smoothing out the equity curve. Then a sharp market selloff hits, and suddenly four of the five pairs lose money on the exact same day.

To see what was actually happening, I computed rolling 30-day average pairwise correlations across both the underlying sector ETFs and the daily returns of my individual pair spreads, then grouped the days by the two-state volatility regime from July's HMM.

Two separate effects show up during stress regimes:

First, **underlying asset correlations jump toward 1.0**, which sounds like it should *help* pairs trading, except that **beta differences widen at the same time**. In a broad risk-off selloff, higher-beta sub-sectors (like regional banks `KBE`, oil services `OIH`, or semiconductors `SMH`) drop much faster than their broader sector benchmarks (`XLF`, `XLE`, `XLK`). Even if a pair was dollar-neutral and hedged using a calm-market Kalman beta, the realized beta jumps during a panic. Every pair where you happen to be long the higher-beta leg turns into an accidental levered long bet on the market right when the market is falling.

Second, **spread-to-spread correlations spike** because multiple pairs share the same hidden factor exposure—usually liquidity, size, or market beta. You think you have six independent mean-reversion bets, when in reality you have six versions of "long high-beta / short defensive" all getting hit by the same macro wave.

Measuring this directly changed how I think about portfolio construction for pairs:

- Checking cointegration pair-by-pair is not enough; you also have to track the **rolling correlation matrix of the active spread returns** themselves.
- When average cross-sector correlation jumps above its historical 80th percentile (a simple correlation regime flag), effective diversification disappears. Keeping full leverage on five pairs in that state is functionally identical to concentrating 3x–4x risk into one trade.
- Adding a portfolio-level beta neutralization check—or simply throttling gross exposure when both volatility and average pairwise correlation spike together—prevents a single stress week from wiping out six months of spread capture.

That gives me a clear two-part regime filter for the paper-trading system: volatility state from the HMM plus average pairwise correlation across the ETF universe.

---

[← Back to Research Notes](/notes/)
