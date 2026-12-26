---
layout: daily-post
title: "Managed vs. external tables: who owns the files when you drop the table?"
description: "Managed vs. external tables in Unity Catalog on Databricks: who owns the data files, what DROP TABLE actually deletes, and how to choose on ownership grounds."
date: 2026-12-26
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Managed vs. external tables: who owns the files when you drop the table?

Picture a cleanup job doing exactly what it was told to do.

An old table is no longer used, so someone drops it. The table disappears from the catalog. The team moves on, confident the data is gone.

Then a storage review finds the files still sitting in cloud storage, untouched. Or the opposite happens. Someone drops a table expecting the files to survive, and discovers the data went with the table.

Same command. Two very different outcomes. The difference is one word in how the table was created: managed or external.

This is the most misunderstood distinction in Unity Catalog, and it matters because it decides who owns the files, who cleans them up, and what DROP TABLE actually destroys.

A managed table is the default. Databricks manages both the table metadata in Unity Catalog and the data files in managed storage.

You do not pick a cloud path. You create the table, load data into it, and Databricks decides where the files live.

```sql
-- Managed table: no LOCATION.
-- Databricks owns the metadata and the files.
CREATE TABLE healthcare.silver.member_claims (
  member_id STRING,
  service_date DATE,
  paid_amount DECIMAL(12, 2)
)
USING DELTA;
```

An external table splits the ownership. Unity Catalog holds the metadata and the permissions, but the data files live in a cloud storage location you specify and control.

```sql
-- External table: you supply the LOCATION.
-- Unity Catalog registers it; the files are yours.
CREATE TABLE healthcare.silver.member_claims_ext (
  member_id STRING,
  service_date DATE,
  paid_amount DECIMAL(12, 2)
)
USING DELTA
LOCATION 's3://your-bucket/claims/member_claims';
```

That LOCATION clause looks like a small detail. It is not. It is the whole decision.

![diagram 70-1](/assets/img/databricks-edu-series/diagram-70-1-who-owns-files.svg)

Start with the moment that causes the trouble: dropping the table.

Drop a managed table and you are dropping the data with it. Databricks removes the table from Unity Catalog and deletes the underlying files from managed storage, because those files belong to the table's lifecycle.

Drop an external table and only the registration goes away. The table disappears from the catalog, but the files remain exactly where they were, in your bucket, under your control.

Neither behavior is a bug. Each one is correct for a different expectation. The incident happens when the person running DROP does not know which kind of table they are holding.

The first failure mode is the compliance surprise. A team drops an external table believing sensitive data has been deleted, while the files quietly remain in storage, still readable by anyone with access to that location.

The second failure mode is the recovery surprise. A team drops a managed table believing the files are safely parked somewhere, and learns the files were managed, so they were deleted with the table.

One command cannot be both a delete and a deregister unless you know which table you have. So check before you drop, not after.

```sql
-- Check what you are holding before you drop it.
-- Look for Type: MANAGED or EXTERNAL, and the Location.
DESCRIBE EXTENDED healthcare.silver.member_claims;
```

Make that a habit for every destructive operation. DESCRIBE EXTENDED tells you the table type and where the data actually lives. Thirty seconds of reading beats a very bad afternoon.

![diagram 70-2](/assets/img/databricks-edu-series/diagram-70-2-drop-behavior.svg)

So which one should you choose for a new table?

Default to managed. For most tables created and used inside Databricks, managed is the simpler and safer choice.

You do not manage cloud paths, storage credentials, or external locations for every table. Permissions live in Unity Catalog in one place. When the table's life ends, its files are cleaned up with it instead of becoming orphaned storage nobody remembers owning.

Managed tables also get the platform's help with table maintenance more naturally, because Databricks controls the storage layout end to end.

Choose external when the files have a life outside Databricks. The data already exists in your lake and other tools read or write it directly. A vendor or partner drops files into a location you must register rather than copy. A regulation or an existing storage design fixes exactly where the data has to live.

In those cases external is not a workaround. It is the right tool. You are deliberately keeping file ownership outside the catalog, and you accept the responsibility that comes with it.

That responsibility is real. With an external table, your team owns the location, the storage access, and the cleanup. Unity Catalog governs who can query the table, but access to the underlying files through the external location is a separate grant that also needs governing.

This is where external tables quietly create risk. A table can look tightly permissioned in the catalog while the bucket underneath is broadly readable. The catalog is only one door. The storage location is another.

So the design pass is short, but it has to be deliberate.

- New table, used only in Databricks? Make it managed, and let the platform own the lifecycle.

- Data already lives in your storage, or other systems touch the files directly? Register it as external, on purpose.

- Dropping any table? Check the type first with DESCRIBE EXTENDED, and know whether you are deleting data or only deregistering it.

- External table holding sensitive data? Govern the storage location as carefully as the table, because dropping the table deletes nothing.

- Cleaning up after an external table? Deleting the files is a separate, explicit step. Plan it, do not assume it.

Notice what is not on that list: choosing external because it feels like more control, or managed because it feels like less work. Feelings are not a storage strategy. Ownership is the decision, so make it on ownership grounds.

There is one more habit worth building. When you inherit a workspace, inventory your tables by type before you need to. Knowing which tables are managed and which are external turns a future cleanup from guesswork into a checklist.

The honest summary is that managed and external are not two flavors of the same table.

They are two different ownership contracts. Managed means Databricks owns the files and cleans up after itself. External means you own the files, including the day you drop the table and nothing happens to them.

![diagram 70-3](/assets/img/databricks-edu-series/diagram-70-3-choosing.svg)

If someone dropped your most sensitive table tomorrow, do you know for certain whether the data would be deleted, or whether it would still be sitting in storage?
