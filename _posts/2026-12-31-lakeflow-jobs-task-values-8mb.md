---
layout: daily-post
title: "Task values between Lakeflow Jobs tasks just grew to 8 MB"
description: "Lakeflow Jobs task values can now be up to 8 MB on Runtime 19+ and serverless environment version 6+, up from 49,344 bytes."
date: 2026-12-31
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Pass task values up to 8 MB between Lakeflow Jobs tasks"
---

49,344 bytes. That was the ceiling on passing a value between Lakeflow Jobs tasks.

Now it is 8 MB.

Databricks raised the task value limit on Dec 30. Runtime 19 and above on classic compute. Serverless environment version 6 and above.

- Task values are the key-value hand-off between tasks. Set one in a task, read it in the next. JSON only.

- One catch. Dynamic value references in task parameters still cap at 10,000 characters. For the big payloads, read with dbutils.jobs.taskValues.get().

- Older runtimes and clean room notebook tasks keep the old 49,344-byte limit.

I work with healthcare data every day. Long ID lists and status objects are exactly the kind of thing that used to spill into a temp table just to reach the next task. That workaround can go.

What are you passing between tasks today that barely fits?
