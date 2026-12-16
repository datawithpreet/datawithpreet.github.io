---
layout: daily-post
title: "Feature stores and Feature Views: one definition for training and serving"
description: "Training-serving skew happens when a feature is defined twice and the two versions drift. A feature store in Unity Catalog defines it once, with point-in-time lookups for training and the same definition for serving."
date: 2026-12-16
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Feature stores and Feature Views: one definition for training and serving

Here is a failure that does not throw an error.

A model looks strong in offline evaluation. It goes live, and the predictions quietly get worse. Nothing crashed. The endpoint is up. The input data is arriving. The problem is that the model is no longer seeing the same features it was trained on.

That gap has a name: training-serving skew.

It usually starts innocently. Someone defines a feature in a training notebook — say, a member's claim count over the last 90 days. Months later, someone else rebuilds the same feature for scoring, in a different pipeline, with a slightly different window, a slightly different filter, or a slightly different handling of nulls.

Both versions look reasonable. Neither one is obviously wrong. But they are not the same feature, and the model cannot tell you that. It just scores whatever numbers it is handed.

![diagram 61-1](/assets/img/databricks-edu-series/diagram-61-1-two-definitions.svg)

A feature store exists to remove that second definition.

The idea is plain. Define a feature once, in one governed place. Training reads it from there. Serving reads it from there. When the definition changes, it changes in one place, and both sides move together.

On Databricks, this lives in Unity Catalog as feature engineering. A feature table is a Delta table with a declared primary key, and often a timestamp key as well. It sits under the same catalog, schema, permissions, and lineage as the rest of your data, instead of living as a private table someone's notebook depends on.

Feature Views are the newer way to declare features on top of source data — you describe the source and the computation, and the platform materializes and serves the result. The authoring style differs. The point is identical: one definition, reused everywhere.

So what does that actually buy you? Three things, and only the first one gets talked about.

First, consistency. The training pipeline and the scoring pipeline stop being two implementations that must be kept in sync by discipline. Discipline is exactly what fails at 2 AM, six months later, when a different person edits one side.

Second, point-in-time correctness. This one matters more than most teams realize.

When you build training data, each label belongs to a moment in time. The features for that row must be the values as they stood at that moment — not today's values, and not values that only became true later. If you join in the latest feature value, you leak the future into training. Offline metrics look great, because the model effectively peeked. Production then disappoints, because in production the future is not available.

![diagram 61-2](/assets/img/databricks-edu-series/diagram-61-2-point-in-time.svg)

That is why feature tables carry timestamp keys, and why you describe the join instead of hand-writing it.

Here is the wrong pattern. It is also the most common one.

```python
# The hand-rolled join: latest value wins
training = labels.join(
    features, on="member_id", how="left"
)
# Every historical label now carries TODAY's feature values.
# The model learns from information it could never have had.
```

Nothing about that code looks dangerous. It runs fast. It produces a clean training set. It is also quietly wrong, and the wrongness shows up exactly where it hurts: a model that validated beautifully and performs ordinarily.

Here is the pattern I would rather see. You declare the lookup, including the timestamp, and let the feature store do the as-of join.

```python
from databricks.feature_engineering import (
    FeatureEngineeringClient, FeatureLookup
)

fe = FeatureEngineeringClient()

training_set = fe.create_training_set(
    df=labels_df,
    feature_lookups=[
        FeatureLookup(
            table_name="main.features.member_claims",
            lookup_key="member_id",
            timestamp_lookup_key="event_time",
            feature_names=["claims_90d", "days_since_last_claim"],
        )
    ],
    label="churned",
)

training_df = training_set.load_df()
```

Read that code for what it is really saying. For each label row, find this member's feature values as of the event time. Not after. Not the latest. As of.

That one phrase, timestamp_lookup_key, is doing work that hand-written joins get wrong all the time. It is the difference between training on history and training on a leak.

Third, lineage and reuse. When a model is logged together with its training set, the platform records which features it was trained on. Scoring can then look those same features up instead of trusting the caller to supply them correctly.

That changes the serving conversation. Instead of every caller reimplementing feature logic before calling the model, the model carries its feature requirements with it. For batch scoring, the same lookups run against current values. For low-latency serving, feature tables can be published to an online feature store, so an endpoint can fetch values by key at request time.

![diagram 61-3](/assets/img/databricks-edu-series/diagram-61-3-one-definition.svg)

Now the honest limits, because a feature store is not magic.

It does not fix a bad feature. If the definition itself is wrong — wrong window, wrong population, wrong business meaning — the store will faithfully serve the wrong thing to everyone, consistently. Consistency is not correctness.

It does not fix stale data. If the pipeline that refreshes a feature table breaks, training and serving will agree perfectly on old values. You still need freshness checks and alerts on the pipelines feeding the store.

And it is not free. There is a table to maintain, a refresh schedule to own, and a definition someone has to govern. For a one-off experiment that will never be served, that overhead buys nothing. The store earns its keep when a feature is reused, served, or important enough that two definitions would be a real risk.

A few habits make it work in practice.

- Name features for what they mean, including the window. "claims_90d" survives. "claim_count_v2_final" does not.

- Treat a feature definition change like a model change. It changes what the model sees, so it deserves the same review.

- Keep the timestamp honest. The timestamp key should be when the value became true, not when the pipeline happened to run.

- Check freshness where the feature is consumed, not only where it is produced.

None of this is glamorous. That is rather the point. Most production ML failures I worry about are not exotic algorithm problems. They are plumbing problems: two definitions drifting apart, a join that leaks the future, a caller computing features slightly differently from training.

A feature store does not make your model smarter. It makes the numbers your model sees mean the same thing in training and in production. That sounds small until you have debugged the alternative.

So look at your most important model and ask the plain question.

How many places is each of its features defined — and if the answer is more than one, which one is the model actually seeing tonight?
