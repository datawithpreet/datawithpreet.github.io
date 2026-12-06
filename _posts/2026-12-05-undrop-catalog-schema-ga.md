---
layout: daily-post
title: "UNDROP CATALOG and UNDROP SCHEMA are generally available"
description: "Databricks just shipped UNDROP CATALOG and UNDROP SCHEMA: recover a dropped Unity Catalog catalog or schema within 7 days, with owner, grants, and tags intact."
date: 2026-12-05
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "December 2026 — Databricks platform release notes"
---

Every data engineer has a DROP story. The typo, the wrong catalog, the CASCADE that took everything with it. Until now, there was no way back.

Databricks just shipped UNDROP CATALOG and UNDROP SCHEMA, generally available as of December 3. One line brings a dropped catalog back: UNDROP CATALOG sales;

You get 7 days by default. Find what you dropped with SHOW CATALOGS DROPPED, or target a specific one with UNDROP CATALOG WITH ID '<uuid>'. The catalog comes back with its owner, grants, tags, and managed storage location intact.

One catch worth knowing: it only restores the container. Schemas and tables dropped with it stay dropped until you run UNDROP SCHEMA and UNDROP TABLE for each one.

I think this is the kind of feature you do not appreciate until the day you need it. In healthcare data, a dropped catalog can mean a pipeline down and a governance headache. A 7-day safety net changes the incident from a rebuild to a one-liner. Worth testing in a dev workspace before you ever need it for real.

Have you ever dropped something you wish you could undrop?
