---
layout: daily-post
title: "Read messages from Amazon SQS"
description: "Structured Streaming can now read messages directly from an Amazon SQS queue with format(\"sqs\"), checkpoint-staged acknowledgement, and 14-day message-ID dedup on Databricks Runtime 19+."
date: 2026-12-12
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Read messages from Amazon SQS"
---

That Lambda you wrote just to move SQS messages into Delta may be on borrowed time.

Databricks can now read messages directly from an Amazon SQS queue in Structured Streaming.

You use spark.readStream.format("sqs"), or read_sqs in SQL. Each message comes in as one row, with the body, message ID, timestamps, and attributes.

The connector stages messages in the checkpoint before deleting them from the queue. If the stream restarts, staged messages are still there to process.

It also tracks each message ID for 14 days by default and drops redeliveries with the same ID.

Two catches. It needs Databricks Runtime 19 or later. And row order is not guaranteed, even from a FIFO queue.

In healthcare, plenty of event feeds still land in queues first. Reading the queue natively, under Unity Catalog service credentials, removes a custom consumer I would otherwise have to babysit. Worth trying on a non-critical feed first.

Is SQS still bridged into your lakehouse by a hand-rolled consumer?
