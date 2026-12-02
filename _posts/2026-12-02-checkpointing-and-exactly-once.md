---
layout: daily-post
title: "Checkpointing and exactly-once: the folder that remembers your stream's place"
description: "A stream restarted overnight and the dashboard doubled. The checkpoint is the folder that remembers where the stream stopped — and exactly-once only holds if the sink is idempotent too."
date: 2026-12-02
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Checkpointing and exactly-once: the folder that remembers your stream's place

Picture this. A clinic streams patient check-in events into a Delta table, and a dashboard counts visits per hour. The stream has run quietly for three weeks. Nobody thinks about it. Then, on a Tuesday night, the cluster restarts for maintenance.

The stream comes back up on its own. The dashboard comes back up on its own. Everything looks fine until the morning nurse manager opens the dashboard and frowns. Yesterday's visit count has nearly doubled overnight. The clinic did not suddenly get twice as busy. Every check-in from the past three weeks is in the table twice.

Nobody changed the query. Nobody touched the data. The stream simply forgot where it had stopped, so when it restarted it read everything from the beginning and wrote it all again. That is the checkpointing problem, and it is the difference between a stream you can trust and a stream that quietly doubles your numbers the first time something restarts.

A streaming query is a job that never finishes. It reads a little, writes a little, reads a little more, forever. So it needs a memory of where it stopped — not in the cluster's RAM, which vanishes on a restart, but on durable storage, somewhere that survives the cluster going away. That memory is the checkpoint.

The checkpoint is a folder, and it holds four things. Offsets: how far into the source the stream has read, which Kafka offsets or which Delta versions or which files. State: the running contents of any windowed aggregation, the counts for windows that are still open. Commits: a record of which micro-batches finished writing, so a batch that was halfway done when the cluster died is not written twice. And metadata: the identity of the query itself, so the engine can tell whether this is the same query coming back or a different one.

On a restart, the stream reads the checkpoint first. It finds the last batch that fully committed, picks up the source from the offset after that one, reloads the aggregation state, and carries on as if nothing happened. That is the whole mechanism. The checkpoint is not a nice-to-have. It is the stream's place in the world, written down.

![diagram 48-1](/assets/img/databricks-edu-series/diagram-48-1-checkpoint-contents.svg)

This is where exactly-once comes in, and the phrase is misleading if you take it at face value. Exactly-once is not one guarantee. It is two halves bolted together, and the engine only supplies one of them.

The first half is the checkpoint. The offsets are recorded transactionally with the output, so a batch and its place in the source commit together or not at all. If the cluster dies halfway through a batch, that batch's offset is never marked as done, so the batch is replayed on restart. Nothing is skipped. That half is automatic, as long as you gave the query a checkpoint location.

The second half is the sink, and that half is yours. A replayed batch is only harmless if writing it twice produces one copy of the data. Delta gives you that for free: each micro-batch commits as a single transaction version in the Delta log, so replaying a batch that already committed is a no-op. The version is already there. But if your sink is a plain file append, a REST API, or a database table with a plain insert, a replayed batch writes twice. The engine did its half. The sink did not do yours.

So when someone says a stream is exactly-once, what they really mean is that the offsets are checkpointed and the sink is idempotent. Lose either half and you have at-least-once: every record is processed, but some records are processed twice, and the duplicates are yours to find.

![diagram 48-2](/assets/img/databricks-edu-series/diagram-48-2-restart-with-without.svg)

The first wrong pattern is the simplest one: no checkpoint at all, or a checkpoint on storage that does not survive. A checkpoint location on the driver's local disk, or a temp folder that gets wiped with the cluster, is the same as no checkpoint. The query runs fine for weeks, because nothing has restarted yet. Then the first restart arrives and the stream starts over from the source's default position. For a Kafka source that might mean the earliest offset. For Auto Loader it might mean every file in the directory. Either way, the gold table gets a second copy of history, and the dashboard doubles overnight, exactly like that clinic.

