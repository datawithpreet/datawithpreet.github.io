---
layout: daily-post
title: "Stateful streaming and the state store"
description: "A stream that ran beautifully for two weeks, then died — not from more data, but from state it never threw away. What the state store holds, and how a watermark bounds it."
date: 2026-12-05
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Stateful streaming and the state store

A remote-monitoring team streams vitals from wearable devices into Databricks — heart rate, oxygen saturation, a reading every few seconds per patient. The pipeline deduplicates the readings, counts alerts per patient per hour, and writes the result to a dashboard the care team watches around the clock.

For the first two weeks, it ran beautifully, batches finishing in seconds. Then the batches started taking longer — a minute, then five. One morning the job died: an executor ran out of memory. The team restarted it, it caught up, and the next day it died again, sooner.

Nothing about the incoming data had changed. Same patients, same rate, same readings. What had changed was something nobody on the team had ever looked at: the state store. Every batch had been adding rows to it, and not one row had ever been removed. The stream was not processing data any more. It was carrying it.

![diagram 51-1](/assets/img/databricks-edu-series/diagram-51-1-what-is-state.svg)

Most streaming operations forget. A filter looks at a row, decides, and moves on. A map transforms a row and lets it go. Those are stateless operations, and a stateless stream can run forever on the same amount of memory, because it never accumulates anything.

A stateful operation is different. It has to remember. A groupBy counting alerts per patient per hour has to keep a running count for every patient and every hour until that hour is finished. A dropDuplicates has to remember every key it has already seen, so it can recognise the second copy. A stream-stream join has to hold rows from both sides until a match arrives. A mapGroupsWithState keeps whatever your code tells it to keep, for as long as you tell it to.

That memory lives in the state store. There is one state store instance per stateful operator, per shuffle partition — so the number of instances is fixed by spark.sql.shuffle.partitions when the query first runs, and it is recorded in the checkpoint. Every micro-batch reads the state it needs, updates it, and writes the changes back to the checkpoint directory. If the query restarts, it reloads the state from the checkpoint and carries on as if nothing happened.

So far, so reasonable. The problem is what happens when state only grows.

Here is the version of the monitoring query that broke:

```python
alerts = (
    vitals
    .groupBy("patient_id", window("event_time", "1 hour"))
    .agg(count("*").alias("alert_count"))
)
```

There is nothing wrong with the shape of this query. The problem is what it does not say: there is no watermark, so Spark has no idea when an hour is finished and its count can be forgotten. Every patient-hour that ever appears stays in the state store, forever — each one a row the executor has to load, keep, and checkpoint on every batch. The state store grows a little with every batch, the batches get a little slower, and eventually something runs out of room.

This is the most common stateful streaming bug there is, and it hides well, because the query works perfectly on day one. The data volume is the same every day — the state is the thing that changes, silently, in the background.

The fix starts with a watermark. A watermark is the query's statement about how late data can be, and it is also the signal that lets the engine throw state away:

```python
alerts = (
    vitals
    .withWatermark("event_time", "15 minutes")
    .groupBy("patient_id", window("event_time", "1 hour"))
    .agg(count("*").alias("alert_count"))
)
```

With that one line, Spark can evict a window's state once the watermark has passed the end of the window. The rows are dropped, the state stops growing, and the batches go back to taking seconds. The watermark is not just a late-data setting — for a stateful query, it is the retention policy.

The same rule applies to deduplication, and it is where teams get bitten twice. A plain dropDuplicates keeps every key it has ever seen:

```python
deduped = vitals.dropDuplicates(["device_id", "reading_id"])
```

That state never shrinks. If the duplicates you care about arrive within a bounded delay — a retried write, a device sending the same reading twice within a few minutes — use the watermarked form instead:

```python
deduped = (
    vitals
    .withWatermark("event_time", "10 minutes")
    .dropDuplicatesWithinWatermark(["device_id", "reading_id", "event_time"])
)
```

