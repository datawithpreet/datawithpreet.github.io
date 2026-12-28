---
layout: daily-post
title: "Skip tables and columns in Data Classification scans (Beta)"
description: "Tag a table, column, schema, or catalog with system.data_classification_scan_strategy = 'skip' and Data Classification scans leave it alone. Existing detections stay."
date: 2026-12-27
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Skip tables and columns in Data Classification scans (Beta)"
---

Stop paying to classify your test tables.

Databricks added skip tags for Data Classification scans in Beta on Dec 21. Tag what you do not need scanned, and the scans leave it alone.

- The tag is system.data_classification_scan_strategy, set to 'skip'. Only lowercase skip works. SKIP is rejected.

- It works on a single column, a table, a schema, or a whole catalog.

- It applies to scheduled scans, full scans, and API rescans. Existing detections and class tags stay visible. Nothing gets deleted.

I work with healthcare data every day. Production tables with patient data need classification. Test copies, staging tables, and archives mostly need to stop eating scan time and attention.

Two catches. A table cannot opt back in under a skipped schema. And a catalog where everything is skipped still runs its scans and still bills for them. To stop that, disable classification for the catalog.

How much of your catalog is test and archive data still getting scanned every cycle?
