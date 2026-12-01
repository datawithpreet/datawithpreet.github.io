---
layout: daily-post
title: "Queries on Streaming Data"
description: "Batch queries wait for someone to ask. Streaming queries don't wait — the data itself triggers the work. Windows, watermarks, and late data, in plain words."
date: 2026-12-01
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Queries on Streaming Data](/assets/img/book-series/45-queries-on-streaming-data.svg)

Batch queries wait for someone to ask. Streaming queries don't wait at all.

In a batch world, a query runs because a cron job fired or someone opened a dashboard. The data just sits there until then. In streaming, the data itself triggers the work. A window closes, a session ends, enough events pile up — and the system emits an answer on its own. That flip is the whole point. Windows are just small batches with a trigger attached: fixed windows close every few seconds, sliding windows overlap each other, session windows close after a gap in activity. And watermarks draw the line on late data — anything older than the watermark counts as late, and you decide what to do with it.

From my own work:

Most of what I run is still batch — Airflow jobs on a schedule, claims feeds landing in Delta tables. But I think in windows now even there. When a healthcare feed arrives late or out of order, the question is always the same: which time range does this record belong to, and when do I stop waiting for the stragglers? Building features for our churn model taught me that — an event that shows up a day late can quietly change the feature if you let it in after the window closed.

The takeaway: stop thinking of a query as something you run. In streaming, the query runs itself. Your job is deciding when it should fire, and what counts as late.

Day 45 of my read-through of Fundamentals of Data Engineering.
