---
layout: daily-post
title: "Backfills: reprocessing history without breaking the stream"
description: "Reprocessing six months through a running pipeline without duplicates or corrupted state: leave the checkpoint alone, read bronze as a bounded batch, and write idempotently."
date: 2026-12-09
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Backfills: reprocessing history without breaking the stream

The logic was wrong for six months. Not broken enough to page anyone. Just wrong — a status mapping that quietly put a slice of claims in the wrong bucket.

Now the fix is ready, and someone asks the question that makes every data engineer pause: can we reprocess the last six months through the pipeline?

The pipeline is a running stream. It has a checkpoint, state, and a target table that downstream reports already read. A backfill done carelessly gives you duplicates, corrupted state, or a table nobody trusts. Done properly, it is boring.

That difference is almost never about compute. It is about deciding, in advance, what reprocessing means.

![diagram 55-1](/assets/img/databricks-edu-series/diagram-55-1-wrong-way.svg)

Start with the wrong way, because it is the tempting one. Delete the checkpoint and restart the stream.

The checkpoint is the stream's memory. It records which source data each batch read, which batches committed, and — for stateful operations — the accumulated state. Delete it and the stream starts over from the beginning of the source.

On an append-only sink, starting over means writing everything again. Six months of history lands on top of six months of history. Row counts double, and every downstream aggregate is wrong in a way that looks like growth.

Deleting the checkpoint also throws away state. If your stream keeps windowed aggregates or deduplication keys, that state is gone, and the rebuilt state only knows what the replay shows it. Sometimes that is what you want. It should never be a surprise.

So the first rule is simple: the production checkpoint is not your backfill tool. Leave it alone.

The second rule is to separate two jobs that people keep merging. The live stream keeps processing new data. The backfill repairs history. They can run side by side, but they should not share a checkpoint, and ideally they should not write blindly into the same place at the same time.

Think of the backfill as a batch job with a date range, not as a stream with amnesia.

```python
backfill = (
    spark.read.table("main.bronze.claims")
    .filter("service_date >= '2026-06-01' AND service_date < '2026-12-01'")
)

corrected = apply_fixed_logic(backfill)
```

Reading the bronze table as a batch is the key move. Bronze holds what the source actually sent. Reprocessing from bronze means the fixed logic sees the same inputs the original logic saw, and the date filter says exactly which slice of history you are repairing.

That explicit range matters more than it looks. "Reprocess everything" is not a plan. A bounded range can be checked, compared, and — if something goes wrong — repaired again. An unbounded replay cannot.

Now the question that decides whether the backfill is safe: how does the corrected data land in the target?

![diagram 55-2](/assets/img/databricks-edu-series/diagram-55-2-idempotent.svg)

The safe answer is an idempotent write. Running the backfill twice produces the same table as running it once. If a job fails halfway and you rerun it, nothing doubles.

There are two common shapes. The first is a MERGE on the business key: update rows that exist, insert rows that do not.

```python
from delta.tables import DeltaTable

target = DeltaTable.forName(spark, "main.silver.claims")

(target.alias("t")
    .merge(corrected.alias("s"), "t.claim_id = s.claim_id")
    .whenMatchedUpdateAll()
    .whenNotMatchedInsertAll()
    .execute())
```

MERGE fits when each row has a stable key and the correction changes values on existing rows. One warning from experience with this pattern: deduplicate the source first. If the corrected data holds two rows for one claim_id, the MERGE fails outright, because it cannot tell which one should win.

The second shape is replacing a partition or a date slice wholesale. If the table is organised by date, delete the affected range and write the corrected range in its place, as one operation.

```python
(corrected.write
    .format("delta")
    .mode("overwrite")
    .option("replaceWhere", "service_date >= '2026-06-01' AND service_date < '2026-12-01'")
    .saveAsTable("main.silver.claims"))
```

The replaceWhere option is what makes this safe. The overwrite touches only the rows matching the predicate. Everything outside the backfill range is left exactly as it was, and rerunning the same job replaces the same slice with the same result.

Pick MERGE when corrections are scattered across keys. Pick replaceWhere when the repair is a clean slice of time. Either way, an append is the wrong tool. Append has no memory of what it already wrote, and a backfill is precisely the situation where that memory matters.

What about the stream itself? While the backfill repairs June through November, new claims keep arriving, and the live stream keeps writing them. That is fine, as long as the two writers do not fight over the same rows.

The date range is your fence. The backfill owns the historical slice. The stream owns everything after it. If late-arriving data can still land inside the backfill range, decide who wins before you start, not after the numbers move.

Stateful streams need one more thought. If the live stream maintains aggregates or deduplication state, a batch backfill into the target table does not fix that state. The table is corrected, but the stream's memory still reflects the old logic.

Sometimes that is acceptable — the state ages out through the watermark, and the corrected table is what reports read. Sometimes it is not, and then the honest option is a controlled replay: a new checkpoint, an explicit starting position in the source, and idempotent writes, so overlapping data cannot duplicate.

Notice what that replay does not do. It does not delete the production checkpoint in place. It builds the new one alongside, and you cut over when the replay has caught up and the numbers check out. If the replay goes wrong, the original stream is still there.

![diagram 55-3](/assets/img/databricks-edu-series/diagram-55-3-checklist.svg)

Before any of this runs, write the checks down. Row counts per month before and after. The count of rows whose status bucket actually changed. A spot check on keys you know were wrong.

Delta time travel makes the before picture easy to keep. Note the table version before the backfill, and you can query that version afterwards to prove exactly what changed.

```sql
SELECT count(*) AS rows_before
FROM main.silver.claims VERSION AS OF 412
WHERE service_date >= '2026-06-01' AND service_date < '2026-12-01'
```

That comparison is not paperwork. It is how you answer the first question anyone will ask when a dashboard moves: what changed, and was it supposed to?

So the backfill recipe, in order:

- Leave the production checkpoint alone.

- Read history from bronze as a bounded batch, with an explicit date range.

- Write idempotently — MERGE on the key, or replaceWhere on the slice. Never append.

- Fence the backfill range away from what the live stream is writing.

- Decide what happens to stream state, and replay under a new checkpoint if state must be rebuilt.

- Record the table version first, and compare counts before and after.

The claims backfill, done this way, is an afternoon of careful work instead of a week of incident calls. The stream never stopped. History got repaired. And when someone asked why last quarter's numbers moved, there was a version number and a count to point at.

A backfill is not a restart. It is a repair, with a boundary, a key, and a receipt.

If your pipeline needed six months reprocessed tomorrow, could you do it without touching the checkpoint — and could you prove exactly which rows changed?
