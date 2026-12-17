---
layout: daily-post
title: "MLflow tracking done right: which model was the good one?"
description: "MLflow tracking turns finding the good model from notebook archaeology into a query: parameters, metrics, artifacts, and tags recorded with every run, plus the habits that make it useful."
date: 2026-12-17
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

MLflow tracking done right: which model was the good one?

Here is a question that sounds easy and often is not.

Which model was the good one?

Not the one in production. The one from last month that scored better. The one someone showed in a review, everyone nodded at, and then nobody promoted because the data was not ready. Now the data is ready, and the team wants that exact model back.

So someone opens the notebook folder. There are copies. Names like final, final_v2, and experiment_new. A metric is written in a comment. Another metric is in a screenshot in a chat thread. The parameters that produced the good run are in someone's memory, which is to say they are gone.

Nothing crashed. The model was never lost, exactly. It was just never recorded in a way anyone can find again.

That is the problem MLflow tracking solves. Not training. Not serving. Memory.

![diagram 62-1](/assets/img/databricks-edu-series/diagram-62-1-archaeology.svg)

The idea is plain. Every training run is an experiment run, and a run should carry its own evidence with it.

What parameters went in. What metrics came out. What code and data produced it. What the model artifact is. When it ran, and who ran it.

MLflow gives you four building blocks for that, and people mix them up constantly, so let us separate them.

An experiment is the container. One experiment per model or per problem, not one per person and not one giant shared bucket for the whole team.

A run is one attempt inside that experiment. Change a parameter, train again, that is a new run. Runs are cheap. Losing track of them is expensive.

Parameters are the inputs you chose: learning rate, tree depth, the feature window, the train and test split logic. Metrics are the outputs you measured: accuracy, AUC, RMSE, whatever fits the problem. Artifacts are the files: the model itself, a confusion matrix, a feature importance plot, the exact requirements.

And tags are the labels you will wish you had later. Data version. Purpose of the run. Whether it was a baseline or a candidate.

![diagram 62-2](/assets/img/databricks-edu-series/diagram-62-2-anatomy.svg)

Here is the wrong pattern. I have seen versions of it everywhere, including in notebooks that were otherwise very good.

```python
model = train_model(X_train, y_train)

print("AUC:", auc_score)
# TODO: write down params somewhere
# best so far!! (depth 6? or was it 8?)
```

That print statement feels like tracking. It is not. It lives in cell output, which gets cleared. It has no parameters beside it, no data version, no model file tied to it. Six weeks later it answers nothing.

Here is the same run, tracked properly.

```python
import mlflow
import mlflow.sklearn

mlflow.set_experiment("/Shared/churn-model")

with mlflow.start_run(run_name="depth-6-baseline"):
    mlflow.log_params({
        "max_depth": 6,
        "learning_rate": 0.05,
        "feature_window_days": 90,
        "train_table": "main.silver.member_features",
    })
    mlflow.set_tags({
        "purpose": "baseline",
        "data_snapshot": "2026-12-01",
    })

    model = train_model(X_train, y_train)

    mlflow.log_metric("auc", auc_score)
    mlflow.log_metric("pr_auc", pr_auc_score)
    mlflow.sklearn.log_model(model, name="model")
```

Read that for what it really is. Not extra ceremony. A receipt.

The run now answers the questions people actually ask later. What settings produced this score? Which data snapshot was it trained on? Where is the model file? Was this a serious candidate or a quick baseline someone ran on a Friday?

On Databricks, this is built in. The tracking server is managed for you, runs sit next to your workspace, and autologging can capture parameters, metrics, and the model for common libraries with very little code.

Autologging is a good start and a bad finish. It records what the library knows. It does not know your feature window, your data snapshot, or why you ran the experiment. Log those yourself. The three lines you add today are the three questions nobody has to guess at later.

A few habits separate tracking that helps from tracking that is just clutter.

- Name runs for the idea, not the date. "depth-6-baseline" survives. "run-14" tells you nothing.

- Log the data, not just the model. A table name and a snapshot date or version. A metric without its data is a number without a denominator.

- Log more than one metric, and log the one the business cares about. The model with the best AUC is not always the model you should ship.

- Tag the purpose. Baseline, candidate, ablation, throwaway. Future you is filtering a list of two hundred runs and needs that filter to exist.

- Keep one experiment per problem. When every model lives in one experiment, comparison becomes archaeology again, just with a nicer interface.

![diagram 62-3](/assets/img/databricks-edu-series/diagram-62-3-query.svg)

That last point is the payoff. When runs are tracked properly, finding the good model stops being a search through notebooks and becomes a query.

You sort runs by the metric that matters. You filter by tag. You compare two runs side by side and see exactly which parameter changed and what it did to the score. Then you take that run's model artifact and register it, with its history attached, instead of retraining and hoping you land in the same place.

That is also where tracking meets governance. A registered model in Unity Catalog that points back to a tracked run carries its lineage with it: parameters, metrics, data, code. When someone asks why this model is in production, the answer is a record, not a recollection.

Now the honest limits.

MLflow tracking does not make a bad experiment good. If your train and test split leaks, tracking will faithfully record a beautiful, wrong metric, forever, with excellent metadata.

It does not replace version control. Log the git commit or notebook version if you can, but keep code in git. Tracking records that a run happened; it is not where your code should live.

And it does not help if nobody logs the run that mattered. The discipline is the product. The tool just makes the discipline cheap enough that there is no excuse left.

I think of it this way. Training a model is an experiment. An experiment nobody recorded is just an opinion with a score attached.

So look at the best model your team produced this quarter and ask the plain question.

Could you find that exact run, its parameters, its data, and its model file in five minutes — or would you be digging through notebooks hoping someone wrote it down?
