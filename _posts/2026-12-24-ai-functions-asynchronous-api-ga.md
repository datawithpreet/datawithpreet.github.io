---
layout: daily-post
title: "AI Functions Asynchronous API is now generally available"
description: "Batch AI from outside Databricks, now GA: up to 50,000 requests in one call, and ai_decide joins ai_classify, ai_extract, and ai_parse_document."
date: 2026-12-24
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "AI Functions Asynchronous API is now generally available"
---

50,000 AI requests. One batch call. No SQL session held open.

The AI Functions Asynchronous API is now generally available, and it now supports ai_decide.

Submit a JSONL file on a Unity Catalog volume, poll the batch, read the output file when it finishes. Up to 50,000 requests and 200 MiB per batch.

Four functions: ai_classify, ai_extract, ai_parse_document, and now ai_decide.

ai_decide is the interesting one. Give it questions and criteria, it returns a probability, a choice, or a score. Routing, flagging, prioritising by a rubric you define.

The split matters. External app or orchestrator? Use this API. Pipeline already on Databricks? Databricks still recommends AI Function tasks in Lakeflow Jobs.

Also honest limits: a completed batch can still contain failed requests, and the service does not retry them. You handle the failures.

I work with healthcare data every day. Bulk extraction from documents is exactly where holding one session per row stops scaling.

Worth trying for the external-caller case. Not a replacement for in-platform jobs.

Where does your batch AI run today, inside the platform or outside it?
