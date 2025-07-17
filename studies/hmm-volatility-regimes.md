---
layout: default
title: "Study 03: Two-State Gaussian HMM for Volatility Regimes"
permalink: /studies/hmm-volatility-regimes/
---

# Study 03: Two-State Gaussian HMM for Volatility Regimes

**Code:** [`study_03_hmm_regimes.py`](https://github.com/nullhypothesislab-signal/empirical-studies/blob/main/study_03_hmm_regimes.py)  
**Universe:** `SPY` (SPDR S&P 500 ETF Trust), daily adjusted closes  
**Data source:** Yahoo Finance, 2016-01-04 to 2025-11-28  
**Evaluation window:** 2018-01-18 to 2025-11-28 (1,978 sessions after the 504-day expanding-fit warmup)  
**Assumptions:** Next-bar execution, 5 bps one-way transaction cost, long-only `SPY` overlay. Features are the daily simple return and 10-day realized volatility. The HMM is refit every 21 sessions on an expanding window. State probabilities are **filtered**, not smoothed.

## Setup

A two-state Gaussian Hidden Markov Model treats the market as switching between a calm state and a high-volatility state. The state is not observed directly. The model infers it from the joint path of daily returns and 10-day realized volatility, plus a 2x2 transition matrix.

Two implementation details matter more than the headline Sharpe:

1. **No smoothing.** Calling a full-sample smoother uses future observations to label today. That produces clean regime charts and is unusable in live trading. This study uses the forward recursion only, so `P(stress_t)` depends on data through day `t`.
2. **Expanding causal fits.** Parameters are re-estimated every 21 sessions using only history available at that close. After each fit, the higher mean 10-day volatility state is labeled stress.

Three exposure rules sit on top of a fully invested `SPY` book:

- **Unthrottled:** Hold 100% `SPY` every session.
- **Hard On/Off:** Hold 100% when filtered `P(stress) < 0.50`, otherwise hold cash.
- **Soft-Throttle:** Set exposure to `1 - P(stress)`, so size declines linearly as the stress probability rises.

## Regime Diagnostics (2018-01-18 to 2025-11-28)

| Diagnostic | Value |
| :--- | ---: |
| Share of sessions with filtered `P(stress) >= 0.50` | 50.61% |
| Mean 10-day realized vol, calm sessions | 9.24% |
| Mean 10-day realized vol, stress sessions | 22.59% |
| Mean daily `SPY` return, calm sessions | +0.0905% |
| Mean daily `SPY` return, stress sessions | +0.0283% |
| Mean filtered `P(stress)` | 0.508 |

The two states separate cleanly on volatility. They do **not** isolate a rare crash regime: the high-vol state is occupied about half the time, because 10-day realized vol spends long stretches above its sample median. That occupancy is a feature of this specification, not a labeling error.

## Overlay Results (2018–2025, Net of 5 bps/side)

| Book | CAGR | Ann. Vol | Sharpe | Max Drawdown |
| :--- | ---: | ---: | ---: | ---: |
| Unthrottled | +13.83% | 19.59% | 0.76 | -33.72% |
| Hard On/Off | +4.93% | 8.10% | 0.63 | -11.57% |
| Soft-Throttle | +4.92% | 7.88% | 0.65 | -9.88% |

Sharpe is the annualized mean daily net return divided by daily volatility (`sqrt(252)`), with no cash-rate subtraction. Average exposure was 0.494 for Hard On/Off and 0.492 for Soft-Throttle. Annualized turnover was 9.05x and 11.13x respectively.

## Key Takeaways

- **The causal filter is noisier than a smoothed chart, and that is the point.** Filtered stress probabilities flip around turning points. Any backtest that uses `predict_proba` on the full series is leaking future information.
- **Hard de-risking cuts the left tail and also cuts the equity premium.** Unthrottled `SPY` compounded at 13.83% with a -33.72% drawdown. Both throttles roughly halved volatility and lifted the worst drawdown into the -10% to -12% range, but CAGR fell to about 4.9% because the book sat in cash through a large share of the sample, including recoveries.
- **Soft-Throttle is the cleaner overlay of the two.** Hard On/Off and Soft-Throttle finished with almost the same CAGR, but the soft rule posted a slightly higher Sharpe (0.65 vs. 0.63) and a smaller max drawdown (-9.88% vs. -11.57%). That matches the July 2025 note: some of the best rebounds start while volatility is still elevated, so a linear scale-down is less brittle than a binary switch.
- **This overlay is a risk tool, not a return engine.** On a long-only equity sleeve, the HMM mostly trades away upside beta in exchange for a shallower path. It belongs in the paper-trading risk stack as a throttle, not as a standalone alpha signal.

Related notes: [Two-State Hidden Markov Models for Volatility Regime Detection](/notes/2025-07-01-two-state-hmm-regime-detection/), [Correlation Regime Shifts](/notes/2025-08-05-correlation-breakdown-in-stress-regimes/), [Volatility-Targeted Position Sizing](/notes/2025-06-03-volatility-targeting-position-sizing/).

---

[← Back to Empirical Studies](/studies/)
