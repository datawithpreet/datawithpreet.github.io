---
layout: daily-post
title: "ABAC on views is generally available"
description: "Attribute-based access control row filters and column masks now apply to views in Unity Catalog, not just tables."
date: 2026-12-09
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "ABAC on views is generally available"
---

Your row filter protected the table. Analysts query the view.

That gap just closed. Attribute-based access control on views is now generally available in Unity Catalog.

ABAC row filters and column masks now apply to views, not just base tables. Policies are driven by governed tags and evaluated at query time.

A few details that matter:

- It needs Databricks Runtime 19 or above.

- Policies layer. The base table can have one, each view on top can have its own. Max 5 layered policies per query, then the query fails.

- Metric views are not supported.

- It is on by default for most workspaces. Compliance security profile workspaces need an admin to enable the preview.

One gotcha. Also enable the CREATE OR REPLACE VIEW preserves grants, tags and comments preview. Without it, replacing a view clears its governed tags and directly attached policies.

In healthcare analytics, curated views are exactly where sensitive columns get exposed to BI tools. One tag-driven policy following the data through the view beats duplicating masking logic view by view.

Are your sensitive columns protected at the table, the view, or both?
