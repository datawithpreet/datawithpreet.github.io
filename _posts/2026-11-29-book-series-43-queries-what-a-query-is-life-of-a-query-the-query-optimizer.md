---
layout: daily-post
title: "Queries: What a Query Is, the Life of a Query, and the Query Optimizer"
description: "What actually happens when a query runs — parsing, bytecode, the optimizer — and why reading the explain plan beats rewriting the SQL."
date: 2026-11-29
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Queries: What a Query Is, the Life of a Query, and the Query Optimizer](/assets/img/book-series/43-queries-what-a-query-is-life-of-a-query-the-query-optimizer.svg)

Most people who write SQL never think about what happens after they hit run.

I didn't either, for a long time. I wrote the query, got the rows, moved on. Then a query I wrote while building features for our churn model ran far slower than it should have, and I had to learn what the database was actually doing with my code.

Here is the short version. Four things happen when a query runs. First, the engine reads your SQL and checks it — do the tables exist, do you have permission to touch them. Then it turns your SQL into bytecode, a set of steps the machine can run. Then the query optimizer takes over. It reorders those steps, picks how to do the joins, decides what to scan and what to skip, all to find the cheapest way to your answer. Only then does anything actually execute.

From my own work:

The first thing I check now when a query is slow is the explain plan, not the SQL. Most of the time the logic is fine. The problem is the order the optimizer picked, or a join it handled badly. Understanding that changed how I write queries — I write them for the optimizer now, not just for the result.

The takeaway: your query is a request, not an instruction. The database decides how to run it. Learn to read its plan and you stop guessing why things are slow.

Day 43 of my read-through of Fundamentals of Data Engineering.
