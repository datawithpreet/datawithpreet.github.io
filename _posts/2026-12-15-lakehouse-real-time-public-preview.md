---
layout: daily-post
title: "Lakehouse Real-Time is now in Public Preview"
description: "Lakehouse//RT is a serverless SQL warehouse type for sub-second, high-concurrency read queries on Unity Catalog Delta Lake and Apache Iceberg tables, with no serving copy."
date: 2026-12-15
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Lakehouse Real-Time is now in Public Preview"
---

Sub-second SQL on your lakehouse tables. No serving copy in between.

Lakehouse Real-Time (Lakehouse//RT) is in Public Preview. It is a serverless SQL warehouse type built for low-latency, high-concurrency read queries.

It queries Unity Catalog Delta Lake and Apache Iceberg tables in place. Hundreds to thousands of concurrent users. App backends, AI agent tools, dashboards that need fast answers.

The trade-offs are clear. Read-only SELECT queries. No writes, no ETL, no large joins. A query that crosses the guardrails errors out instead of running slowly.

Results can also lag the latest commits by a few seconds. Real-Time here means query latency, not fresh-to-the-second data.

For healthcare dashboards, this is the pattern I keep seeing. A governed table, then a copy somewhere else just to make it fast. Removing that copy removes a sync job and a second place to secure.

Worth trying on the same tables you already serve from. Compare p50 and p90 before moving anything.

Are you still copying lakehouse data into a separate store just to serve it fast?
