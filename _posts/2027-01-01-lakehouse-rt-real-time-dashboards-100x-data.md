---
layout: daily-post
title: "Stop precomputing every dashboard answer"
description: "A global trading firm deleted its pre-aggregated cube, calculates dashboard queries on demand with Lakehouse//RT over Delta rollups, and now processes 100x more data per click at about the same latency."
date: 2027-01-01
categories: [daily, databricks]
source_url: "https://www.databricks.com/blog/how-global-trading-firm-runs-real-time-dashboards-100x-more-data"
source_title: "How a global trading firm runs real-time dashboards on 100x more data"
---

Stop precomputing every answer your dashboard might need.

A global trading firm did exactly that. It deleted its pre-aggregated cube.

- Traders drill from a high-level view to a single product within minutes. Quants need year-long lookbacks on the same dashboards.

- Now queries are generated at click time. Lakehouse//RT calculates on demand over Delta rollups at one-minute, five-minute, and hourly levels. Typically under a second.

- Per click, the firm processes 100x more data than its old Postgres lookup setup, at about the same latency.

I see the same trap in healthcare dashboards. Fixed time periods. Every dimension precomputed. A big cluster running almost nonstop to maintain answers nobody clicks.

The lesson I take from this: put the effort into data layout, not engine tuning. Keep one copy of the data, and calculate on demand.

How much of your dashboard layer is precomputing answers nobody asks for?
