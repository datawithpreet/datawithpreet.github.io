---
layout: daily-post
title: "Lakeflow Designer: sort by expression, parameters apply instantly"
description: "Lakeflow Designer Sort rows can now be SQL expressions or All N columns, and parameter changes apply immediately with no Apply button."
date: 2026-12-29
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Lakeflow Designer updates for December 29, 2026"
---

Two small Lakeflow Designer changes. Both remove a daily annoyance.

Databricks updated Designer on Dec 29. Nothing flashy. Just friction gone.

- A Sort row can now be a SQL expression, like length(name). No helper column just to sort by a computed value.

- Or pick All N columns and sort by every input column, in column order, in one choice.

- Parameters apply the moment you change them. The Apply button is gone, and the preview refreshes on its own.

I switch parameters between test and production catalogs a lot. Change, Apply, wait, check the preview. Pure friction. Now the preview just moves with you.

One trap. Sort operators built before this version show an upgrade banner, and row order can change after upgrading. Check your results. To sort by every column, select All N columns again.

Do you build visual preps in Designer, or do you still write every transform as code?
