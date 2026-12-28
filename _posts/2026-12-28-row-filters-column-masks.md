---
layout: daily-post
title: "Row filters and column masks: one table, different views for different people"
description: "Row filters and column masks in Unity Catalog: hide rows by group, mask PII columns automatically, and share one table without sharing everything in it."
date: 2026-12-28
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Row filters and column masks: one table, different views for different people

Picture a member table in healthcare analytics.

The analysts need it for reporting. The care team needs it for outreach. Finance needs it for cost work. Everyone is asking for the same table, and nobody should see exactly the same thing.

One group should only see members in their region. Another should never see a member's email or phone number. A small, named group needs the real values to do their job.

The old answer was copies. A masked copy for analysts, a regional copy for each team, a restricted copy somewhere else. Copies drift. Copies get forgotten. And one day someone queries the wrong copy, and the governance conversation becomes an incident conversation.

Unity Catalog gives you a better answer: keep one table, and change what each person sees when they query it.

That is what row filters and column masks do. They are fine-grained access controls attached to the table itself, evaluated at query time, based on who is asking.

Start with the difference, because people mix them up constantly.

A row filter decides which rows come back. If the function returns false for a row, that row simply does not exist in your result. No error, no placeholder. It is gone.

A column mask decides what value you see in one column. The row still comes back. The email column just shows a redacted value instead of the real one.

Rows hidden, or values hidden. Two different tools, two different jobs.

![diagram 72-1](/assets/img/databricks-edu-series/diagram-72-1-rows-vs-values.svg)

Both are built the same way: a SQL function that checks who is running the query, attached to the table.

Here is a column mask. The function takes the email value, checks group membership, and returns either the real address or a redacted one.

```sql
-- The mask decides what value each group sees.
CREATE OR REPLACE FUNCTION healthcare.governance.mask_email(email STRING)
RETURNS STRING
RETURN CASE
  WHEN is_account_group_member('pii-readers') THEN email
  ELSE 'REDACTED'
END;

ALTER TABLE healthcare.silver.members
ALTER COLUMN email SET MASK healthcare.governance.mask_email;
```

Two details in that code matter more than they look.

First, the function returns the same type as the column. A string column gets a string back, even when the answer is REDACTED. A mask that changes the type breaks every downstream query that trusted the schema.

Second, it uses is_account_group_member, not a workspace-local group check. Unity Catalog permissions are account-level. If your mask checks a workspace group, the same person can get different answers in different workspaces, and that inconsistency is exactly what governance is supposed to prevent.

Now the row filter. This function returns true or false for each row, based on the region column and the caller's group.

```sql
-- The filter decides which rows exist for each group.
CREATE OR REPLACE FUNCTION healthcare.governance.region_filter(region STRING)
RETURNS BOOLEAN
RETURN is_account_group_member('data-admins')
  OR (region = 'east' AND is_account_group_member('east-analysts'))
  OR (region = 'west' AND is_account_group_member('west-analysts'));

ALTER TABLE healthcare.silver.members
SET ROW FILTER healthcare.governance.region_filter ON (region);
```

Notice the ON (region) part. That is how the table tells the function which column to pass in for each row. The function itself stays generic. The binding to this table's column happens at attach time.

Now think about what the two groups actually experience.

An east analyst queries the members table. They get east rows only. West members are not filtered out by their query. Those rows were never visible to them in the first place.

The same analyst, if they are not in pii-readers, sees REDACTED in the email column. The row is there. The counts are right. The sensitive value is not.

A data admin in both groups sees every row and every real value. Same table. Same query. Different result, decided by identity, not by which copy someone remembered to use.

![diagram 72-2](/assets/img/databricks-edu-series/diagram-72-2-one-table.svg)

That is the real win. One table means one pipeline, one refresh schedule, one place to fix a bad record. The access logic lives in two small functions, attached to the table, instead of being copy-pasted into every view and dashboard query downstream.

But be honest about the limits, because this pattern has sharp edges.

The functions are attached per table and per column. Every new table with an email column needs its own mask attached. Forget one, and that table quietly serves real values to everyone with SELECT. The control is only as complete as your discipline in applying it.

The logic also lives inside the function. Who sees what, and what the masked value looks like, are tangled together in one CASE statement. As groups multiply, that function becomes the place nobody wants to touch, which is a dangerous place for security logic to live.

And test as the people you are protecting against, not as yourself. Admins see everything, so an admin test proves nothing. Query the table as a member of each group and confirm the rows and values match the policy. Then check the failure direction: a user in no matching group should see nothing sensitive by default, not everything.

A few habits make this pattern safe in practice:

- Default to hidden. Write the function so unknown groups get false and REDACTED, and only named groups get more.

- Keep the mask and filter functions in a dedicated governance schema that only a small team can change. Whoever can edit the function controls the policy.

- Attach masks and filters in the same deployment that creates the table. A table that exists for one day without its mask is a table that served real data for one day.

- Treat dropping a filter or mask as a security change, not a cleanup. The moment it is dropped, everyone with SELECT sees the real rows and values.

- Test with real group memberships after every change. Your own admin view will always look fine.

![diagram 72-3](/assets/img/databricks-edu-series/diagram-72-3-safe-habits.svg)

Row filters and column masks will not fix a messy permission model. If everyone is in the admin group, there is nothing to filter. But on top of sane groups, they solve the oldest healthcare data problem there is: the same table, shared widely, without sharing everything in it.

If two teams queried your most sensitive table right now, would they each see only what they should, or would they both see everything because making copies was easier?
