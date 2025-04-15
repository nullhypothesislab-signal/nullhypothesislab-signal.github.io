---
layout: default
title: "Walk-Forward Validation vs. Combinatorial Purged Cross-Validation"
date: 2025-04-14
permalink: /notes/2025-04-14-walk-forward-vs-cpcv/
---

# Walk-Forward Validation vs. Combinatorial Purged Cross-Validation

*Date: April 14, 2025*

This month I finished the first clean version of my validation library (`purged-wf`), which supports both **Walk-Forward Validation** and **Combinatorial Purged Cross-Validation (CPCV)**. Before using them across all my studies, I wanted to write down how the two methods differ and why I now run both instead of picking just one.

Walk-forward validation is the most intuitive way to simulate real life. You train or pick parameters on an earlier window (say, 2020–2021), lock them in, and test on the next unseen window (say, the first half of 2022). Then you slide the window forward, refit, and test on the second half of 2022, repeating until you reach the present. Every single test trade only uses past data, and you end up with one clean chronological out-of-sample equity curve.

The downside of walk-forward validation is that it only tests **one single historical path**. Suppose your strategy happened to get lucky during one specific two-year stretch, or got hit by one weird crash right after a refit. With only one out-of-sample path, it is hard to tell whether the result is robust or just a fluke of the exact calendar order. Walk-forward also wastes a lot of early data—the first training window never gets tested out-of-sample at all.

CPCV fixes that single-path limitation. Instead of sliding a window forward once, you split the entire timeline into `N` contiguous groups (for example, `N = 6` groups) and choose every possible combination of `k` groups (say, `k = 2`) to hold out as the test set, while applying purging and an embargo gap around every boundary. With `N = 6` and `k = 2`, there are 15 train/test splits, and you can stitch the out-of-sample test pieces together into 5 completely distinct full-length backtest paths.

Instead of one single Sharpe ratio, CPCV gives you a **distribution of out-of-sample Sharpe ratios**. That makes overfitting much easier to spot. If a strategy looks strong on one lucky path but turns negative on half the other paths, it fails the check—even if a single walk-forward run looked fine.

That said, CPCV does not replace walk-forward validation. Because CPCV sometimes trains on data from *after* a test block to evaluate an earlier block, it assumes the underlying pattern is roughly time-symmetric and cannot catch strategies whose rules only make sense strictly forward in time (like an expanding-window regime filter).

My standard workflow going forward is two-stage:

1. Run **CPCV** first to check the distribution of out-of-sample Sharpe ratios and see whether the idea survives across different market periods.
2. Run **Walk-Forward** second to verify the realistic chronological equity curve, parameter stability, and live drawdown profile.

If an idea looks weak on either one, I drop it.

---

[← Back to Research Notes](/notes/)
