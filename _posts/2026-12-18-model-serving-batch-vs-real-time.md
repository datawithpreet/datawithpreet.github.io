---
layout: daily-post
title: "Model serving: batch vs. real-time, and picking the boring one first"
description: "Batch scoring vs real-time model serving on Databricks: start from when the consumer needs the prediction, price the waiting, and pick the boring path first."
date: 2026-12-18
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Model serving: batch vs. real-time, and picking the boring one first

Picture a model that works.

It trained cleanly. The metrics look good. Someone asks the obvious next question: how do we use it?

Then the room goes quiet, because "use it" hides two completely different systems. One scores a whole table on a schedule. The other answers one request while a person or an application waits.

Teams pick the second one because it sounds modern. Real-time. An endpoint. An API. Then they spend weeks on latency, scaling, authentication, and feature lookups for predictions nobody needed until tomorrow morning's report.

That is the trap. Model serving is not one decision. It is a timing decision, and getting it wrong costs you either money or freshness.

![diagram 63-1](/assets/img/databricks-edu-series/diagram-63-1-two-jobs.svg)

Start with the only question that matters.

When does the consumer need the prediction, and what happens if it is an hour old?

If the answer is "a dashboard refreshes in the morning" or "a team works a list during the day," you need batch scoring. If the answer is "a transaction is waiting and we must decide now," you need real-time serving. Everything else follows from that.

Batch scoring is the boring path, and boring is a compliment here.

You take a table of features, apply the model to every row, and write predictions into another table. A scheduled job does it. Downstream dashboards, reports, and workflows read the result like any other Delta table.

On Databricks, one common way is to load the registered model as a Spark UDF and score in bulk.

```python
import mlflow
from pyspark.sql.functions import struct

model_uri = "models:/main.ml.churn_model@champion"
predict = mlflow.pyfunc.spark_udf(spark, model_uri, result_type="double")

scored = (
    spark.table("main.silver.member_features")
    .withColumn("churn_score", predict(struct(*feature_columns)))
)

scored.write.mode("overwrite").saveAsTable("main.gold.churn_scores")
```

Read what that buys you. The compute runs while the job runs, then it stops. Failures look like pipeline failures, which your team already knows how to retry and alert on. Predictions land in a table you can inspect, join, audit, and re-run.

If the model version was wrong, you fix it and score again. Yesterday's predictions are still sitting there for comparison. That is a very forgiving system.

![diagram 63-2](/assets/img/databricks-edu-series/diagram-63-2-batch-vs-realtime.svg)

Real-time serving is a different animal.

A Model Serving endpoint hosts a registered model behind a REST API. An application sends one request, or a small batch, and waits for the answer before it can proceed.

```python
import requests

response = requests.post(
    f"{workspace_url}/serving-endpoints/churn-model/invocations",
    headers={"Authorization": f"Bearer {token}"},
    json={"dataframe_records": [{"tenure_days": 412, "visits_90d": 3}]},
    timeout=10,
)
score = response.json()["predictions"][0]
```

That path earns its keep when the decision truly cannot wait. Fraud checks during a transaction. A recommendation while a page loads. A risk score inside a workflow that blocks on the answer.

But notice what you just signed up for. An endpoint that must be available when traffic arrives. Latency you have to measure and defend. Authentication for every caller. Feature values that must be fetched or supplied at request time, in the exact shape the model expects.

None of that is bad. All of it is work. You should only pay for it when stale predictions actually break the product.

Here is the wrong pattern, and it is usually a requirements problem wearing an architecture costume.

Someone says "real-time" because the word sounds better in a review. Nobody asks who consumes the score, or how old it can be. The team builds an endpoint, wires an application to call it, and discovers the application reads the result once a day anyway.

The fix is not a better endpoint. The fix is one honest question at the start: what decision changes if this prediction arrives tomorrow instead of now?

If nothing changes, score in batch. You will ship sooner, spend less, and debug with tools you already trust.

A few practical rules help teams choose well.

- Start from the consumer, not the model. A morning report, a daily work list, and a campaign file are batch consumers, even if the model feels fancy.

- Treat freshness as a requirement with a number attached. "Fresh" is not a requirement. "No older than one hour" is, and it might still be batch.

- Remember features are half the serving problem. Batch scoring reads features from tables you already built. Real-time serving needs those same features available at request time, which is where training-serving skew creeps in.

- Price the waiting, not just the scoring. Batch compute stops when the job ends. An endpoint is paying for readiness, even with scale-to-zero softening the bill.

- Keep one model, two doors. The same registered model in Unity Catalog can be scored in batch today and served behind an endpoint later. Choosing batch first does not lock you out of real-time.

![diagram 63-3](/assets/img/databricks-edu-series/diagram-63-3-decision.svg)

There is also a middle ground people forget.

Streaming scoring sits between the two. Events arrive continuously, a streaming pipeline scores them as they land, and results appear within seconds or minutes without an application calling an API per event.

It is the right answer for some systems. It is also the most moving parts of the three, so it should win on requirements, not on enthusiasm.

And whichever path you pick, log what you served. Batch predictions in a table are naturally auditable. For endpoints, inference tables capture requests and responses so you can investigate later instead of guessing.

The honest summary is simple. Batch is the default. Real-time is the exception you justify.

Not because real-time is worse. Because most business decisions run on schedules, lists, and reports, and those consumers cannot tell the difference between a prediction computed at midnight and one computed on demand. They can tell the difference in your bill and your on-call load.

So before your team builds its next endpoint, ask the plain question.

Who is waiting on this prediction, and what actually breaks if it arrives in the next scheduled run instead?
