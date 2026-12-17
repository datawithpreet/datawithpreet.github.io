---
layout: daily-post
title: "Dashboards in Genie One (Beta)"
description: "Genie One can now build dashboards as artifacts from a chat prompt, with live data that re-runs under each viewer's own permissions."
date: 2026-12-16
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Dashboards in Genie One (Beta)"
---

Describe the dashboard. Genie builds it. And it stays live.

Dashboards in Genie One are now in Beta. You ask in a chat thread, describing the metrics, data, time range, and filters. Genie One builds a saved dashboard artifact with KPIs, charts, filters, a detail table, and pages.

This is not an AI/BI dashboard. It is a separate artifact type, listed in My stuff and Discover.

Live data is the interesting part. Queries re-run when someone opens it, with that viewer's own access. Each person sees only what their permissions allow.

You can filter, refresh without reloading, and use Ask Genie on a chart. Your current filters go with the question.

The catch I would watch: snapshot data. Anyone who can view the artifact can see snapshot results, even without access to the source tables. Check recipients before sharing.

Also, each chart live query caps at 10,000 rows. Fine for KPIs. Not for a big detail table.

In healthcare analytics, dashboard queues are where simple questions go to wait. This could cut that wait, if governance stays this tight.

Would your team trust a dashboard built from a chat prompt?
