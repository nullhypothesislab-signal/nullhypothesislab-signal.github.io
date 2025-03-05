---
layout: default
title: "Study 01: Pairs Trading with Static OLS, Rolling OLS, and Kalman Filters"
permalink: /studies/pairs-cointegration-kalman/
---

# Study 01: Pairs Trading with Static OLS, Rolling OLS, and Kalman Filters

**Code:** [`study_01_pairs_kalman.py`](https://github.com/nullhypothesislab-signal/empirical-studies/blob/main/study_01_pairs_kalman.py)  
**Universe:** `XLF` (Financial Select Sector SPDR) vs. `KBE` (SPDR S&P Bank ETF), daily adjusted closes (2019–2025)  
**Assumptions:** Next-bar execution, dollar-neutral gross normalization, 5 bps one-way transaction cost, entry at `|z| > 1.75`, exit at `|z| <= 0.25`.

## Setup

This is the first full write-up in the archive, so it is still a bit exploratory. I wanted one pair I already understood from the January notes, then three ways of estimating the hedge ratio after a 252-day formation window:

1. **Static OLS:** Fit `(alpha, beta)` once on the first 252 trading days and freeze both parameters and spread statistics out-of-sample.
2. **Rolling OLS (60d):** Re-estimate `(alpha, beta)` and spread z-score daily over a trailing 60-day window.
3. **Linear Kalman Filter:** Track `[alpha_t, beta_t]` as a slow random walk (`delta = 1e-5`, `obs_var = 5e-5`) and trade off the standardized one-step-ahead innovation error.

I picked `XLF`/`KBE` because the 2023 regional-bank mess is a clean stress case. I did not shop a long list of pairs and keep the winner.

## Out-of-Sample Results (2020–2025, Net of 5 bps/side)

Formation-window Engle-Granger p-value: `0.8288` (static formation beta: `1.021`). That p-value is ugly. I am leaving it in the write-up anyway.

| Method | Total Return | Net Sharpe | Max Drawdown | Annual Turnover |
| :--- | ---: | ---: | ---: | ---: |
| Static OLS | -2.30% | -0.01 | -16.99% | 0.51x |
| Rolling OLS (60d) | +0.97% | 0.06 | -10.88% | 14.41x |
| Kalman Filter | +4.06% | 0.60 | -0.68% | 2.04x |

## Key Takeaways

- **Static OLS breaks when the relationship shifts.** During the 2023 regional banking selloff, `KBE` diverged from broad financials (`XLF`). The frozen 2019 spread sat off-center and the book drew down -16.99%.
- **Rolling OLS adapts, but churns.** A 60-day window generated `14.41x` annual turnover as shock days entered and left the window. At 5 bps/side, costs ate nearly all of the gross spread capture. Net Sharpe ended at `0.06`.
- **Kalman filtering cut both drawdown and turnover on this pair.** Smooth updates brought annual turnover to `2.04x` and max drawdown to -0.68%, with total return `+4.06%` and net Sharpe `0.60`. Absolute return is still modest, and I already know it moves when I change the process-to-observation noise ratio.

I would not call this a finished pairs engine. It is one pair, one cost assumption, and a Kalman setup that looked better than the other two on this sample.

## Things that still bother me

- The formation-window cointegration p-value is `0.8288`. If the pair fails that check, why did I keep trading it at all? Maybe the later Kalman path is picking up a hedge that OLS on 2019 cannot see, or maybe I got lucky on one stress episode.
- Max drawdown under 1% for the Kalman book feels almost too clean. I want to re-run with a worse fill assumption and see if that number survives.
- I still have not checked a second pair with the same frozen settings. If `XLE`/`OIH` or `XLK`/`SMH` look totally different, this write-up is a case study, not a method.

---

[← Back to Empirical Studies](/studies/)
