---
layout: default
title: Paper Trading
permalink: /paper-trading/
---

# Paper-Trading System

This page documents the paper-trading architecture and the risk controls that sit between the signal engine and the execution layer. The equity curve below is a **reproducible sample paper-trading log**, not a broker fill tape. Starting capital is `$100,000`. The sample covers `2025-01-02` through `2025-11-28`.

**Log file:** [`equity_curve.csv`](/paper-trading/equity_curve.csv)  
**Market data:** Yahoo Finance `SPY` adjusted closes, with HMM warmup history from 2016-01-04  
**Sample book:** Long-only `SPY` sleeve used to exercise the full risk stack on a liquid instrument

## Architecture

The daily loop is deliberately small:

1. **Signal / sleeve.** For this sample log, the only traded instrument is `SPY`. Live research sleeves (pairs, sector momentum) plug into the same sizing and halt layer.
2. **Volatility estimator.** Trailing 20-day and 60-day realized volatility, annualized with `sqrt(252)`.
3. **Regime filter.** Causal two-state Gaussian HMM on `SPY` daily returns and 10-day realized volatility, using filtered `P(stress)` only. See [Study 03](/studies/hmm-volatility-regimes/).
4. **Position sizer.** Volatility target, per-trade risk cap, gross leverage cap, then the HMM soft-throttle.
5. **Risk gates.** Daily loss halt and peak-to-trough circuit breakers.
6. **Ledger.** End-of-day equity, return, drawdown, 20-day realized vol, session gross exposure, and regime state written to the CSV.

Execution in the sample is next-bar: the weight held during session `t` is the target computed at the prior close. Rebalances pay 5 bps one-way.

## Risk Controls

These are the same limits written down in the [June 2025 risk note](/notes/2025-06-03-volatility-targeting-position-sizing/):

| Control | Rule |
| :--- | :--- |
| Volatility target | `10%` annualized. Denominator is `max(vol_20d, vol_60d)`. |
| Gross leverage cap | `1.50x` |
| Max risk per trade | `1%` of equity, using a stop distance of `2.0` times 20-day daily sigma |
| Soft regime throttle | Multiply target weight by `1 - P(stress)` |
| Daily loss limit | If close-to-close P&L is `<= -2.0%`, flatten and halt new entries for the next session |
| Drawdown throttle | At `-8%` peak-to-trough, cut size in half until equity recovers above `-4%` |
| Drawdown pause | At `-12%`, pause the book until drawdown recovers above `-8%` |

The 20d/60d max-vol rule is asymmetric on purpose. A sudden jump lifts the 20-day estimate immediately. After a storm, the slower 60-day estimate keeps size cautious until calm conditions persist.

The 1% stop-distance rule is a **sizing constraint**, not a guaranteed fill. A gap can still lose more than 1% of equity in one session. The daily loss limit then blocks the following session.

