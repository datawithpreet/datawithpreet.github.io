---
layout: daily-post
title: "Data versioning for ML reproducibility: retrain last quarter, exactly"
description: "Data versioning for ML reproducibility on Databricks: pin the Delta table version in every MLflow run, set retention deliberately, and deep-clone snapshots so last quarter's model can be retrained exactly."
date: 2026-12-23
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Data versioning for ML reproducibility: retrain last quarter, exactly

Picture a model review where someone asks a simple question.

Can you retrain the model from last quarter, exactly as it was, and show me the result?

The code is in version control. The parameters were logged. But the training table has been overwritten many times since then, late records have landed, a few bad rows were deleted, and nobody wrote down which version of the data the model actually saw.

So the team retrains on today's data and gets a different answer. Now nobody knows whether the difference came from the model, the code, or the data quietly changing underneath both.

That is the reproducibility problem in one scene. A model is not just code plus parameters. It is code plus parameters plus a specific version of the data, at a specific point in time.

![diagram 67-1](/assets/img/databricks-edu-series/diagram-67-1-same-code.svg)

Most teams version the first two and forget the third.

Git versions the code. MLflow versions the experiment: parameters, metrics, artifacts, and the model itself. But if the training table is a moving target, the run record points at a table name, not at the data the model trained on.

A table name is not a version. It is an address where different data lives every day.

This is where Delta Lake time travel earns its keep. Every write to a Delta table creates a new version in the transaction log, and you can read an older version directly.

```sql
-- What versions exist, and what changed in each one?
DESCRIBE HISTORY catalog.schema.training_features;

-- Read the table exactly as it was at version 42
SELECT *
FROM catalog.schema.training_features VERSION AS OF 42;

-- Or as it was at a point in time
SELECT *
FROM catalog.schema.training_features
  TIMESTAMP AS OF '2026-09-30 23:59:00';
```

That one capability changes the conversation. Retraining last quarter stops being archaeology and becomes a query, as long as you recorded which version to ask for.

Recording it is the discipline most teams skip. At training time, capture the data version in the MLflow run, next to the parameters.

```python
import mlflow

# The version you are about to train on. Record it, do not guess it later.
data_version = 42

train_df = (
    spark.read.format("delta")
    .option("versionAsOf", data_version)
    .table("catalog.schema.training_features")
)

with mlflow.start_run():
    mlflow.log_param("data_table", "catalog.schema.training_features")
    mlflow.log_param("data_version", data_version)
    mlflow.log_param("train_test_split", "event_date < '2026-10-01'")
    mlflow.log_param("random_seed", 17)
    # ... train, then log metrics and the model as usual
```

Now the run answers the review question by itself. This code, these parameters, this seed, this split, and version 42 of that table. Anyone can rebuild the training set and check.

![diagram 67-2](/assets/img/databricks-edu-series/diagram-67-2-three-versions.svg)

Notice how many pieces have to be pinned down before "exactly" means anything.

- The data version, meaning the Delta table version or timestamp for every input table, not just the main one.

- The split definition, because the same data with a different train-test boundary is a different experiment.

- The feature definitions, because a feature quietly redefined upstream changes the model even when the raw data never moved.

- The code version, ideally the commit the job actually ran, not the commit someone remembers merging.

- The environment, meaning library and runtime versions, because a silent upgrade can change results with no code change at all.

- The random seed, for every step that shuffles, samples, or initializes weights.

Miss any one of these and you get close, not exact. Close is fine for exploration. It is not fine when someone is asking why production behavior changed.

There is a catch, and it bites teams that discover time travel late. Old versions are not kept forever by default.

Delta tables clean up old files through VACUUM, and the default retention for deleted files is seven days. The transaction log itself is retained for thirty days by default. After cleanup, asking for an old version can fail, because the files that version pointed to are gone.

So if a model might need to be reproduced months later, retention has to be a deliberate decision, not a default nobody read.

```sql
ALTER TABLE catalog.schema.training_features
SET TBLPROPERTIES (
  'delta.deletedFileRetentionDuration' = 'interval 180 days',
  'delta.logRetentionDuration' = 'interval 180 days'
);
```

Longer retention costs storage, because old file versions stay around. That is a real trade-off, and it should be made per table. Training tables behind regulated or high-stakes models deserve long retention. Scratch tables do not.

For the most important snapshots, do not rely on retention alone. A deep clone copies the data at a version into its own table, which survives whatever happens to the source.

```sql
CREATE TABLE catalog.schema.training_features_q3_snapshot
DEEP CLONE catalog.schema.training_features VERSION AS OF 42;
```

A clone is a deliberate, named artifact: this is the data behind that model. It costs storage too, but it turns a retention setting into a guarantee.

![diagram 67-3](/assets/img/databricks-edu-series/diagram-67-3-retention.svg)

The same thinking applies to evaluation. When you compare a new model against the one in production, both should be scored on the same pinned evaluation set, at a recorded version. Otherwise you are comparing two models and two datasets at once, and the result tells you less than you think.

None of this requires exotic tooling. Delta gives you versions. MLflow gives you the run record. Git gives you the code. The missing piece in most setups is simply writing the data version into the run, every time, without exception.

Make it automatic. Have the training job read the current table version, log it, and train from that exact version rather than from whatever the table becomes mid-run. A job that logs the version it used can always explain itself later. A job that does not is asking the future to guess.

Here is the test I would apply to any ML pipeline. Pick a model from last quarter. Can you rebuild its training data, rerun its code, and land on the same result, using only what the system recorded?

If the answer involves asking around, digging through notebooks, or hoping the table has not changed much, the pipeline is not reproducible yet. It is just familiar.

What is the oldest model you could retrain exactly today, and what would break first if you tried?
