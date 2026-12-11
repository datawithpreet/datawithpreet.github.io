---
layout: daily-post
title: "Stop using pandas on a cluster"
description: "Plain pandas runs on the driver alone while the cluster idles. Keep data in Spark while it is big, use mapInPandas when pandas logic is unavoidable, and pull to the driver only when the question is small."
date: 2026-12-11
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Stop using pandas on a cluster

Picture the notebook. The cluster is generous: several workers, plenty of memory on paper, a table that Spark reads without breaking a sweat.

Then one line runs, and everything dies. Not a worker. The driver.

The error says the driver ran out of memory, and the first instinct is to ask for a bigger driver. That instinct is understandable, and it is usually wrong. The real problem is not the size of the machine. It is that the code quietly stopped being distributed several lines earlier.

![diagram 57-1](/assets/img/databricks-edu-series/diagram-57-1-one-machine.svg)

Here is the mental model that matters. Plain pandas knows nothing about Spark. A pandas DataFrame lives in the memory of one Python process, on one machine.

On Databricks, that process runs on the driver. So the moment your data becomes a pandas DataFrame, every worker in the cluster becomes decoration. They are running, they are billing, and they are doing nothing.

That is the whole trap, stated plainly. The cluster did not fail you. The code never asked the cluster to help.

The most common way people fall in is a single innocent-looking call.

```python
df = spark.table("main.silver.claims")

pdf = df.toPandas()

pdf["paid_ratio"] = pdf["paid_amount"] / pdf["billed_amount"]
```

The first line is distributed. Spark reads the table across workers, and the size of the table is mostly a question of patience and partitions.

The second line is a funnel. `toPandas()` collects every row, from every worker, into the driver's memory, all at once. If the table is bigger than the driver, the notebook dies there — no matter how large the cluster is.

The third line then does arithmetic on one machine, at pandas speed, while the workers idle.

Notice what did not happen. Nothing warned you at the funnel. The code looks like ordinary data science code, because it is. It was written for a laptop, and it still behaves like it is on one.

The same trap has quieter entrances. Reading a file with `pd.read_csv` or `pd.read_parquet` inside a notebook loads it onto the driver. A `collect()` followed by building a DataFrame by hand does the same thing with extra steps.

Even a loop over `df.collect()` to score rows one by one is the same pattern wearing a disguise. The data crossed to the driver, and after that, distribution is over.

![diagram 57-2](/assets/img/databricks-edu-series/diagram-57-2-the-funnel.svg)

So what does the fix look like? Keep the data in Spark for as long as it is big, and let the workers do the arithmetic.

```python
from pyspark.sql import functions as F

df = spark.table("main.silver.claims")

result = (
    df.withColumn(
        "paid_ratio",
        F.col("paid_amount") / F.col("billed_amount"),
    )
    .groupBy("plan_type")
    .agg(F.avg("paid_ratio").alias("avg_paid_ratio"))
)
```

Nothing here collects. The division happens on the workers, partition by partition. The aggregation shuffles only what it must. The result is small because the question was small — one row per plan type.

That last point is the actual rule, and it is worth stating carefully. Pandas is not banned. Pandas is for the end of the pipeline, not the middle of it.

Once Spark has filtered, joined, and aggregated the data down to something a laptop could hold, bringing it to the driver is fine. Plotting a summary, fitting a small model on aggregated features, formatting a final table for a report — that is honest pandas work.

The test is simple. Before any `toPandas()`, ask: how many rows am I about to pull, and do I actually know? If you cannot answer, run the count or the aggregation in Spark first. "It worked last month" is not an answer; tables grow, and the driver does not.

There is a middle path for the cases where pandas logic is genuinely hard to rewrite — a scoring function, a library that only speaks pandas, a transformation that is naturally per-group.

Spark can run pandas code on the workers, partition by partition or group by group, through `mapInPandas` and `applyInPandas`. The pandas code still runs, but it runs in many places at once, on slices of the data, instead of once on the driver with all of it.

```python
import pandas as pd
from pyspark.sql.types import DoubleType

def add_ratio(pdf: pd.DataFrame) -> pd.DataFrame:
    pdf["paid_ratio"] = pdf["paid_amount"] / pdf["billed_amount"]
    return pdf

schema = df.schema.add("paid_ratio", DoubleType())
result = df.mapInPandas(add_ratio, schema=schema)
```

The discipline there is the schema: Spark needs to know the shape of what comes back. That small piece of bookkeeping is the price of keeping the work distributed.

One more version of the trap deserves a mention, because it hides inside machine learning notebooks. Training a model with a single-node library on a DataFrame you pulled to the driver has the same shape: big data, one machine, idle cluster.

Sometimes that is the right call — plenty of models train happily on aggregated or sampled data. The mistake is not choosing single-node training. The mistake is choosing it by accident, by pulling the full table first and never asking whether the features could have been built, sampled, or aggregated in Spark before the pull.

![diagram 57-3](/assets/img/databricks-edu-series/diagram-57-3-where-pandas-belongs.svg)

So here is the checklist I would tape above the notebook.

- Where does this DataFrame live right now — across workers, or on the driver?

- What is the exact line where the data crosses to the driver, and how many rows cross?

- Can the filter, join, or aggregation happen in Spark before that line?

- If pandas logic is unavoidable, can it run per partition or per group instead?

- Is the thing I am pulling small because the question is small, or just small so far?

That last question is the one that saves future you. A pull that fits today, on this month's data, becomes next quarter's driver crash. The code does not change. The table does.

And when the driver does run out of memory, resist the bigger-driver reflex for one minute. A larger driver buys headroom for the same design. Moving the work to the workers removes the ceiling.

You are already paying for the cluster. The only question is whether your code is using it.

Where is the `toPandas()` hiding in your notebook — and how many rows is it really pulling?
