---
layout: daily-post
title: "Modeling Streaming Data and Batch and Streaming Transformations"
description: "Batch modeling breaks on a live stream. Keep the schema flexible, transform deliberately, and pick micro-batch or true streaming by the latency you need."
date: 2026-12-04
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Modeling Streaming Data and Batch and Streaming Transformations](/assets/img/book-series/48-modeling-streaming-data-batch-and-streaming-transformations.svg)

Most streaming pipelines fail the same way: someone takes a batch model that works and forces it onto a live stream.

The book is blunt about it: batch modeling doesn't translate to streaming. Try continuously updating a slowly changing dimension on an unbounded stream and you will bring your warehouse to its knees. There is no agreed approach yet — the advice is simple: stop pretending the schema is fixed.

A firmware update adds a field, a CDC feed recasts a date, and your rigid model breaks at 2 AM. The fix is a flexible schema: store the raw stream with the history, business logic downstream.

Same logic for transformations. A query retrieves data; a transformation saves the result, so the next ten jobs don't all pay for the same work. Batch does it on a schedule, streaming does it continuously. Micro-batch versus true streaming is a use-case question: metrics every few minutes, micro-batch is fine; every second, true streaming earns its keep.

From my own work:

Our batch pipelines run on Airflow, and the churn model features are built once from stored, transformed tables — nobody re-runs the heavy joins twice. The healthcare feeds I work with change shape without warning, so we keep the raw data flexible and transform downstream.

The takeaway: model a stream loosely, transform deliberately, and pick the style by the latency.

Day 48 of my read-through of Fundamentals of Data Engineering.
