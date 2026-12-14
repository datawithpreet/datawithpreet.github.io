---
layout: daily-post
title: "Replicate shared data with Global Distribution (Beta)"
description: "Global Distribution for OpenSharing replicates a share into each recipient's region on a 1-hour to 1-day refresh, so recipients read locally and providers avoid cross-region egress."
date: 2026-12-13
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Replicate shared data with Global Distribution"
---

Sharing data across regions usually means paying egress every time someone reads it.

Global Distribution for OpenSharing is in Beta. It replicates tables in a share into Databricks-managed storage in each recipient's region.

Recipients keep accessing the share the same way. They just read a local replica instead.

Providers and recipients can be on AWS, Azure, or GCP in any mix. One replica per destination region serves everyone there.

Refresh runs every 1 hour to 1 day, default 1 hour. There is also Refresh now.

The catches matter. You enable it when you create the share. You cannot turn it off later. Only Databricks recipients on serverless compute read from replicas.

For healthcare data shared across regions, egress is a real line item. But an hourly replica is not a live table, so I would not put anything time-critical on it without checking the lag.

Would you trade fresh reads for a smaller egress bill?
