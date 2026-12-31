---
layout: daily-post
title: "Sharing data with Delta Sharing: live tables, not stale copies"
description: "Delta Sharing lets a provider share live, governed Delta tables with recipients instead of exporting stale CSV copies, with narrow grants that can be revoked cleanly."
date: 2026-12-31
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Sharing data with Delta Sharing: live tables, not stale copies

A partner team needs your gold table every morning. So someone exports a CSV, drops it on SFTP, and the partner loads it into their own system.

It works, until it does not. The export job fails silently and they load yesterday's file. A column is renamed and their loader breaks. Someone asks which version of the table they used for a report last week, and nobody can answer, because the file was overwritten three times since then.

The problem is not the partner. The problem is that you shared a copy, and copies go stale the moment they are made. Every copy is a second source of truth that nobody is governing.

Delta Sharing exists to kill that pattern. Instead of sending files, you share the table itself, live and governed, and the recipient queries it where it lives.

Here is the plain version. A provider is the side that owns the data. A recipient is the side allowed to read it. A share is a named collection of tables, views, or volumes that the provider makes available to one or more recipients.

Nothing is copied when you create a share. You are granting read access to specific objects through Unity Catalog, and the recipient reads the current data, not a snapshot somebody remembered to export.

![diagram 75-1](/assets/img/databricks-edu-series/diagram-75-1-copies.svg)

That one difference changes the failure modes. There is no stale file to load by accident. If the provider fixes a bad row, the recipient sees the fix on the next query. If the provider adds data, it is simply there.

It also changes the security conversation. Access is a grant, and grants can be revoked. When a contract ends or a partner no longer needs the data, you remove their access to the share. You do not send a polite email asking them to delete files you sent six months ago and hope they comply.

Setting it up looks like this. Create the share, add the table to it, create or identify the recipient, and grant the recipient access to the share.

```sql
-- Provider side: create a share and add a table.
CREATE SHARE IF NOT EXISTS partner_claims_share;

ALTER SHARE partner_claims_share
  ADD TABLE healthcare.gold.claims_summary;

-- Grant a recipient access to that share.
GRANT SELECT ON SHARE partner_claims_share
  TO RECIPIENT partner_org;
```

Read that as a sentence. This share contains this table. This recipient may read this share. Nothing else in the catalog is exposed, because nothing else was added.

That narrowness is the point, and it is also where people get careless. A share is not a folder you dump tables into. Every object you add is an object someone outside your walls can read. Add the gold summary the partner needs, not the silver table underneath it because it was easier.

Views help here. If the partner should see aggregated data, or only certain columns, share a view that already applies that logic. Then the rule lives in one governed object instead of in a file export script nobody reviews.

History is the other option worth knowing. By default a recipient reads the current version of a table. If they need to query older versions, for example to reproduce a report or run change data feed style processing, you can share the table with history enabled.

```sql
-- Share with history so the recipient can time travel
-- and read change data feed where supported.
ALTER SHARE partner_claims_share
  ADD TABLE healthcare.gold.claims_summary
  WITH HISTORY;
```

Only enable that when there is a real need. History means more of your past is readable, including rows you later corrected. Sometimes that is exactly what an auditor wants. Sometimes it is exposure you did not think through.

On the recipient side, the experience depends on where they are. Another Databricks workspace can mount the share as a catalog and query it with normal SQL. Recipients outside Databricks can use open Delta Sharing clients and connectors for tools like Spark, pandas, or BI platforms, using credentials the provider issues.

Either way, the recipient does not manage your files. They do not get storage keys. They do not get access to your cloud bucket. They get a governed read path to the objects in the share, and that path can be audited and revoked.

![diagram 75-2](/assets/img/databricks-edu-series/diagram-75-2-share.svg)

A few habits keep sharing boring, which is what you want from anything that crosses an organizational boundary:

- Share gold tables and purpose-built views, not raw or silver layers. The share should contain the finished product, not the ingredients.

- One share per audience and purpose. If two partners need different tables, that is two shares, so revoking one never disturbs the other.

- Decide on history deliberately. Current version only is the safer default. Enable history when reproducibility or change processing genuinely requires it.

- Review shares on a schedule. Who still has access, to what, and why? Access granted for a project that ended last year is still access.

- Test as the recipient would see it. Query the shared objects and confirm the columns, rows, and freshness match what you promised, before the partner builds on it.

![diagram 75-3](/assets/img/databricks-edu-series/diagram-75-3-habits.svg)

Delta Sharing will not fix a bad table. If your gold layer is wrong, you will now share wrong data more efficiently and with better governance. The quality work still has to happen upstream.

But it removes a whole class of silly, expensive problems. No nightly export to babysit. No stale CSV loaded with confidence. No copies drifting in systems you do not control, long after the reason for sharing them has ended.

Share the table, not a copy of it. Grant narrowly, revoke cleanly, and let the recipient always read the current truth.

How many copies of your most important table are sitting in other people's systems right now, and could you take any of them back?
