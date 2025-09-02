---
layout: default
title: "Binomial Trees vs. Black-Scholes: Convergence and Early Exercise"
date: 2025-09-02
permalink: /notes/2025-09-02-binomial-trees-vs-black-scholes/
---

# Binomial Trees vs. Black-Scholes: Convergence and Early Exercise

*Date: September 2, 2025*

This fall I started digging into derivatives pricing so the archive is not limited to linear equity and ETF strategies. As a first concrete project, I implemented both the closed-form **Black-Scholes-Merton** model and a **Cox-Ross-Rubinstein (CRR) binomial tree** pricer in pure `NumPy`, then compared their prices and Greeks across strikes, maturities, and step counts.

For European options (which can only be exercised at expiration), Black-Scholes gives an exact formula in microseconds, assuming log-normal returns, constant volatility, and continuous hedging. The CRR binomial tree takes a different route: it breaks time to expiration into `N` discrete steps where the underlying can only move up by factor `u` or down by factor `d`, prices the payoff at expiration, and works backward through the tree using risk-neutral probabilities.

Testing convergence between the two turned up a neat numerical detail I had only read about before: **oscillating convergence**. As you increase the number of tree steps `N` from 20 to 200, the binomial price does not approach Black-Scholes smoothly from one side—it zig-zags slightly above and below the Black-Scholes value depending on whether `N` is even or odd, because the strike price lands either right on a tree node or right between two nodes. Averaging the `N` and `N+1` step prices—or using `N = 200+` steps—smooths out that sawtooth error to less than a penny on typical equity options.

Where the binomial tree earns its keep is **American options**, which make up almost all single-stock and ETF options traded in the US. Because an American option can be exercised at any time before expiration, Black-Scholes cannot price the early-exercise premium directly. Inside a binomial tree, handling early exercise takes literally one line of code at each backward node: take the maximum of the discounted continuation value and the immediate intrinsic payoff (`max(K - S, 0)` for a put).

Running the comparison confirmed two textbook rules directly in the numbers:

- For a **non-dividend-paying American call**, the early-exercise premium is zero—it is always worth more alive than exercised early, so the American binomial price matches the European Black-Scholes price.
- For a **deep in-the-money American put** when interest rates are positive (say, 4% to 5%), exercising early and collecting interest on the strike cash `K` beats waiting, so the American binomial price sits noticeably above Black-Scholes.

Next I want to invert the Black-Scholes pricer with a root-finder to back out implied volatility from option chains and visualize full implied-volatility surfaces and Greeks across shifting volatility regimes.

---

[← Back to Research Notes](/notes/)
