---
layout: daily-post
title: "GPU clusters: when they're worth the money, and when they're a bonfire"
description: "GPU clusters on Databricks: worth it when matrix math is the bottleneck and the data keeps the device fed, a bonfire when CPU code and idle time do the waiting."
date: 2026-12-19
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

GPU clusters: when they're worth the money, and when they're a bonfire

Picture a team that wants faster training.

The model takes too long on a normal cluster. Someone says the obvious thing: get GPUs. A GPU cluster starts, the job runs, and the bill arrives looking like a phone number.

Then someone looks closer. The GPU spent most of the run waiting. Waiting for data to load. Waiting for Python code that never touched the GPU at all. Waiting for a preprocessing step that ran on the CPU while the expensive hardware sat idle.

That is the GPU trap. A GPU is not a faster computer. It is a specialist. Pay a specialist to do general work and you get general speed at specialist prices.

![diagram 64-1](/assets/img/databricks-edu-series/diagram-64-1-specialist.svg)

Start with what a GPU actually is.

A CPU has a small number of powerful cores that handle varied, branching logic well. A GPU has thousands of simpler cores that do the same arithmetic on many values at once.

That shape is perfect for matrix multiplication, which is most of deep learning. It is useless for code that reads files, parses JSON, joins tables, or runs a scikit-learn model that was written for a CPU.

So the first question is never "do we want speed?" Everyone wants speed.

The first question is: what is the bottleneck, and is that bottleneck matrix math?

If training is dominated by large neural network layers, a GPU can change the job completely. If the job is dominated by data loading, feature engineering, or a tree model, a GPU changes mostly the invoice.

Here is the wrong pattern.

```python
# Running on a GPU cluster, using none of it
import pandas as pd
from sklearn.ensemble import RandomForestClassifier

df = pd.read_parquet("/Volumes/main/silver/features/train.parquet")
model = RandomForestClassifier()
model.fit(df.drop(columns=["label"]), df["label"])
```

Nothing in that code talks to a GPU. Pandas runs on the driver CPU. Scikit-learn runs on the CPU. The GPU could be unplugged and the job would not notice.

The fix is not always "add GPU code." Often the fix is admitting the workload is a CPU workload and running it on CPU compute that costs far less.

When the workload truly is deep learning, the pattern looks different. The framework has to place the model and the data on the GPU, and the data pipeline has to feed it fast enough to keep it busy.

```python
import torch

device = "cuda" if torch.cuda.is_available() else "cpu"
model = MyNetwork().to(device)

for features, labels in train_loader:
    features, labels = features.to(device), labels.to(device)
    loss = loss_fn(model(features), labels)
    loss.backward()
    optimizer.step()
    optimizer.zero_grad()
```

Notice the details that decide whether this was money well spent. The model is on the device. Every batch moves to the device. The batches are large enough that the GPU does real work between transfers.

Small batches are a quiet killer. Move a tiny batch to the GPU, do a tiny calculation, move the result back, repeat. The transfer overhead eats the advantage, and a CPU would have been fine.

![diagram 64-2](/assets/img/databricks-edu-series/diagram-64-2-bottleneck.svg)

There is a second trap, and it is about utilization.

A GPU cluster that runs a job for an hour and then sits idle while someone reads results is not an hour of GPU cost. It is an hour plus however long nobody remembered to terminate it.

GPUs make idle time expensive in a way CPU clusters only hint at. Auto-termination is not housekeeping on a GPU cluster. It is the difference between a training run and a bonfire.

The same logic applies to sizing. One GPU that is kept busy beats four GPUs that each wait on the others. Multi-GPU training adds communication between devices, and if the model or batch size cannot use that parallelism, you have bought coordination overhead.

A few practical rules help teams decide well.

- Name the bottleneck before renting hardware. If you cannot point at the matrix math that dominates runtime, you are guessing, and GPU guesses are expensive.

- Check that your framework actually uses the GPU. PyTorch and TensorFlow can. Plain pandas, most scikit-learn, and Spark SQL cannot, no matter what cluster they sit on.

- Watch utilization, not just runtime. A fast job with low GPU utilization usually means data loading or CPU code is the real limit, and fixing that is cheaper than bigger hardware.

- Feed the GPU properly. Larger batches, enough data-loading workers, and data in a format that loads fast matter as much as the GPU model you picked.

- Use job compute with auto-termination. Training runs should start, train, save the model, and die. Interactive GPU clusters left running for convenience are where budgets go to be surprised.

- Try one GPU first. Scale to many only when a single device is saturated and the training code is built for distributed work.

![diagram 64-3](/assets/img/databricks-edu-series/diagram-64-3-decision.svg)

Embeddings deserve a special mention, because they are the case people underestimate.

Generating embeddings for a large document collection is matrix math over and over. That is exactly what GPUs are built for. The same is true for fine-tuning a language model or training a vision model on real image data.

Contrast that with a gradient boosting model on tabular data. Those models are excellent, and libraries like XGBoost and LightGBM have GPU options. But many tabular jobs finish quickly on CPUs, and the honest comparison is total cost to a trained model, not raw speed on a benchmark.

Speed you do not need is not a saving. A job that finishes overnight on cheap compute has no business on a GPU just because finishing sooner feels better in a demo.

The honest summary is simple. GPUs are worth the money when matrix math is the bottleneck, the framework uses the device, the data pipeline keeps it fed, and the cluster dies when the job ends.

Miss any one of those and you are renting a specialist to watch other people work.

So before your team requests its next GPU cluster, ask the plain question.

What exactly will the GPU be doing every minute we are paying for it, and what will it be waiting on?
