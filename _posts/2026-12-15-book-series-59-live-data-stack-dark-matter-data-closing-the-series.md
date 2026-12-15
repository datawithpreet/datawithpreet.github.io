---
layout: daily-post
title: "The live data stack, dark matter data, and closing this series"
description: "The future is real-time, but the spreadsheet is still the most trusted data platform. Closing 59 days of Fundamentals of Data Engineering."
date: 2026-12-15
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![The live data stack, dark matter data, and closing this series](/assets/img/book-series/59-live-data-stack-dark-matter-data-closing-the-series.svg)

The most important data platform in most companies is still a spreadsheet. That should humble every data engineer.

This is the last post in my read-through, and the book ends with two ideas that pull in opposite directions. One is the live data stack: streaming pipelines and real-time databases fused into applications, so data does not wait for a nightly batch or a dashboard refresh. The action happens as the event happens.

The other is dark matter data. Huge amounts of real analysis live in spreadsheets, outside every governed system we build. We can talk about real-time architecture all day, but if the business trusts its spreadsheet more than our platform, we have missed something basic: people use tools that let them ask their own questions.

From my own work:

In healthcare analytics, I have seen both worlds. We build careful pipelines for models and reporting, with governance because PHI demands it. And still, the first version of many business questions starts in a spreadsheet. I used to see that as a failure. Now I see it as a signal. It shows me where self-service is too slow, where definitions are unclear, and where trust is missing.

The takeaway from 59 days of this book: the lifecycle is simple. Serving people well is the hard part.

Thank you for reading along.
