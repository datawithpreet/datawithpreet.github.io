---
layout: daily-post
title: "foreachBatch: the escape hatch"
description: "Spark ships a short list of sinks. When your destination is not on it, foreachBatch hands each micro-batch to your function — and idempotent writes are what keep replays safe."
date: 2026-12-07
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

foreachBatch: the escape hatch

A care-coordination team streams patient discharge events into Databricks. Every discharge needs to land in two places: the Delta lakehouse where the analytics team works, and the Postgres database that powers the care-coordination app the nurses actually look at.

The Delta half was easy. Structured Streaming has a Delta sink built in, so the stream wrote straight to a table and the analysts were happy.

The Postgres half was not easy. There is no built-in Postgres sink in Spark. There is no built-in MySQL sink, no Snowflake sink, no MongoDB sink, and no "call this API" sink.

The team had a stream that worked and a destination the stream could not reach.

![diagram 53-1](/assets/img/databricks-edu-series/diagram-53-1-sinks.svg)

This is the exact situation foreachBatch exists for.

Spark ships a short list of sinks: Delta, Parquet, Kafka, the console, and a few others. The moment your destination is not on that list, the streaming API runs out of answers. foreachBatch is the point where Spark stops pretending it knows how to write your data and hands the job to you instead.

Here is the deal it offers. Every micro-batch, Spark calls your function with two things: the batch as an ordinary DataFrame, and a batch id. Inside that function you are back in the batch world, with the full batch API at your disposal.

```python
def write_batch(batch_df, epoch_id):
    (batch_df.write
        .format("jdbc")
        .option("url", "jdbc:postgresql://db:5432/care")
        .option("dbtable", "discharges")
        .option("user", "stream_writer")
        .option("password", "...")
        .mode("append")
        .save())

events = spark.readStream.format("delta").table("care.discharge_events")

(events.writeStream
    .foreachBatch(write_batch)
    .option("checkpointLocation", "/checkpoints/discharges")
    .start())
```

That is the whole pattern. The stream handles triggering, ordering, and replaying batches. Your function handles the one thing the stream cannot: talking to a sink Spark does not know about.

Before the fix, the team tried the obvious alternative first, and it is worth seeing because it is the trap most people walk into.

Spark has a per-row version called foreach. It hands your code one row at a time, and the team wrote a writer that opened a connection and committed once per row:

```python
class PostgresWriter(ForeachWriter):
    def open(self, partition_id, epoch_id):
        self.conn = psycopg2.connect(...)
        return True

    def process(self, row):
        cursor = self.conn.cursor()
        cursor.execute(
            "INSERT INTO discharges VALUES (%s, %s, %s)",
            (row.patient_id, row.event_time, row.unit))
        self.conn.commit()

    def close(self, error):
        self.conn.close()
```

It worked on a test stream of a hundred rows. In production it crawled. A commit per row means a round trip per row, and a stream that produces thousands of rows a minute turns into thousands of tiny transactions a minute.

foreach is for the rare case where each row genuinely needs its own handling. For everything else, foreachBatch wins by doing the same work in bulk: one JDBC write for the whole batch instead of one per row.

The Postgres write worked. Then the driver crashed mid-batch, and the team learned the second lesson of foreachBatch — the one that matters more than the first.

![diagram 53-2](/assets/img/databricks-edu-series/diagram-53-2-replay.svg)

A batch is only checkpointed after your function returns. If the function throws, or the driver dies halfway through, the query stops — and when it restarts from the checkpoint, Spark replays the same batch, with the same rows and the same batch id.

That replay is a promise and a problem. The promise is that no data is lost. The problem is that a plain append write runs twice, and the Postgres table ends up with every discharge from that batch twice.

The fix is to make the write idempotent: running it twice must produce the same end state as running it once. There are two ways to get there.

The first is to upsert on a business key instead of appending blindly. For Delta, that is a MERGE inside the function, and it is the most common foreachBatch pattern in production:

```python
from delta.tables import DeltaTable

def upsert_batch(batch_df, epoch_id):
    target = DeltaTable.forName(spark, "care.discharges")
    (target.alias("t")
        .merge(batch_df.alias("s"),
               "t.discharge_id = s.discharge_id")
        .whenMatchedUpdateAll()
        .whenNotMatchedInsertAll()
        .execute())
```

A replayed batch merges the same rows against the same keys and lands in the same place. Duplicates become impossible by construction.

The second way is for sinks that only support append. Carry the batch id into the sink as a column, and make it part of the key:

```python
from pyspark.sql import functions as F

def write_batch(batch_df, epoch_id):
    batch_with_id = batch_df.withColumn("batch_id", F.lit(epoch_id))
    (batch_with_id.write
        .format("jdbc")
        .option("url", "jdbc:postgresql://db:5432/care")
        .option("dbtable", "discharges")
        .mode("append")
        .save())
```

Now a replayed batch writes rows the sink can recognise as already seen, and the downstream dedupe — or a unique constraint on the batch id — makes the second write a no-op. The batch id is monotonically increasing and unique per batch, which is exactly what an idempotency key needs to be.

This is also why the function receives the batch id at all. It is not decoration. It is the tool Spark gives you to survive replays.

Once the team had the idempotent write, they realised the hatch opens onto more than one destination. A single function can write to Delta and Postgres in the same batch, score the batch with a model before writing it, skip empty batches, or route rows to different tables by value. Anything the batch API can do, the function can do — because inside the function, the batch is just a DataFrame.

![diagram 53-3](/assets/img/databricks-edu-series/diagram-53-3-checklist.svg)

A few rules keep the escape hatch from becoming a new way to break the stream.

The function runs on the driver. That is where your code executes, so never collect the batch onto it. A batch that fits comfortably across the executors will kill the driver if you pull it all into one machine. Keep the work distributed and let the DataFrame do the writing.

Your function is on the stream's critical path. A slow function blocks the next micro-batch, so the stream's latency becomes your function's latency. If the Postgres write takes forty seconds, the stream runs forty seconds behind, no matter how fast Spark itself is.

The checkpoint only moves after your function returns. That is what makes replays safe, and it is also what makes a function that hangs so dangerous: nothing downstream advances until it finishes or fails.

foreachBatch only works with micro-batch triggers. Continuous processing does not support it, so if you need the hatch, you are in the micro-batch world — which is where almost every production stream lives anyway.

And the output mode still matters, just differently. It decides which rows your function receives each batch: append hands you only the new rows, update hands you the changed rows, complete hands you the whole result table. But what happens to those rows afterwards is entirely your code's decision. Spark delivers the batch; you decide what it means.

The team's stream now writes to both destinations from one function. The Delta table feeds the analytics team, Postgres feeds the nurses' app, and a driver crash in the middle of the night replays a batch that lands exactly once in both places.

That is what an escape hatch is for. Not a way around the streaming model, but a door in it — for the one destination, or the one operation, that the built-in sinks cannot express.

What sink have you been told "isn't supported" — and is it really unsupported, or just one function away?

