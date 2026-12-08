---
layout: daily-post
title: "Reverse ETL: Pushing Insights Back Into Operational Systems"
description: "A dashboard is where good analysis goes to die — push results back into the system where the work already happens. That's reverse ETL, with one big catch."
date: 2026-12-08
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Reverse ETL: Pushing Insights Back Into Operational Systems](/assets/img/book-series/52-reverse-etl-pushing-insights-back-into-operational-systems.svg)

A dashboard is where good analysis goes to die.

Chapter 9 makes a point I wish I'd heard years earlier. You can build the best model in the world, but if the result lives in a dashboard, nobody uses it. People work in their own tools. Salespeople live in the CRM. So push the result back into the system where the work already happens. That's reverse ETL — taking processed data out of the warehouse and feeding it back into the system it came from.

The chapter's example is lead scoring. Score the leads in the warehouse, then write the scores straight back into the CRM. The salesperson sees the score next to the lead, in the tool they open every morning. No new tab, no new habit, no friction.

There is one catch, and it's a big one. The moment you feed data back into a system, you've built a loop. If your model is wrong, the loop makes it worse with every cycle — bad bids feeding bad bids. So reverse ETL needs guardrails and monitoring from day one, not as an afterthought.

From my own work:

On the $4M Medicaid churn model, the model was never the hard part. The hard part was getting the churn scores to the people who could act on them. A score sitting in a table helps nobody. It has to land where the team already works. That's the difference between a model and a result.

The takeaway: don't ask people to come to your data. Take your data to where they already work.

Day 52 of my read-through of Fundamentals of Data Engineering.
