---
layout: default
title: "First Try at Pairs Trading with Sector ETFs"
date: 2025-01-11
permalink: /notes/2025-01-11-engle-granger-pairs-selection/
---

# First Try at Pairs Trading with Sector ETFs

*Date: January 11, 2025*

Now that the archive is up, my first real Python project is a basic pairs-trading pipeline on US sector and industry ETFs. The idea is: two funds in the same industry often track each other. Buy the one that dipped too far, short the one that jumped too far, in roughly equal dollars, and you mostly bet on the gap closing instead of on the whole market.

I coded the two-step Engle-Granger check in `pandas` and `statsmodels`:

1. Take 252 trading days of log prices for ETF A and ETF B.
2. Regress A on B to get slope `b` and intercept `a`, then build `spread = log(A) - (a + b * log(B))`.
3. Run `coint` and estimate roughly how many days the gap takes to shrink halfway back.
4. Lock in `a`, `b`, and the average / standard deviation from that year, then trade when the gap is more than 2 standard deviations away on the next three months.

One annoying thing: order matters. A on B is not the exact opposite of B on A, so a pair can look fine one way and fail the other way. To stop myself from picking whichever direction looks prettier, I made the script require both directions to pass a basic check. I am still not sure that is the right rule. This might be wrong, but it felt less like cherry-picking.

I tested pairs like financials vs. regional banks (`XLF`/`KBE`), energy vs. oil services (`XLE`/`OIH`), and tech vs. semiconductors (`XLK`/`SMH`). In calm stretches the gaps bounced back pretty nicely. Then something real would hit one side harder — regional bank trouble, or a huge chip rally — and the gap would blow past 3 or 4 standard deviations and just sit there for months.

Two things I think I learned, and I might be overconfident about both. First, one fixed ratio for a whole year is too stiff. When two industries slowly drift apart, the old average stops meaning much. Second, trading a gap with no stop rule is dangerous. You make small wins for months and then give it all back on one pair that stops moving together. Next I want to add trading costs and see how much of those small wins survive at all.

## Open questions

- If a pair fails `coint` on the formation year, should I skip it even when the later quarter looks tradable?
- How do I tell a temporary blow-up from a pair that actually broke?

---

[← Back to Research Notes](/notes/)
