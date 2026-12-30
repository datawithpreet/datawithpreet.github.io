---
layout: daily-post
title: "Service principals and credential vending: stop running production as yourself"
description: "Service principals give production jobs their own identity and grants, and credential vending hands out short-lived storage access through Unity Catalog instead of scattering long-lived keys."
date: 2026-12-30
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Service principals and credential vending: stop running production as yourself

A nightly job fails on a Monday morning. The code has not changed. The data has not changed. The cluster is fine.

What changed is a person. The engineer who built the job left the team, their account was disabled, and the personal access token pasted into the job configuration months ago stopped working with them.

That job was never really a production job. It was a person, running on a schedule. Production should not depend on one human staying employed, staying in the same role, and remembering to rotate a token before it expires.

A service principal fixes the identity half of that problem. Credential vending fixes the secret half. You need both, and they are not the same thing.

A service principal is a non-human identity in Databricks. Think of it as an account for a workload instead of a person. It has its own identity, it can be granted access in Unity Catalog, and it does not go on leave, change teams, or get its account disabled when someone resigns.

So the nightly claims load should run as a service principal created for that workload, not as you. The job's run-as identity is that principal. The grants it needs are given to that principal, and only the grants it needs.

That last part matters more than people expect. When a job runs as a senior engineer, it quietly inherits everything that engineer can see. Tables they were granted for a one-off investigation. Schemas from another project. Access nobody meant to give a scheduled job at 2 AM.

When it runs as its own service principal, the access list is explicit and reviewable. If the job only reads silver and writes gold, grant exactly that. If someone later asks why this workload can read a sensitive table, the answer is in the grants, not buried in one person's history.

![diagram 74-1](/assets/img/databricks-edu-series/diagram-74-1-identity.svg)

The pattern looks like this in Unity Catalog. Grant the workload identity, not the person who happened to build it.

```sql
-- Grant the workload, not the person who built it.
GRANT USE CATALOG ON CATALOG healthcare
  TO `claims-load-sp`;

GRANT USE SCHEMA ON SCHEMA healthcare.silver
  TO `claims-load-sp`;

GRANT SELECT ON SCHEMA healthcare.silver
  TO `claims-load-sp`;

GRANT MODIFY ON SCHEMA healthcare.gold
  TO `claims-load-sp`;
```

Read those grants as a job description. Use the catalog. Read silver. Write gold. Nothing about bronze. Nothing about other teams' schemas. Nothing that came along for free because a human once needed it.

Then set the job to run as that service principal, and test it as that principal before you trust it. A job that only works when you click run now, with your identity, has not been tested as production will run it. Run it the way the schedule will run it, and let it fail in daylight if a grant is missing.

Authentication is the other half. A service principal still has to prove who it is when something calls Databricks from outside, for example a CI pipeline deploying jobs or an external scheduler triggering a run.

For that, use OAuth for the service principal, ideally with federation from your identity provider where your setup supports it, instead of a long-lived personal token copied into a config file. Short-lived tokens limit how long a leaked credential stays useful. A personal token in a spreadsheet has no such limit until somebody notices.

Now credential vending, which people often confuse with all of the above.

Credential vending is about cloud storage, not about who runs the job. Your data files live in cloud object storage. Something has to be allowed to read and write those files, and in the old pattern that something was a storage key or a cloud credential pasted into a notebook, a cluster configuration, or an init script.

Keys in notebooks get copied. They get committed. They get shared in screenshots. And because rotating them breaks everything that copied them, nobody rotates them. The secret becomes permanent, which is another way of saying it becomes public eventually.

With Unity Catalog, you register a storage credential and an external location instead. The credential describes how Databricks may reach that storage, using a cloud identity your admins control. The external location says which path it covers. Then you grant access to that location to the people and service principals who should use it.

When a query or job needs the files, Unity Catalog checks the grant and vends short-lived cloud credentials for that access. The notebook never sees a long-lived storage key. The job never carries one. Access is checked against the identity asking, and it can be revoked by changing a grant instead of hunting down every copy of a key.

![diagram 74-2](/assets/img/databricks-edu-series/diagram-74-2-vending.svg)

Notice how the two ideas compose. The service principal is who is asking. Credential vending is how storage access is handed out, briefly, after Unity Catalog checks that the asker is allowed. One without the other leaves a hole.

A service principal with a storage key pasted into its job config is still carrying a permanent secret. Credential vending with jobs running as individual people still ties production to those people and gives audit logs a human name where a workload name belongs.

Audit is the quiet benefit people forget until an incident. When every job runs as one engineer, the audit log answers who with that engineer's name for everything, which tells you almost nothing. When each workload has its own principal, the log tells you which workload touched which table and when. That is the difference between investigating and guessing.

A few habits make this hold up without turning into a bureaucracy:

- One service principal per workload or per team boundary, not one shared principal for everything. A shared principal is just a shared personal account with a better name.

- Grant least privilege in Unity Catalog, and review those grants like code. Broad grants to a service principal are broad grants to anything that can run as it.

- Run jobs as the service principal, and test that way. Never sign off a job you only ran as yourself.

- Keep long-lived secrets out of notebooks, job configs, and cluster settings. Use OAuth or federation for calling Databricks, and storage credentials with external locations for reaching cloud storage.

- Name principals after the workload they serve, so audit logs read like sentences instead of riddles.

![diagram 74-3](/assets/img/databricks-edu-series/diagram-74-3-habits.svg)

None of this is glamorous. That is the point. Identity and credentials are plumbing, and plumbing only gets attention when it bursts, usually on the morning the person who owned the token is no longer around to fix it.

Set up the workload identity before the job becomes critical. Grant it only what it needs. Let Unity Catalog vend short-lived storage access instead of scattering keys. Then production keeps running when people change roles, which they always eventually do.

If the person who built your most important nightly job left tomorrow, would the job still run, and would you know exactly what it is allowed to touch?
