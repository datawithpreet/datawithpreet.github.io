---
layout: daily-post
title: "Monitoring streams: input rate vs. processing rate"
description: "A running stream is not a healthy stream: read input rate against processing rate as a trend, watch batch duration against the trigger interval, and fix skew, sink, and caps before adding compute."
date: 2026-12-10
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Monitoring streams: input rate vs. processing rate

The stream is running. That is what the job page says, and it is technically true.

No failed tasks. No red banners. Batches completing, one after another.

And yet the target table is quietly falling behind the source. The data is there. It is just arriving later and later, and nobody notices until someone asks why the dashboard looks stale.

A running stream is not the same as a healthy stream. The difference shows up in two numbers, and once you know how to read them, most streaming incidents stop being mysterious.

![diagram 56-1](/assets/img/databricks-edu-series/diagram-56-1-two-rates.svg)

The first number is the input rate: how many rows per second are arriving at the stream. The second is the processing rate: how many rows per second the stream is actually getting through.

That is really the whole health check. Everything else is detail.

If the processing rate keeps up with the input rate, the stream is holding its ground. Data may still arrive with some delay — trigger intervals and watermarks see to that — but the delay is stable. It is not growing.

If the input rate stays above the processing rate, the stream is losing. Every second adds a little more backlog. The lag does not stay where it is; it compounds. A stream that falls slightly behind during a busy hour and never catches up is a stream whose data gets staler every day.

The word that matters there is "stays". A short burst proves nothing. Sources spike. A file lands late and carries more rows than usual. One micro-batch runs long because a shuffle skewed. What you are looking for is the trend across many batches, not the shape of any single one.

Spark exposes both numbers on every micro-batch, in the query progress. You do not need a dashboard product to start reading them.

```python
progress = query.lastProgress

print(progress["batchId"])
print(progress["inputRowsPerSecond"])
print(progress["processedRowsPerSecond"])
print(progress["numInputRows"])
```

The inputRowsPerSecond field is the arrival rate the source reported for that batch. The processedRowsPerSecond field is how fast the batch actually chewed through its rows. The numInputRows field tells you how big the batch was, which is the context that keeps the other two honest — rates from a tiny batch are noisy, and rates from an empty batch mean almost nothing.

For anything beyond a quick look, attach a listener and record every batch. Then the trend is yours to query instead of something you eyeball in a notebook.

```python
from pyspark.sql.streaming import StreamingQueryListener

class RateLogger(StreamingQueryListener):
    def onQueryProgress(self, event):
        p = event.progress
        print(p.batchId, p.inputRowsPerSecond, p.processedRowsPerSecond)

    def onQueryStarted(self, event):
        pass

    def onQueryTerminated(self, event):
        pass

spark.streams.addListener(RateLogger())
```

In production you would write those events to a table or a metrics system rather than print them. The shape is the same either way: one row per batch, both rates, and a timestamp.

![diagram 56-2](/assets/img/databricks-edu-series/diagram-56-2-backlog.svg)

Now, what does a growing backlog actually look like, depending on the source?

With a message queue, the backlog lives in the queue. Unread messages pile up, consumer lag grows, and the queue's retention window becomes a quiet deadline. Fall behind far enough and the oldest unread data can expire before you ever process it. That is the version of this problem that loses data.

With file ingestion, the backlog lives in the landing zone. Files arrive faster than the stream picks them up, so the set of unprocessed files grows. Nothing expires, which is safer, but the table still drifts further from reality, and the eventual catch-up batch gets bigger and slower.

Either way, the symptom in the target is identical: freshness degrades gradually, with no error anywhere. That gradual quality is exactly why it gets missed. Failures page people. Slow drift does not.

There is a second comparison worth making, alongside the two rates: batch duration against trigger interval. If each micro-batch takes longer to run than the interval between triggers, the stream never idles. It starts the next batch the moment the previous one ends, and any burst puts it further behind. A stream with no idle time has no slack, and slack is what absorbs spikes.

The query progress carries that too, in the duration breakdown for the batch. When trigger execution time keeps eating the whole interval, you are looking at a capacity problem even before the rates diverge.

So the stream is falling behind. What do you fix, and in what order?

Start with the cheapest explanations, because they are the most common. Is the batch duration dominated by one stage? A skewed join or aggregation can leave most executors idle while one task grinds. Adding workers does nothing for skew. The fix is in the data shape — salting, a better join strategy, or a watermark that lets state shrink.

Is the sink the bottleneck? A stream can only go as fast as its slowest write. Small, frequent writes to a table, an expensive MERGE on every micro-batch, or a downstream system that throttles you will all cap the processing rate no matter how much compute sits upstream. Sometimes the honest fix is a longer trigger interval, so each batch is big enough to write efficiently.

Is the stream throttling itself on purpose? Options that cap how much each batch reads — a maximum number of files or offsets per trigger — are there to protect the pipeline from a flood. They also put a hard ceiling on the processing rate. If someone set that ceiling during an incident and never revisited it, the stream will fall behind at exactly that ceiling, forever, while looking perfectly calm.

Only after those checks does "add compute" become the answer. More workers help when the work is genuinely parallel and evenly spread. They do not help skew, a slow sink, or a self-imposed cap, and they cost money while not helping.

![diagram 56-3](/assets/img/databricks-edu-series/diagram-56-3-fixes.svg)

One more trap, in the opposite direction. A processing rate comfortably above the input rate is not automatically good news. It can mean the stream is catching up after a backlog, which is what you want. It can also mean the input has dried up — an upstream job stopped, a source partition went quiet — and the stream is processing almost nothing, very efficiently.

That is why the rates should never be read alone. Read them with the batch row count, and with a freshness check on the target: how old is the newest data in the table? Rates tell you about motion. Freshness tells you about the thing the business actually cares about.

The alerting version of this is simple to state. Alert when the input rate stays above the processing rate across a sustained window. Alert when batch duration keeps meeting or exceeding the trigger interval. Alert when the newest data in the target gets older than the freshness you promised.

None of those alerts require the stream to fail. That is the point. By the time a falling-behind stream fails, the backlog is the incident.

Two numbers, read as a trend, with batch size and freshness beside them. That is most of stream monitoring. The rest is knowing which fix the shape of the problem is asking for.

When did you last check whether your stream is keeping up — not running, keeping up?
