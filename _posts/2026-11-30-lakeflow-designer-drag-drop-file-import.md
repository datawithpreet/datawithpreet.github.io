---
layout: daily-post
title: "Drag and drop files to import them in Lakeflow Designer"
description: "Drop a CSV, JSON, Excel, or PDF onto the Visual data prep page and Lakeflow Designer builds the prep, with a Source operator for each file."
date: 2026-11-30
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/november"
source_title: "November 2026 — Databricks platform release notes"
---

The fastest way into Lakeflow Designer is now dragging a file onto it.

Databricks added drag-and-drop file import to Lakeflow Designer. Drop a CSV, JSON, Excel, or PDF onto the Visual data prep page and Designer builds a visual data prep for it, with a Source operator created for each file. Drop a saved .designer.ipynb and it reopens as a visual data prep in the editor.

No upload dialog. No blank canvas to start from.

Import existed before, through the Import file option and the workspace file system. This is the shortcut. For anyone whose source data still lives in local Excel sheets or PDFs, it skips the ceremony and gets you to the canvas.

The prep itself is still a workspace file, <file_name>.designer.ipynb. You can export it, move it between workspaces, version it with Git, and take it to production. The shortcut does not change that.

Worth trying the next time a stakeholder hands you a spreadsheet and asks for a pipeline.

Do you start your preps from files like this, or go straight to tables?
