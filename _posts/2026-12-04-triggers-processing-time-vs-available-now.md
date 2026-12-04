---
layout: daily-post
title: "Triggers: processing time vs. available now"
description: "A stream that checked an empty source thousands of times an hour, and a backfill that died swallowing three days of data in one batch. The trigger decides when a stream wakes up — and what it costs."
date: 2026-12-04
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Triggers: processing time vs. available now

A hospital operations team streams bed-occupancy events into Databricks — every admission, transfer, and discharge, as it happens. The dashboard on the ward wall shows how many beds are free right now. It is the kind of job streaming was built for.

The first version of their pipeline ran beautifully for a month. Then the cloud bill arrived, and the line for storage requests was larger than the line for compute. The stream was doing almost no work. It was just checking, over and over, whether anything new had arrived — thousands of times an hour, all day and all night, including the hours when nobody was admitted at all.

The second version had the opposite problem. A different team ran a backfill job to reprocess a weekend of missed events, using the old one-shot trigger. The job tried to swallow three days of data in a single micro-batch, ran out of memory, and died halfway through. The data was still there, unprocessed, and the retry did the same thing again.

Two failures, one cause: nobody had thought about the trigger. The trigger is the setting that decides when a streaming query wakes up and looks for new data. It sounds like a small detail. It decides your latency, your cost, and whether a backfill finishes at all.

![diagram 50-1](/assets/img/databricks-edu-series/diagram-50-1-four-triggers.svg)

A trigger answers two questions at once: how often does the stream check for new data, and how much data does each check process? There are four answers, and three of them are useful.

If you set no trigger at all, Structured Streaming uses the default: a processing-time trigger with an interval of zero. Each micro-batch starts the moment the previous one finishes. Nothing waits. If new data is arriving constantly, that is the lowest latency a micro-batch stream can give you — the delay is just however long one micro-batch takes to run.

But the default never rests. When no new data has arrived, it still polls the source, and each poll is a storage API call. On a quiet source, most of those calls find nothing. That is what happened to the hospital team: a stream checking an almost-empty landing zone thousands of times an hour, paying for every check. The default trigger is the right choice when latency genuinely matters — an alert that has to fire within seconds — and the wrong choice when the dashboard updates every few minutes anyway.

The fix for that team was one line: a fixed processing-time interval.

```python
query = (
    occupancy.writeStream
    .format("delta")
    .trigger(processingTime="5 minutes")
    .outputMode("append")
    .option("checkpointLocation",
            "/Volumes/main/ops/checkpoints/bed_occupancy")
    .toTable("gold.bed_occupancy")
)
```

A processing-time trigger runs a micro-batch on a fixed schedule — every five minutes, every thirty seconds, whatever you set — and processes whatever has arrived since the last one. The interval is how often the query checks the source. If a batch takes longer than the interval, the next one simply starts when the previous one finishes; the schedule does not pile up batches on top of each other.

This is the workhorse trigger, and it is the right default for most dashboards and alerts. Pick the interval from the latency the business actually needs, not from the smallest number you can type. A ward dashboard that a human glances at every few minutes does not need a five-second trigger. Every second you shave off the interval is paid for in polls, and polls are not free.

The third trigger is the one people reach for last and should probably reach for first. Available-now processes everything that is currently available — in one or more micro-batches — and then stops. The query runs, catches up, and exits. It turns a streaming query into a scheduled batch job, which means you can run it from a Lakeflow Job on a cron schedule instead of leaving a cluster up all day.

```python
query = (
    occupancy.writeStream
    .format("delta")
    .trigger(availableNow=True)
    .outputMode("append")
    .option("checkpointLocation",
            "/Volumes/main/ops/checkpoints/bed_occupancy")
    .toTable("gold.bed_occupancy")
)
```

That is the trigger for the backfill job, the hourly rollup, and the nightly catch-up. It is also the only trigger that works on serverless notebooks and jobs — on serverless compute, Databricks accepts available-now and the deprecated once trigger, and nothing else. If your team is moving to serverless, the trigger choice is already made for you.

Available-now also replaces the old one-shot trigger, and the difference between them is the difference between the backfill that worked and the one that died. The old trigger, Trigger.Once, processed the entire backlog as a single micro-batch. Three days of missed events in one batch meant one giant task list, one giant state update, and a cluster that ran out of memory before it finished. Databricks deprecated it in Runtime 11.3 for exactly that reason.

![diagram 50-2](/assets/img/databricks-edu-series/diagram-50-2-once-trap.svg)

Available-now does the same job differently: it splits the backlog into several bounded micro-batches and honours the source's sizing options, so a large catch-up is processed in pieces the cluster can actually hold. The same three days of data, processed in ten batches instead of one, finishes without drama. The checkpoint advances after each batch, so if the job is interrupted halfway, the retry picks up where it left off instead of starting over.

There is a fourth trigger, real-time mode, and it is worth knowing about without reaching for it too quickly. Real-time mode runs one long batch and processes records as they arrive, with end-to-end latency as low as five milliseconds. The interval you pass — for example, five minutes — sets the length of that long-running batch and how often it checkpoints, not the per-record latency. It is built for operational workloads where sub-second response matters: fraud checks, live personalization, an alert that has to fire before the patient leaves the ward.

It is not a faster version of the other triggers. It changes the execution model underneath, it needs the right runtime, and most dashboards do not need it. If your latency requirement is measured in seconds, a processing-time trigger with a short interval gets you there with far less complexity. If it is measured in milliseconds, that is when real-time mode earns its keep.

One more name you will meet in old code and old blog posts: continuous processing. It was Spark's experimental attempt at true per-record streaming. It is not supported on Databricks. If you see `.trigger(continuous="1 second")` in a notebook someone copied from the internet, replace it — with real-time mode if the workload truly needs it, and with a short processing-time interval in almost every other case.

![diagram 50-3](/assets/img/databricks-edu-series/diagram-50-3-which-trigger.svg)

So the decision is short, and it is worth making before you write the query, not after the bill arrives.

If the stream has to be always on and the latency is measured in seconds, set a processing-time interval and size it to the latency the business actually needs. The default, no trigger at all, is the fastest option — and the most expensive one to leave running on a quiet source.

If the work can wait for a schedule — an hourly rollup, a nightly catch-up, a backfill after an outage — use available-now and run it as a scheduled job. The cluster starts, catches up in bounded batches, and stops. Nothing polls an empty source all night.

If the latency is measured in milliseconds and the workload is genuinely operational, look at real-time mode. And if you are on serverless compute, the choice is already made: available-now is the trigger you get.

The hospital team ended up with two streams, not one. The ward dashboard runs on a five-minute processing-time trigger, because nobody watches a bed count second by second. The backfill and the nightly rollup run on available-now, from a scheduled job that starts, catches up, and stops. Same data, same query, different triggers — and the storage-request line on the bill fell back to where it belonged.

The trigger is not a tuning detail you get to later. It is the first decision in the query, because it decides how often the stream works, how much it works on, and whether it ever stops.

When did you last check which trigger your stream is actually running on — and is it the one your workload needs, or just the one it shipped with?
