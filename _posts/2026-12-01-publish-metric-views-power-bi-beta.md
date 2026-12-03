---
layout: daily-post
title: "Publish metric views to Power BI (Beta)"
description: "Publish a Unity Catalog metric view to Power BI as a semantic model, with dimensions as columns and measures as DAX, queried live by DirectQuery."
date: 2026-12-01
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/november"
source_title: "November 2026 — Databricks platform release notes"
---

Your Power BI reports can now query a Unity Catalog metric view directly.

Databricks added publish metric views to Power BI, in Beta, behind a preview a workspace admin turns on. You publish a metric view as a Power BI semantic model. Dimensions become columns. Eligible measures become DAX calculated measures.

DirectQuery is the default. Power BI queries the metric view through Databricks SQL, with Unity Catalog controls still applying. Import mode copies the data into the model, and Unity Catalog controls do not apply to the copy.

Publish once from Catalog Explorer, or on a schedule with a Power BI task in a Lakeflow Job. Republishing after a metric view change updates the DAX measures and adds new fields.

One catch before you try it. Every column a measure reads has to be declared as a dimension in the metric view. If not, that measure is silently dropped from the published model. Multi-fact metric views fail to publish entirely.

This is the part I like. One governed metric definition in the catalog, instead of the same KPI rebuilt in every Power BI model. In healthcare reporting, that drift is real. One readmission rate and one length-of-stay definition, read by every dashboard.

Are your KPIs defined once in the catalog, or rebuilt in every BI tool?
