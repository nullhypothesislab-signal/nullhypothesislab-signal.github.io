---
layout: default
title: "Why Standard K-Fold Fails on Financial Time Series"
date: 2025-03-19
permalink: /notes/2025-03-19-purged-kfold-and-embargo-windows/
---

# Why Standard K-Fold Fails on Financial Time Series

*Date: March 19, 2025*

After last month's Kalman filter tests, I wanted a proper way to check whether a strategy's settings actually generalize instead of just memorizing one stretch of history. In regular machine learning tutorials using `scikit-learn`, the default answer is K-Fold cross-validation: shuffle your rows, split them into five pieces, train on four pieces, and test on the fifth. I tried that on a simple ETF return-prediction dataset, and the test accuracy jumped way higher than anything I had seen before. Naturally, that meant something was broken.

There are two big reasons standard K-Fold leaks future information on financial data.

First, shuffling breaks time order. Stock and ETF prices are not independent rows like photos of cats and dogs. If Monday and Wednesday are in your training set and Tuesday is in your test set, your model can practically guess Tuesday's price move just by interpolating between the days around it. Even if you turn off shuffling and split the timeline into contiguous blocks, there is still a second, sneakier leak at the edges of every block.

Suppose your strategy tries to predict the next 10 trading days of return (a 10-day holding period). If the test block starts on June 1, then the training row from May 25 uses a label that stretches from May 25 to June 8—right into the test block! That means the training set has literally seen part of the test period's outcome. On the other side of the test block, the first few rows after the test set ends are heavily correlated with the last days of the test set because market volatility and trends persist for days or weeks.

While reading Marcos López de Prado's notes on financial backtesting, I found the two clean fixes for this: **purging** and **embargoing**.

- **Purging** means removing any training observation whose holding period overlaps in time with any observation in the test fold. If a label looks 10 days ahead, you drop the last 10 days of training data right before the test fold starts.
- **Embargoing** means adding a small buffer gap right *after* the test fold ends before training data resumes (for example, skipping 1% to 2% of the total dataset—roughly 10 to 20 trading days on a multi-year series). That stops serial correlation from leaking test-fold behavior into the immediately following training fold.

Once I wrote a small `PurgedKFold` splitter in Python and re-ran my tests, the suspiciously high test scores immediately dropped back down to earth. That was a relief—a lower score you can trust is infinitely more useful than a high score caused by boundary leakage. Next month I want to compare this purged cross-validation approach against classic walk-forward testing and turn both into a reusable Python package for the rest of the archive.

---

[← Back to Research Notes](/notes/)