The fix is boring, which is why people skip it. Set checkpointLocation on durable storage — cloud object storage, or a Unity Catalog volume — before the query ever starts, and never move it or delete it casually. The checkpoint is part of the pipeline, not scratch space. If it lives next to the table, put it in a folder whose name starts with an underscore, because Delta's VACUUM skips those and will not clean it up by accident.

```python
query = (
    spark.readStream
    .format("delta")
    .table("bronze.checkin_events")
    .writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation",
            "/Volumes/main/ops/checkpoints/checkin_counts")
    .trigger(processingTime="1 minute")
    .toTable("gold.checkins_per_hour")
)
```

One option, one path, unique to this query.

The second wrong pattern is deleting the checkpoint to fix a stuck stream. The query fails with an error about incompatible state, someone deletes the checkpoint folder, the query starts again, and everyone relaxes. It works, in the sense that the error is gone. It also replays the entire source from the beginning and duplicates every row the stream ever wrote. Deleting a checkpoint is a full replay, not a reset button. If you genuinely need a fresh start, truncate the sink table first, then delete the checkpoint, and do it deliberately, with the replay in mind. Never delete one just to clear an error.

The third wrong pattern is two queries sharing one checkpoint location. It usually happens by copy-paste: someone duplicates a notebook, changes the output table, and forgets the checkpoint path is the same. Both queries now write their offsets into the same folder, overwriting each other. Each one restarts from the other's place, skips data, replays data, and eventually corrupts the state. One checkpoint per query, always, with the query's name in the path so a copy-paste cannot hide it.

The fourth wrong pattern lives at the edge, in foreachBatch. That is the escape hatch where you run your own code on each micro-batch — upserting into another system, calling an API, sending an alert. The engine guarantees the offsets exactly once, but it only guarantees your function is invoked at-least-once. A batch that fails halfway through your function gets retried, and your function runs again on the same data.

![diagram 48-3](/assets/img/databricks-edu-series/diagram-48-3-two-halves.svg)

If your function sends a text alert per batch, the retry sends it twice. If it inserts rows with a plain insert, the retry inserts them twice. The fix is to make the function itself idempotent: upsert by key instead of inserting, so the second run updates the same rows instead of adding new ones, or dedupe on the event id before writing. Never put a side effect that cannot be repeated — a charge, an email, a text — directly inside foreachBatch without a dedup key standing between it and the data.

```python
def upsert_batch(batch_df, batch_id):
    batch_df.createOrReplaceTempView("updates")
    spark.sql("""
        MERGE INTO gold.patient_visits AS t
        USING updates AS s
        ON t.event_id = s.event_id
        WHEN MATCHED THEN UPDATE SET *
        WHEN NOT MATCHED THEN INSERT *
    """)

query = (
    checkins.writeStream
    .foreachBatch(upsert_batch)
    .option("checkpointLocation",
            "/Volumes/main/ops/checkpoints/visits_upsert")
    .start()
)
```

Run it once or twice and the table ends up the same.

There is one more checkpoint behaviour that catches people by surprise, and it is actually the checkpoint protecting you. If you change the query — add a column, change the output mode, change the aggregation — and restart against the same checkpoint, the engine refuses. The stored state no longer matches the query, so it will not guess. That error is the checkpoint doing its job. The way through is a new checkpoint location, which means accepting a replay, or planning the change so the replay is safe. Do not delete the old checkpoint to dodge the error. That is the second wrong pattern wearing a different hat.

So the checkpoint is not plumbing. It is the contract that makes a stream restartable, and exactly-once is the contract that makes a restart safe. Give every query a checkpoint on durable storage, one per query, never shared, never deleted casually. Make the sink idempotent, and make anything inside foreachBatch idempotent too. Then the next 3 AM restart is a non-event, and the morning dashboard shows the numbers the clinic actually had.

When did your stream last restart — and would it have known where to pick up?
