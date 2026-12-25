---
layout: daily-post
title: "Catalogs, schemas, tables: the hierarchy that decides your permissions"
description: "Catalogs, schemas, and tables in Unity Catalog on Databricks: catalogs as audit boundaries, schemas as groupings whose grants inherit downward, and table names that describe the data."
date: 2026-12-25
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Catalogs, schemas, tables: the hierarchy that decides your permissions

Picture a team that names things by project.

One catalog for the churn project. One for the reporting project. One for the project that ended last year but whose tables three dashboards still read.

Then someone asks a simple question. Who can see the member data, and where does the clean version live?

Nobody can answer from the names. The names describe history, not boundaries. That is the moment a team learns that the Unity Catalog hierarchy is not filing. It is a permission design.

Unity Catalog organizes data in three levels: catalog, schema, table. Every table has a three-part name, and that name is doing more work than it looks like.

```sql
-- catalog . schema . table
SELECT *
FROM healthcare.silver.member_claims
WHERE service_date >= '2026-12-01';
```

Read that name left to right and it should answer three questions. Which boundary is this in? Which grouping does it belong to? What is the data itself?

If your names cannot answer those questions, the hierarchy is decoration.

![diagram 69-1](/assets/img/databricks-edu-series/diagram-69-1-three-levels.svg)

Start at the top. The catalog is the boundary.

A catalog is the level where you draw lines you would defend in an audit. Production versus development. One business domain versus another. Data that can be shared versus data that never leaves the building.

The test for a catalog is simple. If two sets of tables need different access rules, different owners, or different sharing rules, they probably belong in different catalogs.

If they share all of those, a separate catalog is just extra ceremony.

This is where the project-per-catalog habit goes wrong. Projects are temporary. Boundaries are not.

When the project ends, its catalog stays, its permissions stay, and nobody remembers which grants were for the project and which were load-bearing. Multiply that by a year of projects and you own a graveyard with access control.

Name catalogs for things that outlive projects. Environments outlive projects. Domains outlive projects. A sensitive-data boundary outlives projects.

The middle level is the schema, and it is the grouping a team actually thinks in.

Inside a healthcare catalog, schemas might be bronze, silver, and gold. Or they might be subject areas: claims, members, providers, pharmacy.

Both can work. What does not work is mixing the two logics in one catalog, so nobody knows whether a schema means a processing stage or a topic.

Pick one organizing idea per catalog and be boring about it. Boring is a feature here. A new engineer should be able to guess where a table lives before being told.

The schema level matters for a second reason: permissions inherit downward.

Grant access on a schema and every table inside it inherits that grant, including tables created tomorrow. That one behavior is why schema design and permission design are the same conversation.

```sql
-- One grant, inherited by every table in the schema,
-- including the ones created next month
GRANT SELECT ON SCHEMA healthcare.silver TO `analytics-team`;

-- The narrower grant, when one table is more
-- sensitive than its neighbors
GRANT SELECT ON TABLE healthcare.silver.member_claims
TO `claims-analysts`;
```

Inheritance is a gift and a trap in the same box.

The gift is that you stop granting table by table and forgetting one. The trap is that a sensitive table dropped into a widely shared schema becomes widely shared the moment it is created.

No warning. No prompt. The hierarchy did exactly what you told it to do.

So the rule is: group tables by who should be able to read them, not just by what they are about. If a table needs a different audience than its schema-mates, it is in the wrong schema, or the schema is too broad.

![diagram 69-2](/assets/img/databricks-edu-series/diagram-69-2-inheritance.svg)

The third level is the table, and it is where naming discipline pays rent.

A good table name says what one row is. Member claims. Provider visits. Daily enrollment snapshot.

A bad table name says who made it or when. Final table v2. John's extract. Claims new.

Those names feel harmless until a dashboard depends on them and renaming becomes a migration. Name the data, not its biography.

The same discipline applies to the other objects that live in this hierarchy. Views, volumes, functions, and models all sit inside catalogs and schemas too.

That is easy to forget, and it matters. A volume holding raw extracts inherits the same permission logic as the tables beside it. Put sensitive files in a loosely governed schema and you have governed them loosely, whatever the table permissions say.

So here is the design pass I would run before creating anything.

- Catalogs for boundaries: environment, domain, or sensitivity. Something you would defend in an audit.

- Schemas for one grouping idea per catalog: processing stage or subject area, not both.

- Tables grouped by audience as much as by topic, because schema grants inherit to everything inside.

- Names that describe the data and its grain, never the project, the person, or the version.

- Grants to groups, not individuals, so access changes in one place when people change teams.

Notice what is not on that list: a catalog per team, a schema per pipeline, a table per report. Each of those feels organized on day one and becomes archaeology by month six.

There is one more habit worth building early. Use the default catalog and schema deliberately, or not at all.

When a query names only the table, Databricks resolves it against the current catalog and schema for that session. That is convenient in a notebook and dangerous in a job, because the same code can quietly point at different data depending on where it runs.

In production code, write the full three-part name. It is longer. It is also unambiguous at 2 AM, which is when ambiguity sends its bill.

```sql
-- Fine while exploring, risky in a scheduled job:
-- which catalog is "current" when this runs?
SELECT * FROM member_claims;

-- Boring, explicit, and the same answer everywhere
SELECT * FROM healthcare.silver.member_claims;
```

That small verbosity is the hierarchy working as intended. The name carries the boundary, the grouping, and the data, and a reader needs no session state to know what is being read.

The honest summary is that catalogs, schemas, and tables are not three levels of folders.

They are three levels of decisions. The catalog decides the boundary. The schema decides the audience. The table name decides whether the next person understands what they are looking at.

Get those decisions right and permissions become a short list you can explain. Get them wrong and every grant is a special case, forever.

![diagram 69-3](/assets/img/databricks-edu-series/diagram-69-3-decisions.svg)

If a new engineer joined your team tomorrow, could they guess where the clean member table lives, and who is allowed to read it, just from its name?
