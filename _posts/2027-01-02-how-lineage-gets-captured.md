---
layout: daily-post
title: "How lineage actually gets captured: the graph is only as honest as your queries"
description: "Unity Catalog lineage is captured at runtime from queries that actually ran. What the graph shows, where it goes blind, and how to use it for impact analysis."
date: 2027-01-02
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

How lineage actually gets captured: the graph is only as honest as your queries

A column changes meaning upstream. Someone renames a status code, or a join starts dropping rows, and within a day three dashboards disagree with each other.

The first question is never technical. It is: what depends on this table, and who will notice if I change it?

That is the question lineage answers. In Unity Catalog, lineage shows which tables, views, notebooks, jobs, and dashboards read from a table, which ones write to it, and, at column level, which source columns feed which target columns.

It looks like magic in the UI. You click a table, a graph appears, arrows everywhere. People assume Databricks scanned their code, or read their documentation, or somehow knows their architecture.

It did none of that. Lineage is captured at runtime, from queries that actually ran.

That one sentence explains both its power and every gap in the graph.

Here is the mechanism. When a query runs on Unity Catalog enabled compute or a SQL warehouse, Databricks analyzes the executed query plan. It records the source tables and columns that were read, the target table and columns that were written, and the context: which user, notebook, job, or dashboard ran it.

Those records land in system tables, mainly system.access.table_lineage and system.access.column_lineage. The lineage graph in Catalog Explorer is a view over that captured activity, not a separate model someone maintains by hand.

No query, no lineage. That is the part teams learn the hard way.

![diagram 77-1](/assets/img/databricks-edu-series/diagram-77-1-runtime.svg)

Consider a pipeline that has not run since it was migrated. Its tables exist. Its code is sitting in a repo. But until a job actually executes a read or a write, there is nothing for the runtime to capture, so the graph stays empty or stale.

The same applies to a monthly finance job. For most of the month, its lineage reflects the last run. That is not a bug. It is a record of observed behavior, and observed behavior has a schedule.

This is why lineage is excellent for impact analysis on active pipelines and misleading for dormant ones. Before you change a column, the graph tells you what ran recently. It cannot tell you what will run at month end.

The second gap is anything that bypasses the governed path. If code reads raw files directly from cloud storage by path, instead of through a Unity Catalog table or volume, there is no governed object for lineage to attach to. The read happened. The graph does not know.

External tools create the same blind spot. A BI tool querying through a warehouse leaves a trace. A script on someone's laptop pulling an export and reshaping it in a spreadsheet leaves none. Lineage covers the Databricks boundary, not your whole company.

Column lineage deserves its own warning, because it is the feature people trust most and verify least.

```sql
-- Column lineage: which source columns feed a target table?
SELECT source_table_full_name,
       source_column_name,
       target_table_full_name,
       target_column_name,
       entity_type,
       entity_id
FROM system.access.column_lineage
WHERE target_table_full_name = 'healthcare.gold.claims_summary'
ORDER BY source_table_full_name, target_column_name;
```

That query is genuinely useful. Before renaming a column, you can see which downstream columns were built from it, and which job or notebook did the building.

But read the result as evidence, not as a guarantee. Transformations that Databricks can trace through the query plan produce clean column mappings. Opaque steps, like arbitrary Python code reshaping data before a write, can break the chain even when table lineage still shows the read and the write.

Table lineage is the coarser, tougher layer:

```sql
-- Table lineage: who reads this table, and who writes it?
SELECT source_table_full_name,
       target_table_full_name,
       entity_type,
       entity_id,
       event_time
FROM system.access.table_lineage
WHERE source_table_full_name = 'healthcare.silver.claims'
   OR target_table_full_name = 'healthcare.silver.claims'
ORDER BY event_time DESC;
```

Used well, these two tables turn impact analysis from archaeology into a query. Who wrote this table last, from what, in which job? Which dashboards read it? What breaks if this column changes type?

Used carelessly, they create false confidence. An empty result can mean nobody uses the table. It can also mean the job has not run yet, the read went through a file path, or the consumer lives outside Databricks.

![diagram 77-2](/assets/img/databricks-edu-series/diagram-77-2-gaps.svg)

So treat lineage as one signal among three. Lineage shows what ran. Audit logs show who accessed what. Code and job definitions show what is scheduled to run, including the monthly job that has not fired since you started looking.

When those three agree, you can change a table with confidence. When lineage is silent but a job definition references the table, believe the job definition.

A few habits make lineage worth trusting:

- Run everything through Unity Catalog objects. Tables and volumes get lineage. Raw file paths and personal exports do not.

- Keep production work in jobs, not ad hoc notebooks. Lineage tied to a job is impact analysis. Lineage tied to a person's one-off notebook is noise you have to filter out later.

- Check lineage before changing a schema, not after. Renames, type changes, and dropped columns are exactly the changes downstream owners discover from broken dashboards.

- Query the system tables, not just the graph. The UI is for exploring. The system tables are for answering questions across many tables at once, and for alerting when a new consumer appears.

- Remember the schedule. A table with no recent lineage may still feed a quarterly process. Silence means not observed, not not used.

![diagram 77-3](/assets/img/databricks-edu-series/diagram-77-3-impact.svg)

None of this makes lineage less valuable. It makes it honest. A hand-maintained architecture diagram shows what someone intended, usually months ago. Runtime lineage shows what actually happened, with timestamps and entity names attached.

That is the right trade for production work. You do not need a perfect map of the company. You need to know, before you change a column on a Tuesday, which jobs and dashboards will break on Wednesday.

Lineage answers that, as long as you remember how it was captured: from real queries, on governed objects, inside Databricks.

If you renamed your most-used column tomorrow, would your lineage graph tell you everything that breaks, or only everything that ran recently?
