---
layout: daily-post
title: "Spark MLlib pipelines: the API most teams skip"
description: "MLlib pipelines keep preprocessing inside the model: estimators learn once, transformers apply unchanged, cross-validation refits cleanly, and scoring never refits its own stages."
date: 2026-12-13
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Spark MLlib pipelines: the API most teams skip

Here is a quiet way a model goes wrong.

Training looks fine. The notebook runs, the score looks respectable, everyone nods. Then the same model scores new data in production and the predictions drift for no obvious reason. The algorithm did not change. The data did not obviously change either.

What changed was the preprocessing. A category was encoded one way in training and a slightly different way in scoring. A scaler was refit on the new batch. A column order shifted. Nobody made a dramatic mistake. The steps just lived in different places, and places drift apart.

That is the problem Spark MLlib pipelines exist to solve, and it is why I think most teams skip the most useful part of MLlib.

![diagram 59-1](/assets/img/databricks-edu-series/diagram-59-1-the-drift.svg)

Start with the two words that explain the whole API: Transformer and Estimator.

A Transformer takes a DataFrame and returns a DataFrame with something added or changed. A tokenizer, a scaler that has already been fitted, a trained model scoring rows — all transformers. It has a `transform()` method and nothing to learn.

An Estimator has something to learn from data. A `StringIndexer` learning which categories exist, a `StandardScaler` learning means and variances, a `RandomForestClassifier` learning trees. Calling `fit()` on an estimator returns a transformer — the fitted version, frozen with what it learned.

That distinction sounds academic until you see what it buys you. The fitted transformer remembers. The indexer remembers the category mapping from training. The scaler remembers the training mean, not whatever batch shows up later.

A Pipeline is just an ordered list of stages, some estimators, some transformers. Fit the pipeline once, and every estimator in it is fitted in sequence, each on the output of the stage before it. What comes out is a PipelineModel: the whole chain, fitted, as one object.

Here is the wrong pattern first, because it is the one I see most.

```python
# Preprocessing done by hand, in two places
indexer = StringIndexer(inputCol="plan_type", outputCol="plan_idx")
indexed = indexer.fit(train_df).transform(train_df)

# ... weeks later, in the scoring job, someone refits
indexed_new = indexer.fit(new_df).transform(new_df)
```

Nothing crashes. That is what makes it dangerous. If a new category appears, or an old one disappears, the integer codes can shift. The model then reads code 2 as a different plan than it learned, and it does so silently, with full confidence.

The same shape of bug hides in scalers refit on scoring data, vocabularies rebuilt per batch, and feature columns assembled in a different order. Each step is locally reasonable. Together they mean the model is scoring a different feature space than it was trained on.

Now the pipeline version. One object, fitted once, applied everywhere.

```python
from pyspark.ml import Pipeline
from pyspark.ml.feature import StringIndexer, OneHotEncoder, VectorAssembler
from pyspark.ml.classification import RandomForestClassifier

indexer = StringIndexer(inputCol="plan_type", outputCol="plan_idx",
                        handleInvalid="keep")
encoder = OneHotEncoder(inputCols=["plan_idx"], outputCols=["plan_vec"])
assembler = VectorAssembler(
    inputCols=["plan_vec", "age", "prior_claims_12m"],
    outputCol="features")
rf = RandomForestClassifier(labelCol="churned", featuresCol="features")

pipeline = Pipeline(stages=[indexer, encoder, assembler, rf])
model = pipeline.fit(train_df)

predictions = model.transform(new_df)
```

Read what that guarantees. The indexer mapping learned on `train_df` is the mapping applied to `new_df`. The encoder columns are the training columns. The feature vector is assembled in the training order, every time, because the order is stored inside the model.

`handleInvalid="keep"` deserves a second look. It decides what happens when scoring data contains a category training never saw. The default is to error, which is honest but can take down a scoring job at 2 AM. "keep" puts unseen categories in their own bucket. Neither is universally right — but it should be a decision you made, not a surprise you meet in production.

![diagram 59-2](/assets/img/databricks-edu-series/diagram-59-2-estimator-transformer.svg)

The second thing pipelines buy you is honest evaluation, and this is where leakage sneaks in.

If you fit your indexer and scaler on the full dataset, then split into train and test, your test set has already influenced the preprocessing. The leak is usually small with a scaler. It is not small when the preprocessing learns from the label, or when target encoding is involved.

Put the preprocessing inside the pipeline, and cross-validation refits the whole chain on each training fold. The test fold is transformed by stages that never saw it. That is the only version of the score I fully trust.

```python
from pyspark.ml.tuning import CrossValidator, ParamGridBuilder
from pyspark.ml.evaluation import BinaryClassificationEvaluator

grid = ParamGridBuilder().addGrid(rf.numTrees, [50, 100]).build()
cv = CrossValidator(estimator=pipeline, estimatorParamMaps=grid,
                    evaluator=BinaryClassificationEvaluator(labelCol="churned"),
                    numFolds=3)
cv_model = cv.fit(train_df)
```

Notice `estimator=pipeline`. The thing being tuned is not just the forest. It is the entire chain, preprocessing included, refit cleanly in every fold. That one argument is the difference between a score you can defend and a score that was quietly flattered.

The third benefit is boring, which is exactly why it matters. A fitted pipeline saves and loads as one artifact.

```python
model.write().overwrite().save("/Volumes/main/ml/models/churn_v1")

from pyspark.ml import PipelineModel
loaded = PipelineModel.load("/Volumes/main/ml/models/churn_v1")
scored = loaded.transform(new_df)
```

One path, one version, the whole chain. Compare that with a folder of separately saved indexers, encoders, and a model, plus a README explaining the order they must be applied in. The README is where production incidents come from.

Now the honest limits, because MLlib is not the answer to everything.

The algorithm catalogue is narrower than scikit-learn, and it moves slower. If your data fits comfortably on one machine, a single-node library will usually be faster to iterate with and richer in options. MLlib earns its place when the data is genuinely distributed, or when the preprocessing consistency problem above is your real risk.

It also expects a feature vector. Everything must end up in one `features` column of doubles, which means categorical handling, null handling, and text featurization are your job to stage correctly. The pipeline makes that staging repeatable. It does not make it automatic.

And a pipeline is not a feature store. If the same features are computed in three different jobs, a pipeline keeps each job internally consistent but does nothing to stop the three definitions from drifting. That is a different problem, with a different tool.

![diagram 59-3](/assets/img/databricks-edu-series/diagram-59-3-one-artifact.svg)

Here is the checklist I would run before trusting a model someone hands me.

- Is preprocessing inside the pipeline, or done by hand before it?

- Was anything fitted on the full dataset before the train-test split?

- What happens on an unseen category at scoring time — error, skip, or keep?

- Is the fitted chain saved as one artifact, or as pieces someone must reassemble?

- Does the scoring job load the trained stages, or quietly refit its own?

That last question catches more real bugs than any algorithm choice. Models rarely fail because the forest needed more trees. They fail because the features arriving at scoring time are not the features the model was trained on.

A pipeline does not make your model smarter. It makes your model the same model, every time it runs. In production, that sameness is worth more than a point of AUC.

Is your preprocessing part of your model — or is it a notebook step everyone has to remember to repeat?
