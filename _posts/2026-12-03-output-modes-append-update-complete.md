---
layout: daily-post
title: "Output modes: append, update, complete"
description: "A hospital dashboard counted 21 visits for an hour that had 9. The output mode decides which rows a stream hands to the sink — and the sink decides whether that is a row, an update, or a mess."
date: 2026-12-03
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Output modes: append, update, complete

A hospital operations team streams patient check-in events into Databricks and wants a simple dashboard: visits per hour, updating live. The query is ten lines long. A windowed count, grouped by hour. It should be the easiest streaming job in the building.

It took them three days to get it right.

Their first attempt never wrote a single row. Their second attempt failed before it started. Their third attempt worked, but rewrote the entire results table every minute and made the dashboard flicker. Three different failures, one cause: they had picked the wrong output mode each time, and nobody on the team could say what an output mode actually decides.

An output mode is the answer to one question: when a micro-batch finishes, which rows does the stream hand to the sink? That is all it is. Not how the data is read, not how often the stream runs — just which rows go out the door each time.

![diagram 49-1](/assets/img/databricks-edu-series/diagram-49-1-three-modes.svg)

There are three answers, and they sound almost the same until you see them side by side.

Append mode only sends rows that will never change again. A row leaves the stream once, finished, and never comes back. It is the default, and for a stream with no aggregation it is the only mode that matters — every row is new, so every row goes out once. The moment you add an aggregation, though, append mode needs help deciding when a result is finished, and that help is the watermark. Without one, it cannot know when a window is closed, so it refuses to run at all.

Update mode sends every row that changed during this micro-batch, even if it will change again in the next one. A count of 5 becomes 7 becomes 9, and the sink sees all three versions. The stream is showing its working, live, as the numbers move.

Complete mode sends everything, every time. The whole result table, all rows, on every trigger. Nothing is ever sent once and forgotten; the sink gets the full picture again and again.

That is the whole menu. The trouble starts when the mode and the sink disagree about what a row means.

The team's first attempt was the most common mistake in streaming: an aggregation in append mode with no watermark.

```python
visits_per_hour = (
    checkins
    .groupBy(window("event_time", "1 hour"))
    .count()
)

query = (
    visits_per_hour.writeStream
    .format("delta")
    .outputMode("append")
    .toTable("gold.visits_per_hour")
)
```

The query failed before writing anything, with an error that says append mode is not supported for streaming aggregations without a watermark. It is not a bug. An hourly count is never finished — another check-in for 10 AM could arrive at 10:59, or at 11:40 if the data is late. With no watermark the engine has no rule for when 10 AM is done, so it will not emit the row at all. The fix is one line: tell the stream how late data can be, and append mode will write each window exactly once, when the watermark passes it.

```python
visits_per_hour = (
    checkins
    .withWatermark("event_time", "30 minutes")
    .groupBy(window("event_time", "1 hour"))
    .count()
)
```

Now the 10 AM window is written once, about 30 minutes after the hour ends, and never again. That is the trade: append mode gives you clean, final rows, but it makes you wait for them. A watermark delay of an hour means every row is at least an hour late reaching the dashboard.

The team's second attempt was update mode, and it failed for a different reason. They wanted the numbers live, not an hour late, so they switched the mode and pointed it at the same Delta table.

```python
query = (
    visits_per_hour.writeStream
    .format("delta")
    .outputMode("update")
    .toTable("gold.visits_per_hour")
)
```

Delta tables do not support update mode. A Delta sink can append rows or have its whole contents rewritten, but it cannot take a stream of "this row changed" updates and apply them in place. The query fails. This is the trap most people walk into, because update mode sounds like the obvious answer to "I want live numbers." The mode is fine. The sink cannot do what the mode asks.

There is a second version of the same trap, and it is worse because it does not fail. Suppose the sink is a plain file append, or a table written with a plain insert, and update mode is sending the 10 AM count as 5, then 7, then 9. The sink appends all three. The dashboard sums the table and reports 21 visits for an hour that had 9. Nothing errors. The numbers are just wrong, and they stay wrong until someone notices the count keeps growing after the hour is over.

![diagram 49-2](/assets/img/databricks-edu-series/diagram-49-2-update-trap.svg)

The fix for update mode is to give the sink a way to apply changes instead of stacking them. The usual pattern is foreachBatch with a MERGE: each micro-batch upserts its rows by key, so the 10 AM row is updated in place instead of appended three times. The mode emits the changes; the MERGE applies them.

```python
def upsert_batch(batch_df, batch_id):
    batch_df.createOrReplaceTempView("updates")
    spark.sql("""
        MERGE INTO gold.visits_per_hour AS t
        USING updates AS s
        ON t.window = s.window
        WHEN MATCHED THEN UPDATE SET t.count = s.count
        WHEN NOT MATCHED THEN INSERT *
    """)

query = (
    visits_per_hour.writeStream
    .foreachBatch(upsert_batch)
    .outputMode("update")
    .option("checkpointLocation",
            "/Volumes/main/ops/checkpoints/visits_hourly")
    .start()
)
```

One warning if you go this way: without a watermark, update mode never drops old windows, so the state the engine holds grows for as long as the stream runs. Add a watermark so finished windows are released, the same as you would in append mode.

The team's third attempt was complete mode, and it worked — which is why it lasted the longest. Every minute, the stream rewrote the whole visits-per-hour table with the full result so far. The dashboard was always correct. But the table had a year of hourly windows, so every trigger rewrote a year of results to change a handful of rows. The cost was silly, the writes were heavy, and any downstream job reading the table mid-rewrite saw a table being replaced under it. Complete mode is the right answer when the result is small — a handful of rows, a leaderboard, a summary — and the wrong answer the moment the result is large. It never drops state, so the engine holds every window forever, and it never sends a partial update, so the sink does the whole job every time.

![diagram 49-3](/assets/img/databricks-edu-series/diagram-49-3-which-mode.svg)

So the decision is a short one, and it is worth writing down before you write the query.

If there is no aggregation, use append. Every row is new, every row goes out once, and the mode barely matters — for a stateless stream, all three modes behave the same.

If there is an aggregation and you can wait for final numbers, use append with a watermark. Each window is written once, when it closes, and the table stays clean. Pick the watermark from the lateness you actually see in the data, not from a guess, because the delay you set is the delay your dashboard inherits.

If there is an aggregation and you need the numbers live, use update — but only with a sink that can apply changes, which usually means foreachBatch and a MERGE. Never point update mode at a Delta table directly, and never let updated rows land in an append-only sink.

If the result is small and you want the whole picture every time, use complete. It is the simplest mode to reason about, and the most expensive one to run at scale.

The hospital team ended up with append mode and a 30-minute watermark. The dashboard runs an hour behind the door, and the numbers are right. They could have had live numbers with update mode and a MERGE, and for a busier dashboard they probably should. But the first job of a streaming pipeline is to be correct, and append mode is the only one of the three that is correct by default.

Pick the mode before you pick the sink, not after. The mode decides what the sink receives, and the sink decides whether that is a row, an update, or a mess.

When did you last check which mode your stream is actually running in — and does your sink know what to do with it?
