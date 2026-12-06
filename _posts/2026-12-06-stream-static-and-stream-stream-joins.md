---
layout: daily-post
title: "Stream-static and stream-stream joins"
description: "Two joins, two different ways to break a stream: a lookup that gets slower as the table grows, and a rendezvous that refuses to run without a time window."
date: 2026-12-06
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Stream-static and stream-stream joins

A remote-monitoring team streams heart-rate alerts into Databricks — one row per alert, with a patient ID and a timestamp. Two questions come up in the same week.

First, the care team wants every alert labelled with the patient's care team and escalation contact, which live in a reference table that changes a few times a week.

Second, the clinicians want to know whether a dose of medication was given shortly before each alert, and the medication administrations arrive as a second stream.

Both are joins. Both look like ordinary SQL. And both broke, in completely different ways.

![diagram 52-1](/assets/img/databricks-edu-series/diagram-52-1-two-joins.svg)

Start with the easy one: joining a stream to a static table.

A stream-static join is exactly what it sounds like. One side is a stream, the other is a table that sits still while the query runs. The code is the join you would write in batch:

```python
alerts = spark.readStream.format("delta").table("monitoring.alerts")
care_team = spark.read.format("delta").table("reference.care_team")

enriched = alerts.join(care_team, "patient_id", "left")
```

This works. It also has a catch that does not show up until the reference table gets big.

Spark re-reads the static side on every micro-batch. Each batch, it runs the static query again and joins the fresh rows against it. When the care-team table had a few thousand rows, nobody noticed. When it grew to include every patient, every care team, and every escalation contact across several programmes, each batch started paying the cost of scanning it — and the batches got slower even though the alerts themselves had not changed.

The fix is to cache the static side:

```python
care_team_cached = (
    spark.read.format("delta").table("reference.care_team").cache()
)
enriched = alerts.join(care_team_cached, "patient_id", "left")
```

Cached once, reused by every batch. The batches go back to being fast. But caching buys speed with staleness: the cached copy is a snapshot, and a new care-team assignment will not show up in the stream until the query restarts and the cache is rebuilt. If the table changes rarely, that is a good trade. If it changes hourly, it is not.

There is a middle ground. If the static side is small — a lookup of a few thousand rows, not millions — broadcast it, so Spark ships a copy to every worker instead of shuffling both sides:

```python
from pyspark.sql import functions as F

enriched = alerts.join(
    F.broadcast(care_team), "patient_id", "left")
```

And if the static side is a Delta table that changes, remember that the stream will see the table as it was when each batch read it, not as a single frozen snapshot across the whole run. A stream-static join is simple, but "static" means "read once per batch", not "never changes".

That was the first break: a join that worked, then quietly got slower as the table it read every batch grew. The second break was louder.

![diagram 52-2](/assets/img/databricks-edu-series/diagram-52-2-time-window.svg)

Joining two streams is a different problem, because neither side sits still.

The team wrote the obvious query: join the alerts stream to the doses stream on patient ID, so each alert carries the most recent dose. Spark refused to run it. The error said the join needed a watermark, and a condition on event time.

That error is the engine being honest about something a batch join never has to face. In a batch join, both tables are finished — every row is already there. In a stream-stream join, the matching row may not have arrived yet. An alert at 10:00 might match a dose recorded at 09:45 that is still making its way through the pipeline. So the engine has to hold the alert in state and wait.

Waiting forever is not an option. Without a bound, the state grows with every row that has not yet found a match, and the query eventually dies the way every unbounded state store dies — slowly, then all at once.

So Spark demands two things before it will run a stream-stream join. A watermark on both sides, and a time condition in the join that bounds how far apart two matching rows can be.

Here is the fixed version:

```python
alerts = (
    spark.readStream.format("delta").table("monitoring.alerts")
    .withWatermark("event_time", "10 minutes")
)
doses = (
    spark.readStream.format("delta").table("monitoring.doses")
    .withWatermark("admin_time", "10 minutes")
)

correlated = alerts.join(
    doses,
    (alerts.patient_id == doses.patient_id)
    & (doses.admin_time >= alerts.event_time - F.expr("INTERVAL 30 minutes"))
    & (doses.admin_time <= alerts.event_time),
    "inner",
)
```

Read the condition as the rule for the match: the dose must belong to the same patient, and it must have been given in the thirty minutes before the alert. A dose from an hour earlier cannot match, and neither can one from after the alert.

Once that bound exists, the engine knows when a row can be forgotten. When the watermark passes an alert's event time plus the thirty-minute window, no future dose can match it, so the alert leaves the state store. The watermark is doing the same job here that it does for aggregations: it is the retention policy.

That also explains the output mode rule. A stream-stream join only supports append mode. The engine can only emit a row once, when the match is found, because it cannot go back and rewrite output it already sent. If you need updates to earlier output, a stream-stream join is the wrong tool — write the streams to tables and join them in batch instead.

One more behaviour catches people out, and it is the one the team hit next. With an inner join, an alert with no matching dose simply never appears in the output. That is correct, but the clinicians also wanted to see alerts with no dose at all — the cases where nobody gave anything before the alert.

A left outer join does that, but not the way people expect. The unmatched alert is not emitted immediately. The engine cannot know there is no dose until the watermark has passed the end of the alert's thirty-minute window, because a late dose could still arrive. So the alert sits in state, and only when the watermark passes does the engine give up waiting and emit it unmatched.

That delay is not a bug. It is the price of asking a streaming engine a question about something that has not happened yet. The output arrives late by exactly the watermark delay plus the window — and if your downstream dashboard expects instant rows, that is the first thing to explain.

The same logic runs in reverse. If doses can arrive late, the watermark on the doses side has to be long enough to cover how late they actually arrive. Set it shorter than the real lateness and the late doses are dropped before they can match anything, silently. The join looks healthy, the output looks complete, and the matches that should have been there are simply missing.

![diagram 52-3](/assets/img/databricks-edu-series/diagram-52-3-checklist.svg)

Here is how the team ended up thinking about it, and it fits on a sticky note.

A stream-static join is a lookup. The static side is re-read every batch, so keep it small or cache it — and know that a cached copy goes stale until the query restarts. If the reference data changes constantly, a stream-static join may be the wrong shape entirely, and a lookup against the table in a downstream batch step is the honest alternative.

A stream-stream join is a rendezvous. Both sides flow, rows wait in state for their match, and the match needs a time window. Watermarks on both sides, a time-bounded condition, append mode only. If you cannot state the time window — "within thirty minutes before" — you do not have a stream-stream join yet, you have a question the engine cannot answer.

And when either join starts misbehaving, look at the same two places: the state metrics, and the watermark. State that never shrinks means the bound is missing or the watermark is not moving. Matches that never appear mean the watermark is shorter than the real lateness, and the rows you needed were dropped before they could meet.

Joins in batch are about matching keys. Joins in streaming are about matching keys in time. Get the time part right and the rest is ordinary SQL.

When did you last join two streams — and could you say, in one sentence, how far apart in time a match is allowed to be?
