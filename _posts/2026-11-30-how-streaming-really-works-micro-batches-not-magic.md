---
layout: daily-post
title: "How streaming really works: micro-batches, not magic"
description: "The dashboard was two minutes behind and nothing was broken. Structured Streaming is a loop of tiny batch jobs — and once you see the loop, the trigger, the watermark, and the checkpoint all make sense."
date: 2026-11-30
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

How streaming really works: micro-batches, not magic

Picture this. A team ships its first streaming pipeline on a Friday afternoon. Orders flow in from the website, a Structured Streaming query reads them from Kafka, and a dashboard shows revenue as it happens. The demo goes well. Everyone says the word real-time about forty times.

On Monday morning, the dashboard is two minutes behind. Not broken, just behind. Every number arrives a couple of minutes after the order does. The product manager asks why the real-time dashboard is not real-time. The engineer opens the streaming query and realises something uncomfortable: they have no mental model of what the query is actually doing.

That is the most common streaming mistake, and it happens before a single line of code runs. People picture a stream as a river — data flowing continuously through a pipe, processed the instant it arrives. Structured Streaming does not work like that. It works like a loop of tiny batch jobs, and once you see the loop, half the confusing behaviour in streaming stops being confusing.

Here is the model. You write a query the same way you would write a batch query: read a source, transform it, write it somewhere. The difference is that the engine does not run your query once. It runs it over and over again, forever, in small slices.

Each run is called a micro-batch. The engine checks the source for new data, runs your query as an ordinary Spark job over just that new data, writes the results, records how far it got, and starts again.

That is the whole trick. There is no continuous flow. There is a loop: check, run, write, record, repeat. Everything else in Structured Streaming — triggers, watermarks, output modes, checkpoints — is a knob on that loop.

![diagram 46](/assets/img/databricks-edu-series/diagram-46-1-micro-batch-loop.svg)

Once you see the loop, the latency question answers itself. Your dashboard is not slow because the cluster is slow. It is slow because each micro-batch takes time, and the next one cannot start until the current one finishes. If a batch takes ninety seconds to run, your freshest data is at least ninety seconds old.

This is where the first wrong pattern shows up. A team sees lag and reaches for the trigger, assuming a smaller interval means faster data. They set `processingTime` to one second, expecting one-second latency. What they actually get is a query that spends most of its life starting up: scheduling tasks, planning the query, opening files, committing offsets. The batches get smaller but the overhead stays the same, so the proportion of time spent doing real work shrinks.

The fix is to understand that the trigger has three honest jobs, and to pick the one that matches what you actually want.

The default, with no trigger set at all, means the next micro-batch starts the moment the previous one finishes. Databricks describes this as a `processingTime` trigger with a zero-millisecond interval. It is the lowest-latency option in the micro-batch world, and it is also the most expensive, because the cluster never rests.

A `processingTime` trigger of, say, ten seconds means the engine checks for new data every ten seconds and runs a batch if anything arrived. If nothing arrived, it waits. This is the right choice for most dashboards and near-real-time pipelines. The interval is a trade-off you control: shorter means fresher data and more overhead, longer means cheaper runs and staler data. Ten seconds or thirty seconds is a sane starting point for most teams. One second almost never is.

`availableNow` is the third option, and it is the one people reach for last even though it solves the most common production pattern. It drains everything currently available, in one or more batches, and then stops. It replaced the old `Trigger.Once`, which processed the backlog as a single batch and could run a machine out of memory after a long weekend. `availableNow` is the right shape for a scheduled incremental load: a job that runs every hour, catches up on whatever arrived, and shuts down. If your pipeline does not need to run continuously, do not run it continuously.

![diagram 46](/assets/img/databricks-edu-series/diagram-46-2-three-triggers.svg)

The loop also explains the part of streaming that scares people most: what happens when something fails. A micro-batch is not committed until two things are true: the results are written, and the progress is recorded. That progress lives in the checkpoint location, and the checkpoint is the reason a restarted stream picks up where it left off instead of starting over.

Every micro-batch writes the range of offsets it is about to read into the checkpoint's write-ahead log, runs as an ordinary Spark job, and is marked committed after the sink write. If the job dies halfway through, the next run replays from the last committed offset. That bookkeeping is how Structured Streaming delivers exactly-once results — but only with a replayable source and an idempotent sink. A source that cannot be replayed, or a sink that duplicates on retry, breaks the guarantee, and no setting fixes that.

The loop explains one more thing: late data. In a batch job, all the data is there before you start. In a stream, some of it arrives late — a phone that was offline for an hour finally uploads its events, and those events carry timestamps from an hour ago. The engine cannot wait forever, so you tell it how late is too late. That is the watermark.

A watermark of ten minutes says: once I have seen data up to 12:10, I will assume nothing older than 12:00 is coming, and I can drop the state for that window. A short watermark frees memory quickly but drops late data. A long one keeps late data but holds state longer. The right value matches how late your data actually arrives, and the only way to know that is to measure it.

![diagram 46](/assets/img/databricks-edu-series/diagram-46-3-watermark-late-data.svg)

Putting it together, a sane streaming query looks less like magic and more like a batch job with four deliberate choices:

```python
orders = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", brokers)
    .option("subscribe", "orders")
    .load()
)

enriched = (
    orders
    .withWatermark("event_time", "10 minutes")
    .groupBy(window("event_time", "5 minutes"), "region")
    .agg(sum("amount").alias("revenue"))
)

query = (
    enriched.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "/checkpoints/orders_revenue")
    .trigger(processingTime="30 seconds")
    .toTable("gold.revenue_by_region_5min")
)
```

Four decisions, all visible. The watermark says how late is too late. The output mode says what gets written — append, in this case, only new rows. The checkpoint location says where progress is recorded. The trigger says how often the loop runs. Nothing here is magic. It is a loop with knobs, and each knob has a cost.

The wrong version of this same query is the one most teams write first:

```python
query = (
    enriched.writeStream
    .format("delta")
    .outputMode("complete")
    .trigger(processingTime="1 second")
    .toTable("gold.revenue_by_region_5min")
)
```

No checkpoint, so a restart reprocesses everything or fails. A one-second trigger, so the cluster spends its life starting batches instead of running them. And complete output mode on an aggregation, which rewrites the whole result on every micro-batch — the most expensive way to publish a number that only grows. Each choice looks small. Together they are the difference between a pipeline that runs for a year and one that pages someone at 2 AM.

None of this requires understanding Spark internals. It requires one picture in your head: a loop that checks, runs, writes, and records, over and over. When a stream is slow, ask which part of the loop is slow — the batch itself, or the wait between batches. When a stream duplicates data, ask whether the source is replayable and the sink is idempotent. When a stream falls behind, check whether the batches are getting bigger faster than the loop can clear them. That is the whole debugging method, and it fits in one sentence: find the slow step in the loop.

Streaming feels hard because the documentation describes features. The features make sense once the loop is in your head. Learn the loop first; the knobs are easy after that.

So before you write your next streaming query, answer one question: is this actually a stream, or is it a batch job that runs every hour? If it is the second one, `availableNow` and a schedule will save you money and sleep. If it is genuinely a stream, set a trigger you can afford, a watermark you have measured, and a checkpoint you will never delete.

What does your streaming query actually do between batches — and how long is it really waiting?
