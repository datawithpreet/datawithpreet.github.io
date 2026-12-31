---
layout: daily-post
title: "Genie Migrate Assessment is GA: inventory first, migrate in phases"
description: "Migration assessment and planning in Genie Migrate is generally available: it catalogs legacy code, maps dependencies, and builds an editable phased plan."
date: 2026-12-30
categories: [daily, databricks]
source_url: "https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally"
source_title: "Confidently plan your migration to the Databricks Lakehouse with Genie Migrate Assessment, now generally available"
---

Most warehouse migrations stall before any code moves.

Nobody can say for sure what is in the estate, or what depends on what.

Databricks made migration assessment and planning in Genie Migrate generally available on Dec 29.

- Upload the legacy code and click Analyze all. It catalogs every script, the tables each one reads and writes, and flags missing dependencies.

- The Report tab inventories objects by type and ranks them by use. The Lineage tab draws the dependency graph, so you can trace everything one report depends on.

- Prompt it in plain language, like customer reporting first. It builds an editable plan in dependency-ordered phases, one business outcome at a time.

- Sources covered: SQL Server, Azure Synapse, Teradata, Oracle, Snowflake, Redshift, and BigQuery.

I work with healthcare data every day. Reporting chains are long, and the order you move them in matters more than raw conversion speed. Knowing the phases before converting a single file is the part worth having.

If you migrated a warehouse tomorrow, could you list every script that feeds your most important report?
