---
layout: default
title: "Testing If a Price Gap Actually Snaps Back (My First Notes on ADF)"
date: 2024-12-06
permalink: /notes/2024-12-06-adf-stationarity-pitfalls/
---

# Testing If a Price Gap Actually Snaps Back (My First Notes on ADF)

*Date: December 6, 2024*

I have been reading about strategies that bet on prices snapping back. Take two similar ETFs, subtract one from the other, and if the gap gets wide, bet it shrinks. For that to make sense, the gap cannot just wander off forever. It needs to get pulled back toward some average.

In `statsmodels`, the usual check is the Augmented Dickey-Fuller test, or ADF. The test starts by assuming the series is a random walk. A small p-value, usually under 0.05, is supposed to be evidence it bounces back instead of drifting. I ran ADF on a bunch of ETF gaps this week, and three things went wrong that the short tutorials skip.

First, the window length matters a lot. Six months of daily prices is only about 126 days. If a gap takes three or four weeks to snap back, that is only a handful of cycles, and ADF has a hard time telling a real rubber-band from noise. Stretch the window to five or ten years and you get more data, but the two ETFs might not even behave the same way anymore. So you are stuck between too little data and outdated data. I still do not know which side is worse.

Second, testing lots of pairs creates false alarms. 20 sector ETFs is 190 pairs. Even if every pair were a coin-flip random walk, a 5% cutoff still flags around 9 or 10 of them by chance. If I trade the lowest p-values, I am mostly trading lucky coincidences. I think I should start with pairs that have an obvious reason to move together, then check if they still pass on a later window. Still not sure that is enough.

Third, I just realized a plain `adfuller` on a gap I built with linear regression is too optimistic. Regression picks the multiplier that makes the gap as tight as possible on that exact sample, so the gap looks flatter than it really is. `statsmodels` has `coint`, which adjusts the cutoffs. I will try that from now on. This might be wrong, but I think I was treating `p < 0.05` like a green light.

I also want some measure of how many days the gap takes to shrink halfway back. If it takes two days, costs probably wipe it out. If it takes three months, the money sits stuck.

## Open questions

- If `coint` still flags a pair, how many later windows does it need to pass before I trust it even a little?
- Is half-life even a stable number, or does it jump around as much as the p-value?

---

[← Back to Research Notes](/notes/)
