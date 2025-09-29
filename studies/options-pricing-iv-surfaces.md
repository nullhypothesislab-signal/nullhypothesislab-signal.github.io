---
layout: default
title: "Study 04: Black-Scholes & Binomial Options Pricer + IV Surfaces"
permalink: /studies/options-pricing-iv-surfaces/
---

# Study 04: Black-Scholes & Binomial Options Pricer + IV Surfaces

**Code:** [`study_04_options_pricer.py`](https://github.com/nullhypothesislab-signal/empirical-studies/blob/main/study_04_options_pricer.py)  
**Pricers:** Closed-form Black-Scholes-Merton and a Cox-Ross-Rubinstein (CRR) binomial tree  
**Contract used in the tables:** Spot `S = 100`, maturity `T = 1` year unless noted, continuous dividend yield `q = 0`  
**Assumptions:** Constant volatility, continuous compounding, European exercise for the Black-Scholes benchmark, American exercise allowed at every CRR node. Rates and vols below are model inputs, not a live option-chain snapshot.

## Setup

Black-Scholes prices a European option in closed form. The CRR tree discretizes the same lognormal diffusion into `N` up/down steps:

- `dt = T / N`
- `u = exp(sigma * sqrt(dt))`, `d = 1 / u`
- risk-neutral probability `p = (exp((r - q) * dt) - d) / (u - d)`

The tree then rolls the discounted payoff backward. For an American option, each node takes `max(continuation value, intrinsic value)`.

The calculations below use `r = 4.5%` and `sigma = 20%` for the convergence and early-exercise tables. Greeks are reported for a 30-calendar-day at-the-money option under a calm 15% implied-vol regime and a stressed 35% implied-vol regime.

## CRR European Call Convergence to Black-Scholes

Black-Scholes European call: `10.186111`. Matching European put: `5.785859`.

| Steps `N` | CRR Call | Abs. Error | Rel. Error |
| ---: | ---: | ---: | ---: |
| 25 | 10.258004 | 0.071893 | 0.7058% |
| 50 | 10.146329 | 0.039782 | 0.3905% |
| 100 | 10.166194 | 0.019917 | 0.1955% |
| 200 | 10.176146 | 0.009965 | 0.0978% |
| 400 | 10.181127 | 0.004984 | 0.0489% |

Absolute error roughly halves when `N` doubles, which is the expected CRR rate. The path is not monotone: `N = 25` sits above Black-Scholes, `N = 50` sits below, and later even-step prices approach from below. That sawtooth is the usual node-alignment effect when the strike falls on or between terminal nodes.

## American vs. European Put Early-Exercise Premium (`r = 4.5%`, `N = 400`)

| Strike `K` | European BS Put | European CRR Put | American CRR Put | Early-Exercise Premium | Premium / European CRR |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 80 | 0.7273 | 0.7268 | 0.7600 | 0.0332 | 4.56% |
| 90 | 2.4188 | 2.4205 | 2.5660 | 0.1456 | 6.01% |
| 100 | 5.7859 | 5.7809 | 6.2423 | 0.4614 | 7.98% |
| 110 | 11.0072 | 11.0084 | 12.1461 | 1.1377 | 10.34% |
| 120 | 17.8416 | 17.8388 | 20.2201 | 2.3812 | 13.35% |

At the same inputs, the ATM American call matches the European CRR call (`10.181127`), so the early-exercise premium is zero. That is the non-dividend result: exercising a call early throws away remaining time value and the interest on the strike.

## ATM Greeks: Calm 15% IV vs. Stressed 35% IV

`S = K = 100`, `T = 30/365`, `r = 4.5%`, `q = 0`. Vega is quoted per 1 volatility point. Theta is quoted per calendar day.

| Regime | Type | Price | Delta | Gamma | Vega (1%) | Theta / day |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| Calm 15% IV | Call | 1.9032 | 0.5428 | 0.0922 | 0.1137 | -0.0349 |
| Calm 15% IV | Put | 1.5340 | -0.4572 | 0.0922 | 0.1137 | -0.0226 |
| Stressed 35% IV | Call | 4.1813 | 0.5347 | 0.0396 | 0.1139 | -0.0725 |
| Stressed 35% IV | Put | 3.8121 | -0.4653 | 0.0396 | 0.1139 | -0.0603 |

## Key Takeaways

- **CRR is a numerical check on Black-Scholes, not a replacement for it.** At `N = 400`, the European call is within half a cent of the closed form on this contract. For European vanillas, Black-Scholes remains the faster benchmark.
- **Positive rates create a real American put premium.** At `r = 4.5%`, the ATM put is worth `0.4614` more alive as an American contract than as a European contract, and the premium rises as the put goes deeper in the money. Deep ITM puts can be exercised to collect interest on the strike cash.
- **A vol-regime jump reprices the whole Greek set, not just Vega.** Moving from 15% to 35% IV more than doubles the 30-day ATM call price (`1.90` to `4.18`) and roughly doubles daily Theta decay. ATM Gamma falls from `0.0922` to `0.0396` because the same spot move is a smaller fraction of a wider distribution. A book that was delta-hedged in the calm regime is a different book after the vol spike.
- **Constant-vol Black-Scholes is the quoting model, not a description of the surface.** Inverting the formula on listed prices produces the skew and term-structure shapes documented in the September 2025 notes. Those surfaces are the right cross-check against the backward-looking HMM volatility state in Study 03.

Related notes: [Binomial Trees vs. Black-Scholes](/notes/2025-09-02-binomial-trees-vs-black-scholes/), [Reading Implied-Volatility Surfaces and Delta-Gamma Hedging Drift](/notes/2025-09-28-implied-volatility-surfaces-and-greeks/).

---

[← Back to Empirical Studies](/studies/)
