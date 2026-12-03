---
layout: daily-post
title: "REPLACE USING flows are now generally available"
description: "REPLACE USING flows in Lakeflow keep a table current from a stream of partial snapshots, with SEQUENCE BY making sure the highest sequence wins."
date: 2026-12-02
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "December 2026 — Databricks platform release notes"
---

Most streaming pipelines carry a quiet hack for this problem. A MERGE here, a manual upsert there, a full-table rewrite every time a source re-sends a snapshot.

REPLACE USING flows in Lakeflow are now generally available, and they clean that up. Your source streams partial snapshots keyed by a column, and the flow replaces only the rows matching that key. Everything else stays untouched.

A SEQUENCE BY column decides the winner. A late or replayed row with a lower sequence gets ignored, so stale data cannot clobber newer rows.

Two details matter. No primary key is needed, which is the big difference from AUTO CDC. And the source has to be a streaming source. One flow per target table.

This is the pattern I keep running into with state feeds. A claim status feed re-sends the full set of rows per key whenever something changes, and all I want is the current state per key in one table. REPLACE USING does that in a single SQL flow, no MERGE in sight.

Where would this replace a MERGE in your pipelines?
