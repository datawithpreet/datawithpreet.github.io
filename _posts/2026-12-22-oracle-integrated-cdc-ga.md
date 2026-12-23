---
layout: daily-post
title: "Oracle integrated CDC connector is now generally available"
description: "Oracle CDC without the gateway: LogMiner changes land in Unity Catalog streaming tables from one pipeline, up to 250 tables, SCD type 2 included."
date: 2026-12-22
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Oracle integrated change data capture (CDC) connector is now generally available"
---

Oracle is still the system of record in a lot of healthcare. Getting changes out of it is never the fun part.

Databricks made its Oracle integrated CDC connector generally available.

One pipeline. It reads changes with LogMiner and applies them to streaming tables in Unity Catalog. No separate ingestion gateway to run.

Up to 250 tables per pipeline. SCD type 2 is supported. So are UI, API, and Declarative Automation Bundles authoring.

The prep work sits on the Oracle side. Archive log mode on. Supplemental logging on the tables you replicate. A replication user with the right privileges.

Two limits to plan around. Authentication is username and password only. Column renames and table renames are not supported.

Some workspaces need an admin to turn it on from the Previews page first, including compliance security profile workspaces.

I work with healthcare data every day. The gateway was one more thing to babysit. Removing it does not make CDC simple. It makes it one less moving part.

On the gateway-based pipeline already? Migration is not self-serve. Databricks says contact your account team.

Are you running a separate gateway for Oracle CDC?
