---
layout: daily-post
title: "Attributed cost system table is in Beta"
description: "system.billing.attributed_cost splits a shared SQL warehouse bill down to individual queries, users, and teams."
date: 2026-12-08
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Attributed cost system table is in Beta"
---

Your warehouse bill finally has names on it.

A shared SQL warehouse shows up in billing as one lump sum. One line. No clue which query, dashboard, or team drove it.

Databricks just put system.billing.attributed_cost in Beta. It splits a warehouse's billed usage across the queries that ran, in proportion to compute consumed.

Each row gives you:

- Estimated share in DBUs and list-price dollars

- Who ran the query

- Where it ran from. Dashboard, job, notebook, alert, or Genie space.

- Query tags, so you can roll cost up by team or cost center.

Two limits worth knowing. Beta covers SQL warehouse queries only, not jobs. And it is an estimate, not metering. Idle time is excluded, so the rows will not sum to the full bill.

Still, this is the right direction. In healthcare analytics, shared warehouses serve a lot of teams, and "why is this expensive?" usually ends in shrugs. Now it is a query.

What would you look at first. Top queries, top users, or top dashboards?
