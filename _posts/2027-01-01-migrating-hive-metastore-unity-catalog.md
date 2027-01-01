---
layout: daily-post
title: "Migrating from the Hive metastore: move the permissions, not just the tables"
description: "Migrating from the Hive metastore to Unity Catalog is a permissions project: inventory first, SYNC external tables, deep clone managed ones, re-grant to groups, and keep a rollback."
date: 2027-01-01
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Migrating from the Hive metastore: move the permissions, not just the tables

Every team postpones this migration. The tables work. The jobs run. The dashboards load. Then someone asks a simple audit question — who can read this table, and who read it last month — and the room goes quiet.

That quiet is the Hive metastore problem. It was built for a simpler time: one workspace, database and table names, access controlled table by table, files sitting in DBFS root where almost anyone could reach them.

Unity Catalog is the replacement. One metastore across workspaces, three-level names, real grants on catalogs, schemas, tables, and volumes, and lineage and audit logs built in. Moving sounds like a copy job. It is not. It is a permissions and ownership project that happens to involve tables.

The mistake is treating it as a data move. Teams copy the tables, declare victory, and then discover the jobs still point at the old names, the views still reference the old database, and nobody re-granted access, so half the company is locked out and the other half still has access through the old path.

Start with an inventory, not a command. List every database and table in the Hive metastore. For each one, answer four questions. Is it managed or external? Who owns it? Who reads and writes it? Which jobs, notebooks, and dashboards depend on it?

That last question is the one people skip, and it is the one that decides whether cutover is boring or a weekend incident. A table nobody uses can move any time. A table feeding a Monday morning dashboard moves on a plan.

![diagram 76-1](/assets/img/databricks-edu-series/diagram-76-1-inventory.svg)

Next, decide where things land. Unity Catalog names have three levels: catalog, schema, table. Map by domain or team, not by copying the old database structure blindly. The old structure usually reflects history. The new one should reflect who owns the data and who should be allowed near it.

That mapping decision matters more than it looks. Grants can be given at catalog and schema level and inherited down. A good hierarchy means ten grants instead of ten thousand. A bad hierarchy means you recreate the old table-by-table mess in a newer system.

Now the actual move, and here managed and external tables behave very differently.

External tables already live in your own cloud storage. The Hive metastore only holds the pointer. For those, Databricks gives you SYNC, which registers the same underlying data as a Unity Catalog external table. The files do not move. You are changing who governs them.

```sql
-- Preview first. DRY RUN shows what would happen.
SYNC TABLE healthcare.silver.claims
  FROM hive_metastore.claims_db.claims
  DRY RUN;

-- Then run it for real once the preview looks right.
SYNC TABLE healthcare.silver.claims
  FROM hive_metastore.claims_db.claims;
```

Managed tables are the opposite. Their data lives in storage the old metastore controlled, so moving means copying the data to its new governed home. A deep clone does that copy while keeping the Delta history.

```sql
-- Deep clone copies the data into Unity Catalog.
CREATE TABLE healthcare.gold.claims_summary
  DEEP CLONE hive_metastore.claims_db.claims_summary;
```

Read those two commands as different promises. SYNC says: same files, new governance. Deep clone says: new files, new governance, old copy still sitting there until you retire it. Confusing the two is how teams either copy terabytes they did not need to copy, or point Unity Catalog at files nobody actually secured with an external location and storage credential.

Views, functions, and files need their own pass. Views do not migrate by magic; recreate them against the new three-level names. Files in DBFS root belong in volumes now, where access is granted like everything else. Anything still reading from DBFS root after cutover is a hole in your governance story.

![diagram 76-2](/assets/img/databricks-edu-series/diagram-76-2-sync-clone.svg)

Then permissions, the part that decides whether the migration meant anything. Old table ACLs do not become a clean Unity Catalog grant model by themselves. Decide, object by object and schema by schema, who gets SELECT, who gets MODIFY, and who owns each object. Grant to groups and service principals, not to individual people and personal tokens.

Production jobs deserve special attention here. A job running as a person breaks when that person changes teams, and it hides who really did what. Migration is the moment to move jobs onto service principals with exactly the grants they need and nothing more.

Finally, cut over like you expect to roll back. Keep the Hive metastore source untouched until the new path is proven. Update job and dashboard references to the three-level names. Run the real workloads, compare row counts and key totals between old and new, and watch the audit logs to see who is actually reading what.

Only retire the old tables after a full business cycle has passed on the new ones. A daily job needs a few clean days. A monthly finance close needs a month. Deleting the rollback path early saves nothing and risks everything.

A few habits keep this migration boring, which is the goal:

- Inventory before commands. Managed or external, owner, readers, and downstream jobs for every table. Unknown tables are where migrations stall.

- Map catalogs and schemas by domain and ownership. Grants inherit down the hierarchy, so the structure you choose is the permission model you live with.

- SYNC external tables, deep clone managed ones. Same files with new governance in the first case, copied files in the second. Do not mix them up.

- Recreate views, move DBFS root files to volumes, and re-grant access to groups and service principals. Permissions are the migration, not an afterthought.

- Keep the old source as your rollback until a full business cycle passes clean. Then retire it deliberately, table by table, with owners agreeing.

![diagram 76-3](/assets/img/databricks-edu-series/diagram-76-3-cutover.svg)

None of this is technically hard. SYNC is one command. A deep clone is one command. The hard part is that the Hive metastore let years of access decisions stay invisible, and Unity Catalog makes you state them out loud, in grants, owners, and hierarchy.

That is also why it is worth doing. After the move, who can read a table is a query, not an investigation. Lineage shows what feeds what. Audit logs show who actually touched the data. The next audit question gets answered in minutes instead of silence.

Move the tables, yes. But move the permissions, the owners, and the jobs with them, or you have only changed the address of the same old problem.

If someone asked today who can read your most sensitive table, could you answer from your metastore, or would you start asking around?
