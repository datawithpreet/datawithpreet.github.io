---
layout: daily-post
title: "Improving Query Performance"
description: "Most slow queries aren't slow because the SQL is wrong — they're slow because you keep asking the database to redo work it already did."
date: 2026-11-30
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Improving Query Performance](/assets/img/book-series/44-improving-query-performance.svg)

Most slow queries aren't slow because the SQL is wrong. They're slow because you keep asking the database to redo work it already did.

If your analytics queries join the same tables every single day, join them once and store the result. Prejoin the data, widen the table, and let the query read the finished version instead of rebuilding it from scratch every morning. Same idea with scanning: SELECT * with no filter reads the whole table and throws most of it away. Pick the columns you need, filter early, and on big tables partition so you only touch the slice you need.

From my own work:

Building features for our churn model, I had a query that joined claims and member tables on every run. Same join, same result, every day. I prejoined it into one table the model could read directly, and the runtime dropped sharply. The logic never changed — the database just stopped repeating itself. Now the first thing I check on a slow query is the explain plan. Usually the optimizer is doing exactly what I asked, and what I asked was wasteful.

The takeaway: a fast query is usually a lazy one. Do the work once, scan only what you need, and work with your database instead of fighting it.

Day 44 of my read-through of Fundamentals of Data Engineering.
