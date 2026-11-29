---
layout: daily-post
title: "Rethinking read replicas for the lakebase architecture"
description: "A Lakebase Postgres read replica is just another compute on the same shared storage: ready in seconds, no second copy of the data, autoscales and scales to zero."
date: 2026-11-28
categories: [daily, databricks]
source_url: "https://www.databricks.com/blog/rethinking-read-replicas-lakebase-architecture"
source_title: "Rethinking read replicas for the lakebase architecture"
---

Your read replica should not cost you a second copy of your database.

Lakebase Postgres rethinks the read replica, and the design is simple. A replica is one more compute attached to the same storage the primary already uses. It copies nothing.

Ready in seconds. No snapshot to take, no volume to fill.

Each replica autoscales on its own. It suspends after 5 minutes idle and wakes up current, with no WAL backlog to replay.

N replicas still means one copy of the data. The blog's example: three replicas on a 1 TB database means 4 TB of storage on RDS. On Lakebase it is still 1 TB.

A replica rejects every write by construction. You can hand one to an agent, a partner, or a BI tool. It cannot change your data.

This is the pattern I actually want for healthcare data work. Dashboards, reporting, ad-hoc investigations always fight the transactional workload for the same machine. Now each workload gets its own replica, spun up per job and deleted after. One replica per agent is the part I keep coming back to. Agents that read a lot no longer need write access to anything.

What would you spin up a throwaway replica for first: BI, a launch, or a production investigation?
