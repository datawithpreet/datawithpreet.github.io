---
layout: daily-post
title: "Zerobus Ingest persistent streams are in Beta"
description: "Exactly-once into a Delta table with no broker: Zerobus persistent streams resume by stream ID and replay only after the durable watermark."
date: 2026-12-23
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Zerobus Ingest persistent streams are in Beta"
---

Exactly-once into a Delta table. No broker in between.

Zerobus Ingest persistent streams are in Beta in Lakeflow Connect.

A producer pushes records straight to a target Delta table through an API. No brokers or partitions to size.

Standard streams are at-least-once. The connection drops, you resend the unacknowledged records, and some can land twice.

Persistent streams keep their identity across connections. Crash, resume by stream ID, and replay only after the durable watermark. Each record lands once.

The catch is on your side. Save the stream ID before the first record. Track which source records each offset means. Dedup is by stream ID plus offset, not by content.

gRPC only for now. Python, Rust, Java, and Go SDKs. JSON or compiled Protobuf. An admin may need to enable the preview first.

I work with healthcare data every day. Duplicates downstream are never just duplicates. They become wrong counts someone has to explain.

Worth trying where the producer can hold that offset mapping durably. Not worth it if it cannot.

Are you deduping downstream today, or does your ingestion guarantee exactly-once?
