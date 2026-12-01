---
layout: daily-post
title: "Watermarks: handling late data without waiting forever"
description: "Six check-ins vanished from a clinic dashboard because they arrived late. A watermark is the line that says how late is too late — and picking it from measured data instead of gut feel is the whole job."
date: 2026-12-01
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Watermarks: handling late data without waiting forever

Picture this. A clinic runs a streaming dashboard that counts patient check-ins in fifteen-minute windows. A patient taps "I'm here" on their phone at 9:02, the event lands in the stream at 9:02, and the 9:00–9:15 window ticks up by one. Simple. The dashboard looks right all morning.

Then the afternoon shift starts, and the numbers stop adding up. The front desk counts forty check-ins between 1:00 and 1:15. The dashboard says thirty-four. Nobody changed the query. Nobody restarted anything. Six check-ins just never appeared.

The missing six were not lost. They were late. Their phones had no signal in the parking garage, so the app held the events and uploaded them in a burst at 1:20 — each one still stamped with its real time, 1:04, 1:07, 1:11. By the time they arrived, the 1:00–1:15 window had already been written out and closed. The engine had moved on. The events were dropped silently, with no error and no warning.

That is the watermark problem, and every streaming pipeline has it. Data arrives late. You cannot wait forever for it. So you have to decide, in advance, how late is too late — and that decision is the watermark.

The first thing to get straight is that a stream has two clocks, and they disagree. Event time is when something actually happened: the patient tapped the button at 1:04. Processing time is when your pipeline sees it: 1:20, after the phone found signal. In a batch job this distinction does not exist, because all the data is already there when you start. In a stream, the gap between the two clocks is the whole problem.

A watermark is a line drawn on the event-time clock. It says: I have seen events up to this point, so I will assume nothing older than this point minus my delay is ever coming again. The engine tracks the newest event time it has seen, subtracts the delay you configured, and that is the watermark.

With a ten-minute watermark, the moment the engine sees an event stamped 1:20, the watermark moves to 1:10. Any event stamped before 1:10 that arrives after that moment is late beyond the threshold, and the engine is allowed to drop it. The docs say such records might still be processed, but that is not guaranteed, and you should never build a pipeline that depends on it.

![diagram 47](/assets/img/databricks-edu-series/diagram-47-1-two-clocks.svg)

Here is why the watermark exists at all. A windowed aggregation has to keep state: the running count for every window that is still open. Without a watermark, the engine has no way to know when a window is finished, so it keeps every window's state forever. The state store grows with every window, every day, until the executor runs out of memory and the query dies at 2 AM. That is the first wrong pattern, and it is the most common one: a streaming aggregation with no watermark at all.

The second wrong pattern is the opposite mistake. A team gets bitten by the state growth, reads that a watermark fixes it, and sets one minute because one minute sounds safe and fast. The state stays small. The query runs beautifully. And late data gets dropped silently, exactly like those six check-ins. The dashboard undercounts, nobody notices for weeks, and when someone finally does, the data is gone — append mode already wrote the window out, and the late events were never recorded anywhere.

The third wrong pattern is a watermark so long it defeats the purpose. A one-day watermark on a fifteen-minute window means the engine holds a full day of window state in memory and, in append mode, delays every result by a day. Your "real-time" dashboard is now a yesterday dashboard, and the state store is nearly as bloated as if you had no watermark at all. All three mistakes come from the same root cause: the watermark was picked by gut feel instead of measured from the data.

The fix starts before you write the streaming query. Run a batch query over your historical events and measure how late they actually are. For each event, take the gap between when it arrived and when it happened, and look at the distribution.

```python
late_events = (
    spark.read.table("bronze.checkin_events")
    .withColumn("lateness_min",
        (unix_timestamp("ingest_time") - unix_timestamp("event_time")) / 60)
)

late_events.select(
    expr("percentile_approx(lateness_min, array(0.5, 0.9, 0.99, 0.999))")
    .alias("lateness_percentiles")
).show(truncate=False)
```

This tells you what you are actually dealing with. If the 99th percentile of lateness is eight minutes, a ten-minute watermark covers nearly everything your data does in practice, and the events it drops are the rare stragglers you can afford to lose — or handle separately. If the 99th percentile is four hours, because a whole fleet of devices syncs overnight, then no watermark is going to save you, and the honest answer is a different design: a batch reconciliation job that corrects the streaming numbers after the fact.

Once you know the number, the query itself is simple. Declare the watermark on the event-time column, group by window, and let append mode do the rest.

```python
checkins = (
    spark.readStream
    .format("delta")
    .table("bronze.checkin_events")
    .withWatermark("event_time", "10 minutes")
    .groupBy(window("event_time", "15 minutes"))
    .agg(count("*").alias("checkin_count"))
)

query = (
    checkins.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "/checkpoints/checkin_counts")
    .trigger(processingTime="1 minute")
    .toTable("gold.checkins_per_15min")
)
```

Three things in that query are doing real work. The watermark says how late is too late: ten minutes. The window says how the counts are grouped: fifteen minutes. The output mode says when results are written: append mode waits until the watermark passes the end of a window, then writes the final count once and drops the state. That is the whole contract. A window is not written until its time has passed the watermark, and once it is written, late events for it are gone.

![diagram 47](/assets/img/databricks-edu-series/diagram-47-2-watermark-advances.svg)

The output mode matters more than people expect, because the watermark behaves differently in each one. In append mode, results are written only after the watermark passes the window, so a long watermark delays every number. In update mode, results are written as soon as they are calculated and updated as new data arrives — but the state is still dropped once the watermark passes, so a late event after that point is still lost. In complete mode, the state is never dropped at all, which means the watermark does nothing for memory and the whole table is rewritten on every micro-batch. If you are reaching for complete mode, you probably do not need a watermark, and if you need a watermark, you probably do not want complete mode.

![diagram 47](/assets/img/databricks-edu-series/diagram-47-3-output-modes.svg)

The first is that the watermark only moves when new data arrives. It is computed from the newest event time the engine has actually seen. If the stream goes quiet overnight — no check-ins between midnight and 6 AM — the watermark freezes. Windows from the evening stay open, state stays held, and nothing is emitted until morning traffic restarts the clock. That is normal behaviour, not a bug, but it catches teams off guard the first time a quiet period makes their dashboard look stuck.

The second is that when a query has more than one watermark, Spark uses the earliest one. If you join two streams and one has a five-minute watermark and the other has an hour, the effective watermark is five minutes. The strictest source sets the pace for the whole query.

The third is the one that costs teams the most sleep: in append mode, dropped late data is silent. There is no error, no dead-letter table, no counter on the dashboard. If you care about the events you drop — and for anything where the numbers feed a decision, you should — you have to watch for them yourself. One practical pattern is a second, watermark-free query that counts events by event time and compares against what the windowed query emitted. If the two disagree, the gap is your late data, and now it is a number you can see instead of a suspicion you cannot prove.

So the watermark is not a tuning knob. It is a business decision disguised as a configuration value. It says: this is how late our data is allowed to be, and this is the point at which we stop waiting and publish the number. Pick it from the measured lateness of your own data, not from a blog post. Then check the gap between what arrived and what got counted, because the events you drop are the only ones that will ever surprise you.

What is the 99th percentile of lateness in your stream — and is your watermark actually covering it?
