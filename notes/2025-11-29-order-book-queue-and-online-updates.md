---
layout: default
title: "Early Notes on Order-Book Queue Position and Online Signal Weight Updates"
date: 2025-11-29
permalink: /notes/2025-11-29-order-book-queue-and-online-updates/
---

# Early Notes on Order-Book Queue Position and Online Signal Weight Updates

*Date: November 29, 2025*

With the core validation library, empirical studies, and paper-trading risk rules in place, I spent November sketching out the next two research modules for 2026: a simple **limit order book (LOB) simulator** and **online learning updates** for combining multiple signals. Both are still early experiments, so this note just documents the problem setup and initial observations.

### 1. Order-Book Simulation & Queue Position

Back in the [February transaction-cost note](/notes/2025-02-02-transaction-costs-kill-mean-reversion/), I saw how paying 5 bps of spread and slippage destroys short-horizon mean reversion. The natural question is: what if you post passive limit orders at the best bid or ask instead of crossing the spread with market orders?

To study that honestly, you cannot assume every limit order fills the moment price touches your level. Real exchanges match orders in price-time priority, which means **queue position** matters. I built a lightweight discrete-event simulator in Python that tracks a single price level's queue ahead of my order, models arrivals of market orders and cancellations, and tracks two competing risks:

- **Non-fill risk:** Price touches your bid, never trades through the queue ahead of you, and runs away in the direction you predicted—so you miss your best trades.
- **Adverse selection:** Your limit buy fills *instantly* right when informed sellers are sweeping the book, meaning the trades you actually get filled on tend to move against you right after the fill.

Even in a toy simulator, adverse selection explains why passive execution is not a free lunch: your fill rate is highest on your worst trades and lowest on your best trades.

### 2. Simple Online Learning for Signal Weights

Right now, combining my mean-reversion spreads and cross-sectional momentum screens uses static weights (or simple inverse-volatility weights). In practice, some quarters strongly favor momentum while others favor mean reversion. Instead of refitting a heavy model from scratch every month, I am testing simple **exponentially weighted online updates** (similar to the Hedge / Multiplicative Weights algorithm) that nudge weights slightly toward whichever sub-strategy has delivered better recent risk-adjusted return, with a strict weight floor and learning-rate cap so it never chases one lucky week.

Early tests show that a slow learning rate helps smooth out regime transitions without blowing up turnover, while a fast learning rate just buys whatever worked last week right before it mean-reverts. I will publish full notebooks once both modules pass walk-forward and CPCV checks cleanly.

---

[← Back to Research Notes](/notes/)
