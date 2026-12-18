---
layout: daily-post
title: "Search optimization is now generally available"
description: "Search optimization is GA: enable it on a text column and Databricks skips files that cannot match your LIKE, contains, or word searches."
date: 2026-12-17
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Search optimization is now generally available"
---

Your LIKE '%error code%' query is probably scanning far more than it should.

Search optimization is now generally available. Enable it on a text column, and Databricks skips files that cannot contain matching rows.

It works on Unity Catalog managed Delta Lake and Iceberg tables. Existing contains, LIKE, and ILIKE filters benefit without a rewrite. There are also search_substring and search_word functions.

You enable it per column and mode, SUBSTRING or WORD. Predictive optimization builds and maintains the acceleration structures in the background.

The catches are real. It needs Databricks Runtime 19 or above and predictive optimization turned on. No row filters or column masks. Maintenance runs on serverless compute and is billed.

Short patterns do not accelerate either. Substrings need at least 5 characters. Words need at least 3.

In healthcare analytics, audit trails and error text are exactly where these searches happen. Selective lookups on a huge managed table should not mean a full scan every time. Worth trying on one log column and watching the scan.

Which text column in your lakehouse gets searched the most?