## Sample Equity Curve (Jan 2025 – Nov 2025)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 260" role="img" aria-label="Sample paper-trading equity curve, January through November 2025" style="width:100%;height:auto;background:#ffffff;border:1px solid #e4e4e7;">
<rect x="0" y="0" width="740" height="260" fill="#ffffff"/>
<line x1="58" y1="224.0" x2="724" y2="224.0" stroke="#e4e4e7" stroke-width="1"/>
<text x="50" y="228.0" text-anchor="end" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">96,902</text>
<line x1="58" y1="172.0" x2="724" y2="172.0" stroke="#e4e4e7" stroke-width="1"/>
<text x="50" y="176.0" text-anchor="end" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">99,625</text>
<line x1="58" y1="120.0" x2="724" y2="120.0" stroke="#e4e4e7" stroke-width="1"/>
<text x="50" y="124.0" text-anchor="end" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">102,349</text>
<line x1="58" y1="68.0" x2="724" y2="68.0" stroke="#e4e4e7" stroke-width="1"/>
<text x="50" y="72.0" text-anchor="end" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">105,072</text>
<line x1="58" y1="16.0" x2="724" y2="16.0" stroke="#e4e4e7" stroke-width="1"/>
<text x="50" y="20.0" text-anchor="end" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">107,796</text>
<text x="58.0" y="248" text-anchor="start" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">2025-01</text>
<text x="225.2" y="248" text-anchor="middle" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">2025-03</text>
<text x="392.5" y="248" text-anchor="middle" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">2025-06</text>
<text x="559.7" y="248" text-anchor="middle" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">2025-09</text>
<text x="724.0" y="248" text-anchor="end" font-size="11" font-family="ui-monospace, Menlo, Consolas, monospace" fill="#52525b">2025-11</text>
<polyline fill="none" stroke="#0f172a" stroke-width="1.8" points="58.0,164.8 60.9,164.9 63.9,164.8 66.8,166.1 69.7,166.1 72.7,169.4 75.6,169.4 78.5,169.4 81.5,161.2 84.4,161.2 87.3,160.9 90.3,160.8 93.2,160.6 96.1,160.5 99.1,161.2 102.0,166.5 104.9,166.0 107.9,166.7 110.8,165.8 113.7,169.9 116.7,176.5 119.6,169.6 122.5,165.2 125.5,161.4 128.4,172.2 131.3,164.7 134.3,163.7 137.2,167.8 140.1,154.8 143.1,154.9 146.0,150.9 149.0,147.6 151.9,153.8 154.8,179.5 157.8,184.1 160.7,190.2 163.6,189.6 166.6,212.9 169.5,197.0 172.4,204.3 175.4,204.3 178.3,204.3 181.2,204.3 184.2,204.3 187.1,204.3 190.0,204.3 193.0,204.3 195.9,204.3 198.8,204.3 201.8,204.3 204.7,204.3 207.6,204.3 210.6,204.3 213.5,204.3 216.4,204.3 219.4,204.4 222.3,204.4 225.2,204.4 228.2,204.4 231.1,204.4 234.0,204.4 237.0,204.4 239.9,204.9 242.8,204.9 245.8,204.9 248.7,204.9 251.6,204.9 254.6,204.9 257.5,204.9 260.4,204.9 263.4,204.9 266.3,204.9 269.2,204.9 272.2,204.9 275.1,204.9 278.0,204.9 281.0,204.9 283.9,204.9 286.8,204.9 289.8,204.9 292.7,204.9 295.6,204.9 298.6,204.9 301.5,204.9 304.4,204.9 307.4,204.9 310.3,204.7 313.3,205.3 316.2,187.8 319.1,187.8 322.1,187.8 325.0,187.8 327.9,187.8 330.9,187.8 333.8,187.8 336.7,188.0 339.7,188.0 342.6,188.0 345.5,188.0 348.5,188.0 351.4,188.0 354.3,188.0 357.3,187.8 360.2,187.4 363.1,187.4 366.1,188.0 369.0,185.0 371.9,184.7 374.9,181.7 377.8,183.3 380.7,181.1 383.7,187.4 386.6,182.1 389.5,186.9 392.5,187.0 395.4,188.4 398.3,182.7 401.3,176.4 404.2,176.1 407.1,171.6 410.1,168.7 413.0,165.9 415.9,166.1 418.9,163.4 421.8,158.1 424.7,163.1 427.7,163.7 430.6,157.6 433.5,154.2 436.5,158.5 439.4,156.2 442.3,161.5 445.3,157.1 448.2,149.2 451.1,150.3 454.1,147.5 457.0,147.3 459.9,133.6 462.9,133.1 465.8,126.2 468.7,126.7 471.7,130.9 474.6,133.0 477.6,139.2 480.5,166.5 483.4,144.0 486.4,150.9 489.3,139.8 492.2,141.1 495.2,129.4 498.1,132.3 501.0,116.7 504.0,111.9 506.9,111.8 509.8,115.2 512.8,115.5 515.7,123.3 518.6,127.1 521.6,132.9 524.5,111.1 527.4,116.7 530.4,111.3 533.3,108.4 536.2,103.9 539.2,111.7 542.1,122.8 545.0,114.2 548.0,100.6 550.9,105.3 553.8,101.4 556.8,97.5 559.7,92.7 562.6,77.7 565.6,78.3 568.5,69.0 571.4,71.4 574.4,73.6 577.3,65.2 580.2,56.2 583.2,47.5 586.1,59.9 589.0,66.9 592.0,77.0 594.9,65.1 597.8,59.4 600.8,51.3 603.7,43.4 606.6,40.7 609.6,40.7 612.5,32.3 615.4,41.1 618.4,27.1 621.3,34.0 624.2,98.5 627.2,98.5 630.1,98.5 633.0,98.5 636.0,98.6 638.9,98.6 641.9,98.5 644.8,98.5 647.7,98.5 650.7,98.5 653.6,98.6 656.5,95.9 659.5,94.4 662.4,93.9 665.3,106.2 668.3,102.8 671.2,100.8 674.1,113.4 677.1,110.0 680.0,121.0 682.9,120.2 685.9,100.1 688.8,97.3 691.7,96.6 694.7,118.7 697.6,118.9 700.5,126.5 703.5,130.8 706.4,129.4 709.3,139.7 712.3,139.4 715.2,139.2 718.1,139.2 721.1,139.2 724.0,139.1"/>
</svg>

*Sample paper-trading equity, `$100,000` starting capital, 2025-01-02 to 2025-11-28. The flat stretch in March–April is the HMM soft-throttle holding the book near cash while filtered stress probability stayed high.*

## Summary Metrics

| Metric | Value |
| :--- | ---: |
| Starting capital | $100,000.00 |
| Ending equity | $101,345.88 |
| Total return | +1.35% |
| CAGR | +1.49% |
| Ann. Vol | 6.25% |
| Sharpe | 0.27 |
| Max Drawdown | -5.50% |
| Average gross exposure | 0.378 |
| Sessions | 228 |
| Stress-regime share (`regime_state = 1`) | 45.18% |
| Daily-loss halt sessions | 1 |
| -8% half-size sessions | 0 |
| -12% pause sessions | 0 |

Sharpe uses mean daily return divided by daily volatility, annualized by `sqrt(252)`, with no cash-rate subtraction. Over the same window, unthrottled `SPY` returned about `+17.91%` from the 2025-01-02 close to the 2025-11-28 close. The sample book lagged that beta because the 10% vol target, the 1% risk cap, and the HMM throttle kept average exposure at `0.378`.

On `2025-10-10`, `SPY` fell `2.70%` while the sample book was `1.15x` long. Session P&L was `-3.16%`, which breached the `-2.0%` daily loss limit. The next session (`2025-10-13`) shows `gross_exposure = 0`. Drawdown troughed at `-5.50%`, so the `-8%` and `-12%` circuit breakers stayed armed and unused.

## CSV Columns

| Column | Meaning |
| :--- | :--- |
| `date` | Session date |
| `equity` | End-of-day marked equity in dollars |
| `daily_return` | Close-to-close return after the day's rebalance cost |
| `drawdown` | Equity / running peak - 1 |
| `realized_vol_20d` | Trailing 20-day `SPY` realized vol, annualized |
| `gross_exposure` | Weight held during the session |
| `regime_state` | `0` if filtered `P(stress) < 0.50`, else `1` |

*Disclaimer: This sample log is for research documentation only. It is not a live brokerage record and not investment advice.*
