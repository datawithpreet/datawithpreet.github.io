---
layout: daily-post
title: "Volumes: where files actually live now"
description: "Unity Catalog Volumes on Databricks: where files live now, how managed and external volumes differ, and how to govern files next to your tables."
date: 2026-12-27
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Volumes: where files actually live now

Picture a team migrating to Unity Catalog and hitting a wall on day one.

Their tables move over cleanly. Permissions make sense. Then someone asks a simple question: where do the CSV files go? The PDFs? The model artifacts, the raw JSON drops, the reference files a job reads at startup?

For years the answer was DBFS. Drop the file in a folder, point the notebook at the path, move on. It worked, right up until governance asked who could read that folder, and nobody could answer.

Volumes are the answer Unity Catalog gives to that question. They are where files live now, with real permissions attached.

A volume is a Unity Catalog object that holds files. Not rows in a table. Actual files, of any format, sitting under the same catalog and schema hierarchy as your tables.

That last part is the whole point. A volume has a three-level name, just like a table. It lives inside a schema, inside a catalog. So the permission model you already use for tables now covers your files too.

```sql
-- A volume lives in the same hierarchy as a table.
-- catalog.schema.volume, governed like everything else.
CREATE VOLUME healthcare.bronze.raw_drops;
```

Once it exists, the path looks like this: /Volumes/healthcare/bronze/raw_drops/. Jobs, notebooks, and SQL can read and write files there. But only if the identity running them has been granted access.

That is the break from DBFS. DBFS root was effectively open to the workspace. A volume is closed by default and opened by grant, to specific people, groups, or service principals.

```sql
-- Grant access to a volume the same way you grant a table.
GRANT READ VOLUME ON VOLUME healthcare.bronze.raw_drops
  TO `data-engineering`;

GRANT WRITE VOLUME ON VOLUME healthcare.bronze.raw_drops
  TO `ingestion-service`;
```

Read that again, because it changes how you design landing zones. The ingestion service can write raw files but cannot read the curated output. Analysts can read a reference volume but cannot drop files into it. Files stop being the ungoverned side door next to your carefully permissioned tables.

![diagram 71-1](/assets/img/databricks-edu-series/diagram-71-1-dbfs-vs-volume.svg)

Volumes come in the same two flavors as tables, and the choice means the same thing.

A managed volume is the default. Databricks manages the storage location. You create the volume, put files in it, and never think about which bucket they sit in.

An external volume points at a cloud storage location you control, registered through an external location. The files stay in your bucket. Unity Catalog governs access to them through the volume.

```sql
-- External volume: files stay in your bucket,
-- access is governed through Unity Catalog.
CREATE EXTERNAL VOLUME healthcare.bronze.vendor_files
LOCATION 's3://your-bucket/vendor/inbound';
```

Default to managed, for the same reason you default to managed tables. Simpler lifecycle, fewer storage credentials to babysit, cleanup that happens with the object instead of becoming orphaned files nobody remembers owning.

Choose external when the files have a life outside Databricks. A vendor drops files into a bucket you already own. Another system reads the same files directly. An existing storage design fixes where the data must live. Register that location as a volume instead of copying files around to satisfy the catalog.

Notice what volumes are not. They are not a replacement for tables. If the data is tabular and people query it, it belongs in a Delta table, with a schema, statistics, and data skipping. A volume is for files that are not tables yet, or never will be: raw drops waiting for ingestion, images, documents, libraries, checkpoints, exports.

The clean mental model is simple. Tables hold data you query. Volumes hold files you process.

That distinction keeps people out of a common trap: dumping everything into volumes because files feel flexible, then writing fragile parsing code in every notebook. Land the raw file in a volume, ingest it into a bronze table, and let the table do what tables are good at.

![diagram 71-2](/assets/img/databricks-edu-series/diagram-71-2-tables-vs-volumes.svg)

So what does a sane setup look like in practice?

Give each domain or team volumes inside their own schemas, next to their tables. A bronze schema holds a raw drops volume. A silver schema might hold reference files. Permissions then follow the schema structure you already designed, instead of a parallel folder tree nobody owns.

Grant narrowly. READ VOLUME for consumers, WRITE VOLUME for the jobs that land files, and full control for almost nobody. Production jobs should run as service principals with access to exactly the volumes they touch, not as a person with access to everything.

Treat the DBFS migration as a real project, not a find-and-replace. Inventory what actually lives in DBFS root and mount points. Half of it is usually abandoned experiments and files nobody can explain. Move what is real into volumes, grant what is needed, and delete the rest on purpose.

And check the access path, not just the object. An external volume governs access through Unity Catalog, but the underlying bucket can still be reached directly by anyone with cloud-side access. Governing the volume while leaving the bucket wide open is locking the front door and leaving the back one off its hinges.

The short checklist I would hand any team:

- New files landing in Databricks? Put them in a volume inside the owning schema, not in DBFS.

- Files already in your bucket, or shared with other systems? Register an external volume on that location.

- Tabular data people query? That is a table. Land the file in a volume, ingest it, query the table.

- Granting access? READ VOLUME and WRITE VOLUME, narrowly, to groups and service principals.

- Still on DBFS root or mounts? Inventory it, move what is real, delete what is not.

Volumes sound like a small feature. They are not. They close the oldest governance hole on the platform: the files sitting next to your tables that nobody could permission, audit, or explain.

![diagram 71-3](/assets/img/databricks-edu-series/diagram-71-3-volume-checklist.svg)

If an auditor asked tomorrow who can read the raw files your pipelines land, could you answer from your catalog, or would you be guessing at folder permissions?