Note the event-time column in the key list — that is what makes eviction possible: once the watermark passes a key's event time, the key is dropped. Without the event-time column in the keys, the operator cannot evict anything at all, and the state grows with every new key. On Databricks Runtime 13.3 LTS and above, dropDuplicatesWithinWatermark is the right tool for this. If you genuinely need every duplicate removed and the number of keys has no upper bound, do not keep them all in state — use the target table as the source of truth, with a MERGE in foreachBatch, instead.

![diagram 51-2](/assets/img/databricks-edu-series/diagram-51-2-watermark-eviction.svg)

Where the state physically lives depends on the provider. The older HDFS-backed state store keeps the full state of each partition in executor memory, with the changes written to the checkpoint directory on every batch — so executor heap is the hard limit on how much state the query can hold. It is the reason the monitoring job's executor died: the state outgrew the heap.

The RocksDB state store keeps state in an embedded database on the executor's local disk, with memory used for caches and memtables rather than the whole dataset. The state can be far larger than the heap, and the failure mode moves from an out-of-memory executor to slower disk reads and a growing checkpoint. On Databricks Runtime 17.3 LTS and above, RocksDB is the default state store, and changelog checkpointing is on by default. On older runtimes, turn both on explicitly:

```python
spark.conf.set(
    "spark.sql.streaming.stateStore.providerClass",
    "com.databricks.sql.streaming.state.RocksDBStateStoreProvider")
spark.conf.set(
    "spark.sql.streaming.stateStore.rocksdb.changelogCheckpointing.enabled",
    "true")
```

Changelog checkpointing changes what gets written on each batch: instead of snapshotting the whole state, the engine writes only the changes since the last checkpoint, and uploads full snapshots in the background on a schedule. For a large state, that is the difference between a checkpoint that takes seconds and one that takes minutes — the single most effective setting for a stateful query that has started to slow down, after the watermark, which comes first.

But switching providers does not fix a query that never drops state — RocksDB on disk just takes longer to fill up. The order of fixes is always the same: bound the state first, then make storing it efficient.

So how do you know the state is growing before the executor tells you? The query reports it every batch, in the stateOperators section of its progress:

```python
p = query.lastProgress
for op in p["stateOperators"]:
    print(op["operatorName"],
          op["numRowsTotal"],
          op["memoryUsedBytes"])
```

numRowsTotal is the number of rows currently held in state for that operator. In a healthy query it levels off once the watermark starts evicting as fast as new rows arrive; if it climbs day after day, state is not being evicted. numRowsRemoved should go above zero once the watermark starts moving — if it stays at zero, the watermark is not cleaning anything up. numRowsDroppedByWatermark counts rows that arrived too late to be processed at all; if it keeps climbing, the watermark is shorter than how late the data actually arrives. memoryUsedBytes is the memory the state is using, heap or RocksDB. Watch those numbers the way you would watch the input rate, and a state problem shows up weeks before it becomes an outage.

![diagram 51-3](/assets/img/databricks-edu-series/diagram-51-3-state-checklist.svg)

The monitoring team ended up with a short checklist for every stateful query they own. Every stateful operation gets a watermark, and someone checks that it actually evicts — numRowsRemoved above zero, numRowsTotal flat. Deduplication uses the watermarked form, with the event-time column in the keys. Anything beyond small state runs on RocksDB with changelog checkpointing. And the state metrics sit on a dashboard next to the lag metrics, not buried in a log file nobody reads.

None of that is exotic. It is the boring part of streaming, the part that never appears in a demo, because a demo never runs long enough for state to matter. In production, state decides whether a stream that worked on day one still works on day ninety.

The state store is not a detail of the engine. It is the memory of your query, and like any memory, it needs something that forgets. Give it a watermark, watch the numbers, and the stream stays fast. Skip that, and the stream will keep everything you ever sent it — until the day it cannot carry any more.

When did you last look at numRowsTotal for your longest-running stream — and is it flat, or is it still climbing?
