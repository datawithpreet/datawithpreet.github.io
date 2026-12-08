---
layout: daily-post
title: "Auto Loader: schema inference and evolution done right"
description: "A new column in the source file should not page anyone. Auto Loader schema inference, the five evolution modes, and the _rescued_data safety net, explained simply."
date: 2026-12-08
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Auto Loader: schema inference and evolution done right

A claims feed lands JSON files in cloud storage all day. Every file is a batch of claim events, and the ingestion job is supposed to be the boring part of the pipeline: pick up new files, append them to a bronze table, move on.

Then the upstream team adds one field. A new column appears in the JSON, nobody tells the data team, and the stream stops with an error most people have never seen: UnknownFieldException.

Nothing is wrong with the data. The file is fine. The pipeline broke because the schema changed and nobody had decided, in advance, what should happen when it did.

That decision is the whole job of Auto Loader configuration. Most teams never make it on purpose. They accept the defaults, and the defaults make the decision for them at the worst possible time.

![diagram 54-1](/assets/img/databricks-edu-series/diagram-54-1-new-column.svg)

Auto Loader is Databricks' way of ingesting files incrementally. You point it at a directory, and it tracks which files it has already processed, so each run only picks up what is new. Under the hood it is a Structured Streaming source called cloudFiles.

The basic shape looks like this:

```python
df = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "/Volumes/main/bronze/claims/_schema")
    .load("/Volumes/main/landing/claims"))

(df.writeStream
    .option("checkpointLocation", "/Volumes/main/bronze/claims/_checkpoint")
    .trigger(availableNow=True)
    .toTable("main.bronze.claims"))
```

Two options in there do most of the work. The checkpoint remembers which files were processed. The schemaLocation is where Auto Loader stores the schema it inferred, and how that schema changes over time.

That second option is the one people treat as boilerplate. It is not. Setting cloudFiles.schemaLocation turns on schema inference and evolution. Without it, you are on your own.

Here is how inference works. On the first run, Auto Loader samples the data it finds — up to the first 50 GB or 1,000 files, whichever limit comes first — and builds a schema from that sample. It stores the schema in a _schemas directory under your schemaLocation, so the next run starts from the same schema instead of guessing again.

One detail catches almost everyone. For JSON, CSV, and XML, columns are inferred as strings by default. That is deliberate: it avoids a column that looks like an integer in the sample and turns out to hold text later. Parquet and Avro carry their own types, so they are read as declared.

If you want real types inferred for JSON or CSV, set cloudFiles.inferColumnTypes to true. If you only care about a few columns, use schema hints to pin those and let the rest be inferred:

```python
df = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "/Volumes/main/bronze/claims/_schema")
    .option("cloudFiles.schemaHints", "claim_id STRING, billed_amount DOUBLE, service_date DATE")
    .load("/Volumes/main/landing/claims"))
```

Hints are the middle ground I recommend most. Inference is a guess based on a sample. The columns your joins and filters depend on should not be guesses.

Now the part that broke the claims pipeline: what happens when a new column arrives.

Auto Loader calls this schema evolution, and the behavior is set by one option, cloudFiles.schemaEvolutionMode. There are five modes, and each one is a different answer to the same question.

![diagram 54-2](/assets/img/databricks-edu-series/diagram-54-2-modes.svg)

The default, when you let Auto Loader infer the schema, is addNewColumns. When a new column shows up, Auto Loader adds it to the stored schema, then stops the stream with that UnknownFieldException. On restart, the stream picks up the new schema and carries on, and the new column lands in your table.

Read that again, because it surprises people. The failure is part of the design. It is a planned stop, not a crash. Databricks recommends running these streams as jobs with retries, so the stop is followed by an automatic restart and nobody gets paged.

If your job has no retry, the planned stop looks exactly like an outage. That is what happened to the claims feed. The mode was fine. The restart policy around it was missing.

The second mode is rescue. The schema never changes and the stream never fails because of a new column. Anything unexpected goes into a special column called _rescued_data, as JSON, and the rest of the row loads normally.

Rescue is the right answer when downstream consumers depend on a fixed table shape and you would rather review new fields before they become real columns. The stream keeps running. The surprise waits for you in a column instead of in an error log.

The third mode is failOnNewColumns. The stream stops and stays stopped until someone updates the schema or removes the offending file. That sounds harsh, and sometimes harsh is correct: if a table sits under a strict contract, a surprise column should block the load until a human approves it.

The fourth mode is none, which is the default when you provide the schema yourself. New columns are ignored. No failure, no rescue, no trace. I avoid this one unless I am completely sure the new data is worthless, because silently dropping data is how you lose a field you needed six months later and cannot get back.

The fifth mode, addNewColumnsWithTypeWidening, behaves like addNewColumns and also widens types when the source drifts upward, for example an integer column that starts arriving as a long. It is newer than the others, so check your runtime version before you rely on it.

Whichever mode you pick, the _rescued_data column deserves its own paragraph, because it is the most underused safety net in ingestion.

![diagram 54-3](/assets/img/databricks-edu-series/diagram-54-3-rescued.svg)

When Auto Loader infers the schema, it adds _rescued_data for you. It catches three kinds of things: columns that are not in the schema, values whose type does not match the schema, and column names that differ only by case, like Amount versus amount. Each rescued value is stored as JSON along with the source file path, so you can trace a bad record back to the file it came from.

The important part is what does not happen. The row is not dropped. The stream does not die. One malformed field does not take down a whole file of good records.

But rescued data only helps if somebody looks at it. A _rescued_data column nobody checks is just a quieter way to lose data. Put a simple check on a schedule:

```sql
SELECT count(*) AS rescued_rows
FROM main.bronze.claims
WHERE _rescued_data IS NOT NULL
```

A quiet rescued column is the goal. A growing one is an early warning that the source changed and your schema did not keep up.

So how do you choose? Match the mode to the table, not to your mood.

For a bronze table whose job is to keep everything the source sends, use addNewColumns and give the job retries so the planned stop restarts itself. Bronze is supposed to grow with the source.

For a table with consumers who break when the shape changes, use rescue. The stream stays up, the shape stays fixed, and new fields wait in _rescued_data until you decide they deserve a column.

For a table under a real contract, use failOnNewColumns and accept the page. Blocking is the point.

And whatever you choose, write it down in the code as an explicit option. The next engineer should see a decision, not wonder which default they inherited.

The claims pipeline now runs with addNewColumns, a retry policy, and a daily check on _rescued_data. The next time the upstream team adds a field, the stream will stop once, restart itself, and the new column will simply be there in the morning. No page. No mystery.

That is the difference between schema evolution happening to you and schema evolution working for you. The new column is coming either way. The only question is whether you decided in advance what it should do.

What does your ingestion do today when a source adds a column — and did anyone actually choose that, or did a default choose it for you?
