---
layout: daily-post
title: "What Unity Catalog actually is: one permission model for data and AI"
description: "What Unity Catalog actually is on Databricks: one metastore across workspaces, catalog-schema-table hierarchy with inherited permissions, and one governed door for tables, files, functions, and models."
date: 2026-12-24
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

What Unity Catalog actually is: one permission model for data and AI

Picture an audit question that sounds simple.

Who can read the member table, and who actually read it last month?

In the old setup, that question has no single answer. The table lives in one workspace, a copy lives in another, files sit in a shared storage path everyone can reach, and a notebook has a hard-coded path to cloud storage that bypasses the table permissions entirely.

So the team answers with screenshots, memory, and hope. That is not governance. That is archaeology.

Unity Catalog exists to make that question boring. It is Databricks' unified governance layer: one metastore, one permission model, covering tables, views, files, functions, and machine learning models across workspaces.

![diagram 68-1](/assets/img/databricks-edu-series/diagram-68-1-before-after.svg)

Start with the word metastore, because it sounds bigger than it is.

A metastore is the catalog of your data. It records what tables exist, where their files live, what columns they have, and who is allowed to do what with them.

In the legacy Hive metastore world, that catalog was tied to a workspace. Each workspace had its own view of tables and its own permissions, which is exactly how the same data ended up governed three different ways in three places.

Unity Catalog moves that catalog above the workspace. One metastore can serve multiple workspaces, so a table defined once is the same table, with the same permissions, everywhere it is used.

That one move changes daily life more than any single feature. You stop copying data between workspaces just to share it, and you stop re-granting the same access in every place someone works.

The naming tells the story. Unity Catalog uses a three-level namespace: catalog, schema, table.

```sql
-- Three levels, every time
SELECT *
FROM healthcare.silver.member_claims
WHERE service_date >= '2026-12-01';

-- The catalog is the top level, the schema groups
-- related tables, the table is the data itself
```

That looks like a small syntax change. It is not. The catalog level gives you a place to draw real boundaries: production versus development, one business domain versus another, sensitive data versus shareable data.

Permissions follow the same hierarchy, and they inherit downward. Grant access at the catalog or schema level and it applies to the objects inside, instead of granting table by table and forgetting one.

```sql
-- Grant once at the schema level,
-- every table inside inherits it
GRANT SELECT ON SCHEMA healthcare.silver TO `analytics-team`;

-- Narrower when the data demands it
GRANT SELECT ON TABLE healthcare.silver.member_claims
TO `claims-analysts`;
```

That inheritance is the part teams underestimate. Most permission messes are not caused by bad intentions. They are caused by hundreds of individual grants nobody can hold in their head.

![diagram 68-2](/assets/img/databricks-edu-series/diagram-68-2-hierarchy.svg)

The second big idea is that Unity Catalog governs more than tables.

Volumes hold unstructured files, like PDFs, images, and raw extracts, with the same permission model as tables. Functions can be registered and shared. Machine learning models live in the catalog too, so the model, its training data, and its permissions sit in one place.

That matters because real pipelines are not just tables. The moment files and models live outside governance, the governed tables become the well-lit part of a mostly dark system.

The third idea is that access is checked at query time, against identity, not against whoever knows a storage path.

In the old world, knowing the cloud storage location of a table's files was often enough to read them directly, around every permission on the table. Unity Catalog closes that door by managing storage credentials centrally and vending short-lived access only when a query is authorized.

So the path stops being a back door. Users get access to tables, not to the raw files underneath, and revoking access actually revokes it.

That is also why lineage and audit logs become credible. When every read goes through one governed layer, Databricks can record who accessed what, and trace which tables fed which downstream tables, down to the column level.

None of that works if half the access bypasses the layer. Unity Catalog's real product is not the catalog screen. It is the fact that there is one door, and everyone walks through it.

Here is what changes on day one of a migration, in plain terms.

- Table names gain a catalog level, so queries and jobs need the three-part name.

- Permissions move from workspace-local grants to one model based on account-level identities and groups.

- Direct file paths and legacy DBFS habits have to go, replaced by volumes and governed tables.

- Compute needs to be Unity Catalog enabled, which means choosing the right access mode for clusters and warehouses.

- Sharing data across workspaces becomes a grant, not a copy.

That list is why migrations stall. The technology is straightforward. The habits are the hard part, because every shortcut someone took around governance has to be found and replaced with the governed path.

My advice is to migrate in the order that removes risk first. Start with the tables that would hurt if the wrong person read them, get their permissions right in Unity Catalog, and prove the audit answer is one query.

Then move the everyday tables, fix the three-part names in jobs, and retire the storage paths people should never have had.

Do not try to design the perfect catalog structure for the whole company before moving anything. A simple structure that exists beats an elegant one that is still in a slide deck.

![diagram 68-3](/assets/img/databricks-edu-series/diagram-68-3-one-door.svg)

A few naming habits will save you pain later.

Use catalogs for boundaries you would defend in an audit, like environment or data domain. Use schemas for groupings a team actually thinks in, like bronze, silver, and gold, or one subject area.

Do not create a catalog per project. Projects end, and then you own a graveyard of catalogs with permissions nobody remembers granting.

And grant to groups, not individuals, wherever you can. People change teams. Group membership is one change in one place, while individual grants scattered across schemas are a cleanup project waiting for an auditor to find.

Unity Catalog will not fix a messy data estate by itself. It gives you one place where the mess becomes visible and fixable, which is the precondition for fixing anything.

That is the honest summary. One metastore across workspaces, one permission model for tables, files, and models, and one door that access actually goes through.

If someone asked you today who can read your most sensitive table, and who read it last month, could you answer with a query instead of a meeting?
