---
layout: daily-post
title: "Medallion architecture, honestly: what bronze, silver, and gold are actually for"
description: "Six months after the architecture slide, the team has four hundred tables and three different answers to the same question. Each medallion layer answers one question — and a layer that stops answering it is clutter."
date: 2026-11-29
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Medallion architecture, honestly: what bronze, silver, and gold are actually for

Picture this. A team finishes its first lakehouse project and proudly shows the architecture slide. Three neat layers: bronze, silver, gold. Raw data lands in bronze, gets cleaned into silver, and becomes business-ready gold. Everyone nods. It looks finished.

Six months later, the same team has four hundred tables and a problem nobody wants to say out loud. There are three different tables that all claim to show monthly active users, and they disagree. The dashboard team rebuilt its numbers straight from bronze because gold was three days stale. The silver layer is mostly bronze tables with the column names changed. And nobody can say which gold table is the one to trust, because nobody wrote that down anywhere.

The architecture slide still looks great. The lakehouse does not.

Medallion architecture is a good idea that gets ruined by taking it too literally. The three layers are not a checklist. They are three different questions, and each layer exists to answer one of them.

Bronze answers: what actually arrived?

Silver answers: what is actually true?

Gold answers: what does the business need to decide?

When a layer stops answering its question, it is not a layer. It is clutter.

![diagram 45](/assets/img/databricks-edu-series/diagram-45-1-three-layers.svg)

Bronze is the landing zone, and its job is to be boring. Data arrives exactly as the source sent it — same values, same quirks, same bad dates, same duplicate rows. You add a few columns of your own: when it arrived, which file it came from, which batch it belonged to. Then you stop.

That restraint is the whole point. Bronze is your evidence. When a number in a report looks wrong six weeks later, bronze is where you go to find out whether the source sent bad data or your pipeline broke it. If you cleaned the data on the way in, that question has no answer, because the original is gone.

The mistake teams make in bronze is treating it like a first draft of silver. They fix the types. They drop the duplicates. They filter out the rows that look wrong. It feels productive, and it destroys the one thing bronze is for. Raw means raw. If a source sends you a column full of garbage, bronze keeps the garbage and silver deals with it.

Silver is where the data becomes true — or at least, as true as you can make it. This is where duplicates get resolved, types get fixed, keys get conformed so the same customer is the same customer in every table, and bad rows get quarantined where someone can actually see them.

The test for silver is simple. A silver table should have one row per real thing. One row per customer, one row per order, one row per claim. If you can find two rows that describe the same thing in different ways, silver is not done.

The mistake teams make in silver is the opposite of the bronze mistake: they do almost nothing, and call the rename a transformation. A silver table that is just the bronze table with prettier column names is not a layer. It is a copy. And a copy costs storage, confuses everyone who has to choose between the two, and adds a pipeline that can break for no benefit.

The other silver mistake is doing gold's job early. Business rules live in gold, not silver. The moment silver starts encoding definitions like "active customer" or "completed order," you have baked one team's definition into a layer every other team has to use. Silver cleans and conforms. It does not decide what things mean.

![diagram 45](/assets/img/databricks-edu-series/diagram-45-2-silver-mistakes.svg)

Gold is where the business lives. A gold table is built for a specific question, in the language the business actually uses. Monthly revenue by region. Readmission rates by facility. Churn by plan type. The column names are the words people say in meetings, not the words the source system uses.

The test for gold is even simpler than silver's. If you cannot name the question a gold table answers, in one sentence, it should not exist.

That is the test most gold layers fail. Teams build a gold table for every silver table, because the slide says every layer feeds the next one. Then a dashboard needs a number, and instead of using the gold table, someone builds a new one, because the existing one is named after a source system and nobody knows what it contains. Six months later there are three tables answering the same question, and they disagree, because they were built at different times by different people with different definitions.

The fix is to build gold backwards. Start from the question, not from the data. Somebody needs monthly active users by region. Write down the definition — what counts as active, what counts as a user, which region wins when a user moves. Then build exactly one table that answers it, from silver, and give it the name people will actually search for.

And here is the discipline that keeps gold honest: gold must be rebuildable from silver. If a gold table can only be rebuilt by re-reading bronze, or by re-running a notebook nobody can find, then gold is not a layer. It is a one-off report with a table name.

In practice that means something like this. Silver takes the raw orders, deduplicates them, and fixes the types:

```sql
CREATE OR REPLACE TABLE silver.orders AS
SELECT
  order_id,
  customer_id,
  CAST(order_ts AS TIMESTAMP) AS order_ts,
  CAST(amount AS DECIMAL(10, 2)) AS amount,
  UPPER(TRIM(status)) AS status,
  _ingest_ts
FROM bronze.orders
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY order_id
  ORDER BY _ingest_ts DESC
) = 1
```

One row per order. Types fixed. Duplicates resolved by keeping the latest arrival. Nothing here knows what the business thinks an order means.

Gold answers one question — monthly revenue by region — and says so in its name and its definition:

```sql
CREATE OR REPLACE TABLE gold.monthly_revenue_by_region AS
SELECT
  DATE_TRUNC('month', order_ts) AS month,
  region,
  SUM(amount) AS revenue,
  COUNT(*) AS order_count
FROM silver.orders
JOIN silver.customers USING (customer_id)
WHERE status = 'COMPLETED'
GROUP BY ALL
```

If the definition of revenue changes, it changes in one place. If the dashboard disagrees with finance, there is one table to check, and it can be rebuilt from silver in minutes.

![diagram 45](/assets/img/databricks-edu-series/diagram-45-3-gold-backwards.svg)

So what does the minimal version look like? Three layers, each earning its place.

Bronze: one table per source, raw, append-only, with ingestion metadata. Nothing cleaned, nothing dropped.

Silver: one table per real thing, deduplicated, typed, conformed. Business rules kept out.

Gold: one table per business question, named for the question, rebuildable from silver. Nothing built "just in case."

That is the whole architecture. A layer earns its place only if a different consumer reads it. Bronze is read by the team debugging a bad load. Silver is read by the engineers building gold. Gold is read by the business. If two layers have the same readers, one of them is a copy, and a copy is a liability.

There is a temptation to add more layers. Some teams add a platinum layer. Some add a staging layer between bronze and silver and another one between silver and gold. Every extra layer is another pipeline to maintain, another place for definitions to drift, and another table for the next person to choose wrongly between. The slide gets more impressive. The lakehouse gets worse.

Medallion is not a badge. Nobody gives you a prize for having three layers, and nobody audits your slide. The only thing that matters is whether the person asking a question can find one table, trust it, and trace it back to the raw data when it looks wrong.

Go and look at your own layers this week. Pick a gold table and try to name its question in one sentence. Then check whether it is built from silver, or whether someone quietly built it from bronze because silver was not ready. Count how many silver tables are just renamed bronze. Count how many gold tables answer the same question.

Most teams find the slide was right and the implementation drifted. The fix is not a fourth layer. It is deleting the tables that never earned their place, and writing down the definition of the ones that remain.

Which layer in your lakehouse is doing someone else's job?
