---
layout: default
title: "Study 02: Cross-Sectional Sector ETF Momentum (12-1)"
permalink: /studies/cross-sectional-etf-momentum/
---

# Study 02: Cross-Sectional Sector ETF Momentum (12-1)

**Code:** [`study_02_sector_momentum.py`](https://github.com/nullhypothesislab-signal/empirical-studies/blob/main/study_02_sector_momentum.py)  
**Universe:** 10 US Select Sector SPDR ETFs (`XLK`, `XLF`, `XLE`, `XLV`, `XLI`, `XLP`, `XLY`, `XLU`, `XLB`, `XLRE`), daily adjusted closes (2017–2025)  
**Assumptions:** Monthly month-end rebalance, 12-1 trailing return rank (252d return skipping most recent 21d), next-bar execution, 5 bps one-way cost.

## Results (2018–2025, Net of 5 bps/side)

| Portfolio | CAGR | Ann. Vol | Net Sharpe | Max Drawdown | Breakeven Cost |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Long-Only Top-3 (Eq) | +11.27% | 19.80% | 0.64 | -30.20% | 320.1 bps |
| Long-Short 3x3 (Eq) | -0.87% | 8.35% | -0.06 | -16.64% | -7.7 bps |
| Long-Short 3x3 (InvVol) | -1.15% | 7.89% | -0.11 | -17.34% | -12.8 bps |

## Key Takeaways

- **Long-only momentum is mostly equity beta.** Holding the top 3 sectors compounded at 11.27% with massive breakeven cost headroom (320 bps/trade), but carried nearly 20% annualized volatility and a -30.20% drawdown—confirming that most of its return came from market drift rather than pure cross-sectional alpha.
- **Naive dollar-neutral sector momentum failed over 2018–2025.** Stripping out market beta via a 3-long / 3-short book cut volatility more than in half (to ~8%), but sharp sector rotations (such as 2020–2022 Energy/Tech reversals) left net returns slightly negative—a clean negative result worth keeping out of a standalone live allocation.
- **Inverse-volatility scaling reduced portfolio volatility** (7.89% vs. 8.35%), confirming that risk-weighting keeps high-vol sectors from dominating the book, even when the underlying raw signal lacks standalone long-short alpha.

---

[← Back to Empirical Studies](/studies/)
