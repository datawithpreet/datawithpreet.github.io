---
layout: daily-post
title: "Distributed training: when you actually need it"
description: "Distributed training is a remedy for three specific problems — data that won't fit, a model that won't fit, or time that blocks experiments. Measure first, then add machines."
date: 2026-12-15
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Distributed training: when you actually need it

Here is a scene I have watched more than once.

A model trains fine on one machine. Then someone says the word "scale," a multi-node cluster appears, the training code gets wrapped in a distributed framework, and everything gets slower and harder to debug. The model did not change. The data did not change. Only the machinery did.

Distributed training is real, and sometimes it is the only way. But it is a remedy for specific problems, not a badge of seriousness. If you cannot name the problem it solves for your workload, you probably do not need it yet.

![diagram 60-1](/assets/img/databricks-edu-series/diagram-60-1-one-vs-many.svg)

Start with what distribution actually costs.

When training runs on several machines, those machines have to agree, constantly. Gradients get averaged across workers. Parameters get broadcast. Every step now includes network traffic and synchronization, and the slowest worker sets the pace for everyone.

That coordination is not free, and it is not simple. You inherit new failure modes: a worker dies mid-epoch, data shards are uneven, one node is slower and everyone waits. Debugging stops being "read the traceback" and becomes "figure out which of eight processes said what, and in what order."

So the question is never "can I distribute this?" The question is "what is stopping the single machine, and will more machines actually remove that stop?"

There are three honest reasons to distribute. Let us take them one at a time.

Reason one: the data does not fit, or reading it dominates.

If your training set is far larger than one machine's memory and every epoch means streaming it from storage, a single node spends its life waiting on I/O. Distributing the data across workers, each reading its own shard, can genuinely help — provided the bottleneck really is data loading and not something else.

But notice the order of operations. Before adding machines, check whether the single machine is even being fed properly. A slow data loader, a single-threaded decode step, or reading tiny files one at a time will starve any setup, distributed or not. Fix the feeding first. Sometimes the "we need a cluster" problem is a data pipeline problem wearing a costume.

Reason two: the model does not fit.

A very large model — its parameters, gradients, and optimizer state together — may exceed the memory of one accelerator. Then distribution is not an optimization. It is a requirement. Techniques that shard the model or the optimizer state across devices exist precisely for this case.

This is the deep-learning end of the pool, and it is a smaller pool than people think. Most tabular models, most gradient-boosted trees, most classical ML that runs in production healthcare and business pipelines — none of that is anywhere near this limit. If your model fits comfortably on one machine, this reason does not apply to you, no matter how impressive the cluster looks in the architecture diagram.

![diagram 60-2](/assets/img/databricks-edu-series/diagram-60-2-three-reasons.svg)

Reason three: time. One machine fits everything, but training takes too long to iterate.

This is the most common real reason, and also the most abused. Yes, if a training run takes so long that experiments stall, parallelizing can buy back iteration speed. But the speedup is never the worker count. Synchronization overhead, uneven shards, and data loading all take their cut, and for many workloads the honest gain from eight workers is far less than eight times.

There is also a cheaper question to ask first: does the run need to be that long? Fewer, better-chosen features, a smaller model that performs nearly as well, sampling for early experiments, early stopping — these often buy more iteration speed than a cluster does, at a fraction of the complexity. I have seen teams distribute a training job that a sensible sample would have made interactive.

Now the wrong pattern, because it is the one that wastes the most money.

```python
# The reflex: wrap it in distribution because the data feels big
# 8 workers, each holding a copy of a model that fits easily,
# synchronizing gradients every step for a dataset one
# machine could hold in memory.
```

Nothing about that setup is broken in an obvious way. It runs. It produces a model. It just costs more, fails in more interesting ways, and trains no faster — sometimes slower — than the single machine it replaced. The cluster becomes the project.

Here is the pattern I would rather see. Start single-node, measure where the time actually goes, and let the measurement make the decision.

```python
# Single-node first, with the bottlenecks named
# 1. How long is one epoch?
# 2. Of that, how much is data loading vs. compute?
# 3. Does the model + optimizer state fit in memory?
# 4. How many experiments do I need per day?
#
# Distribute only when a measured answer demands it:
# data won't fit / model won't fit / time blocks iteration.
```

That little checklist sounds almost too plain. But it forces the conversation onto evidence. "The data feels big" is a feeling. "One epoch is mostly data loading and the dataset is many times larger than node memory" is a reason.

One more distinction that saves people grief: distributed data processing is not distributed training.

Using Spark to clean, join, and feature-engineer data across a cluster is normal and often exactly right — that is what the platform is for. It does not follow that the training step itself must be distributed. A very common, very sane shape is: Spark prepares the features at scale, then a single well-sized machine trains the model. Teams that conflate the two end up distributing the one step that did not need it.

![diagram 60-3](/assets/img/databricks-edu-series/diagram-60-3-spark-prep-single-train.svg)

And when you do distribute training, do it with your eyes open.

Keep the single-node version working, because it is your debugging baseline and your correctness check. Watch whether workers are actually busy or mostly waiting on each other. Expect the speedup to be partial, and measure it instead of assuming it. And remember that every added worker is another machine that can fail, lag, or be misconfigured at 2 AM.

None of this is an argument against distributed training. When the data will not fit, the model will not fit, or iteration time is genuinely blocking the work, it is the right tool and Databricks gives you solid ways to run it. The argument is against reaching for it by default.

Distribution is a trade: you pay coordination, complexity, and new failure modes, and in return you get capacity or speed you could not get otherwise. Make sure you are actually receiving the thing you are paying for.

So before the next cluster gets sized up, ask the plain question first.

What exactly is stopping the single machine — and will more machines remove it, or just give it company?
