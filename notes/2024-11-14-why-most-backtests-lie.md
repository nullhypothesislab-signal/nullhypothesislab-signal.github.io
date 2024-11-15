---
layout: default
title: "Why My First Backtests Looked Too Good to Be True"
date: 2024-11-14
permalink: /notes/2024-11-14-why-most-backtests-lie/
---

# Why My First Backtests Looked Too Good to Be True

*Date: November 14, 2024*

I just realized why almost every Python backtest I ran this fall looked amazing and then fell apart. I thought I had found a real edge. I think I mostly found bugs. When you dump daily prices into `pandas` and test a simple rule, it is way too easy to get a smooth upward line and believe it. Every time that happened to me, something in the code was using information I would not have had yet.

The first mistake was using future prices. It sounds obvious, but in `pandas` it happens in one line and nothing errors. I calculated the mean and standard deviation of a whole 5-year price column to decide when a stock was "cheap." So my 2020 code already knew the 2024 average. Another version: I checked today's close to make a buy signal, then counted today's close-to-close return as profit. You cannot buy at the exact price you just waited for. I think the fix is: rolling windows of past days only, and a signal from today's close can only enter tomorrow. Still not sure if I am catching every leak.

The second mistake was only testing stocks that still exist. If you grab today's list of big US companies and test "buy the dip" over ten years, it looks unstoppable. Of course it does. Companies that crashed or got delisted are gone from today's list. Getting historical lists is hard and usually costs money, so for now I am sticking to big liquid US ETFs. ETFs do not solve everything, but they keep me from fooling myself with cherry-picked single stocks while I learn how to build a cleaner test.

The third mistake was tweaking numbers until the chart looked good. Try thirty moving-average lengths and ten exit rules on the same five years, and one combo will look great by luck. That is not a working rule. That is memorizing the past.

I am trying to keep four ground rules before I trust anything:

1. Assume a new idea does not work until the data says otherwise.
2. Hold back a chunk of recent data I do not touch while picking settings.
3. Subtract fees and slippage on every trade, not just at the end.
4. Keep the number of settings tiny. If a rule only works at 17 days and fails at 15 or 20, it is probably luck.

This might be wrong, but I think most of my next notes will end with "didn't work after costs." I am okay with that. Writing down what fails is how I will actually learn.

## Open questions

- How do I check for look-ahead bugs besides staring at the code? Is there a simple test I can run every time?
- If I only use ETFs, am I still missing survivorship in a quieter way, like funds that changed what they track?

---

[← Back to Research Notes](/notes/)
