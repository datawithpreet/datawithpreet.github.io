---
layout: daily-post
title: "Pipeline events system table is generally available"
description: "system.lakeflow.pipeline_events is GA: every Lakeflow pipeline event across all workspaces in a region in one SQL table, kept even after a pipeline is deleted."
date: 2026-12-14
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Pipeline events system table is generally available"
---

Your pipeline event logs are now one SQL table.

system.lakeflow.pipeline_events is generally available. It records event log entries for every Lakeflow pipeline and update across all workspaces in a region.

Lifecycle transitions, flow progress, data quality results, errors. All in one table, kept even after a pipeline is deleted.

Records typically land within 5 minutes. Retention is 395 days, free. There is also a prebuilt dashboard for pipeline health, throughput, backlog, and errors.

This is the part I like. Failure alerting stops being a per-pipeline chore. One query across the region, alert on errors, or on a running pipeline that has gone quiet.

In healthcare pipelines, the audit question is always "what happened, and when." A deleted pipeline used to take its history with it. Now it does not.

One catch: access is restricted. Metastore admin plus account admin, or USE and SELECT grants on the system schemas.

How do you watch pipeline health today, one event log at a time or in one place?
