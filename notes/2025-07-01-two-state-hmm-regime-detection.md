---
layout: default
title: "Two-State Hidden Markov Models for Volatility Regime Detection"
date: 2025-07-01
permalink: /notes/2025-07-01-two-state-hmm-regime-detection/
---

# Two-State Hidden Markov Models for Volatility Regime Detection

*Date: July 1, 2025*

Volatility targeting reacts *after* daily swings have already started picking up. Following the [March note on purged k-fold](/notes/2025-03-19-purged-kfold-and-embargo-windows/), I tried to keep this regime test causal from the start: no shuffled folds, and no labels that peek at later days. This month I wanted to see if a simple statistical regime model—specifically a **two-state Gaussian Hidden Markov Model (HMM)**—could give a cleaner picture of whether the market is sitting in a "calm" state or a "stressed" state, and whether conditioning position sizes on that state helps pairs trading and momentum.

The idea behind a two-state HMM is simple: we assume the market switches back and forth between two hidden regimes—State 0 (low volatility, normal returns) and State 1 (high volatility, wider swings and sharper drawdowns). We cannot directly see a sign saying "today is State 1," so the model estimates the probability of each state from observable data like daily index returns and rolling realized volatility, along with a transition matrix that describes how likely the market is to stay in the current state or flip tomorrow.

I fit the model in Python using daily SPY returns and 10-day realized volatility. Right away, I ran into a classic look-ahead trap that is worth flagging: if you call standard smoothing (`predict_proba` on the whole series at once), the HMM uses *future* days to decide what state today was in! That produces gorgeous charts where the red "stress regime" turns on the exact day before every crash—and it is 100% fake in live trading.

To make the regime detector genuinely causal (usable in real time), you have to do two things:

1. Fit the HMM parameters only on an expanding or rolling past training window.
2. Compute **filtered** state probabilities at day `t` using only observations up through day `t`, never future observations.

Once I fixed the causal filtering, the regime probabilities became much noisier around turning points—sometimes flipping to 70% stress for three days and flipping right back—which is realistic. Even with that lag, the two states were still clearly separated: the high-volatility state captured almost all major drawdown periods, while the calm state covered steady grinding uptrends.

Testing it as a simple overlay on my pairs-trading strategy gave an interesting result. Using the HMM as a hard on/off switch (0% exposure in State 1) actually hurt slightly because some of the best mean-reversion rebounds happen right as volatility peaks. Instead, using the filtered probability of State 1 as a **soft throttle**—scaling position sizes down linearly as stress probability rises—trimmed the worst drawdowns without missing the entire recovery.

Next month I want to look closely at *why* pairs trading struggles in State 1: specifically, what happens to cross-asset correlations during market selloffs.

---

[← Back to Research Notes](/notes/)
