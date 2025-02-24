---
layout: default
title: "Fixed Ratios vs. Moving Windows vs. a Simple Kalman Filter"
date: 2025-02-23
permalink: /notes/2025-02-23-rolling-ols-vs-kalman-hedge-ratios/
---

# Fixed Ratios vs. Moving Windows vs. a Simple Kalman Filter

*Date: February 23, 2025*

Back in January, the biggest flaw in my pairs script was one fixed hedge ratio for a whole year. If two ETFs slowly drift in how strongly they move together, the old ratio leaves a tilted spread that stops hovering around zero. This week I tried two ways to let the ratio update: a moving window (rolling OLS) and a simple Kalman filter.

Rolling OLS is easy in Python. Every day, look back 60, 90, or 120 days and fit a fresh line for today's `b` and `a`. At first that looked better than a yearly ratio. Then I plotted `b` over time and saw sudden jumps. A moving window treats day 60 as fully important and day 61 as gone. If there was a huge swing 60 days ago, the day it falls off the back of the window, the hedge ratio jumps even though nothing happened today. Those fake jumps make the spread look stretched and trigger trades I do not want.

So I spent the weekend learning a basic linear Kalman filter and coded one in `NumPy`. I think of it as a way to update `a` and `b` every day without a hard window cutoff. Each day the filter predicts ETF A's price from yesterday's `a` and `b` and today's ETF B price, then checks the error. Small error, tiny nudge. Error that sticks around, smoother adjustment. Older days fade instead of dropping off a cliff.

A neat bonus: because it predicts *before* updating, today's prediction error divided by its expected size is already a kind of out-of-sample z-score. I am still not sure I should trade that z-score directly. This might be wrong, but it feels cleaner than adding another rolling mean window on top.

There is still one knob: how fast `a` and `b` are allowed to move. Too fast, and the filter chases every wiggle and eats the gap I wanted to trade. Too slow, and it barely moves, like a fixed ratio. On sector ETF pairs, a very small update speed gave smoother ratios and fewer pointless rebalances than a 60-day window, while still adapting faster than a yearly fit. My next worry is that I picked that speed on the same history I am judging, so I might just be overfitting the knob.

## Open questions

- How do I choose the update speed without peeking at the same years I will later call "out of sample"?
- If the Kalman spread looks calmer, is that because the hedge is better, or because the filter is quietly absorbing the trade?

---

[← Back to Research Notes](/notes/)
