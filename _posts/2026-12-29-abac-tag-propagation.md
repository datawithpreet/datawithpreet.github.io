---
layout: daily-post
title: "Attribute-based access control and tag propagation: label it once, protect it everywhere"
description: "ABAC in Unity Catalog: governed tags plus one catalog-level policy mask PII everywhere, and tag propagation carries the label downstream so derived tables stay protected."
date: 2026-12-29
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Attribute-based access control and tag propagation: label it once, protect it everywhere

Yesterday we talked about row filters and column masks attached to one table.

That works. Until you have fifty tables.

Picture a healthcare platform that grows the normal way. A members table in silver. A claims table built from it. A gold table for reporting. A view for the care team. Another view for finance. Every new table has an email column, a phone column, or a member ID copied from somewhere upstream.

Each one needs its own mask attached by hand. Miss one, and that table serves real values to everyone with SELECT. Nobody notices, because the query succeeds. That is the scary part. A missing mask does not throw an error. It just quietly gives away more than it should.

Attribute-based access control, or ABAC, flips the model. Instead of attaching a rule to every table, you label the data once and write one policy that follows the label.

The label is a governed tag. The policy is the rule. When a new table or column carries the tag, the policy applies automatically. Nobody has to remember to wire it up.

Start with the tag, because the word governed is doing real work here.

A normal tag is just a label anyone with permission can add, change, or remove. That is fine for discovery. It is dangerous for security, because the person who can remove the label can remove the protection.

A governed tag is defined at the account level, with controlled values and controlled permission to apply it. So sensitivity equals pii means the same thing in every catalog, and only authorised people can set or unset it. The tag becomes a signal you can trust a policy on.

![diagram 73-1](/assets/img/databricks-edu-series/diagram-73-1-tag-policy.svg)

Now the policy. This is one column mask policy attached at the catalog level. Read it slowly, because every clause has one job.

```sql
-- One policy. Every PII-tagged column in the catalog.
CREATE FUNCTION healthcare.governance.mask_pii(val STRING)
RETURNS STRING
RETURN '***';

CREATE POLICY mask_pii_columns
ON CATALOG healthcare
COLUMN MASK healthcare.governance.mask_pii
TO `account users` EXCEPT `pii-readers`
FOR TABLES
MATCH COLUMNS has_tag_value('sensitivity', 'pii') AS pii_col
ON COLUMN pii_col;
```

ON CATALOG healthcare sets the scope. The policy is evaluated for tables in that catalog and everything under it, so you attach it high instead of repeating it per schema.

TO account users EXCEPT pii-readers says who gets masked and who is exempt. Everyone is masked by default. Only the named group sees real values. Default to hidden, again.

MATCH COLUMNS has_tag_value is the heart of ABAC. The policy does not name a table or a column. It matches any column carrying sensitivity equals pii. Add a new gold table tomorrow, tag its email column, and the mask is already there. No new policy. No ticket. No forgotten step.

That is the difference from yesterday. Table-level masks answer, what does this table do. ABAC answers, what happens to PII anywhere in this catalog.

There is a second half to this, and it is the part people skip: tag propagation.

Tagging the source table is not enough, because data moves. Silver members becomes gold member_summary. The email column is copied, renamed, maybe hashed, maybe not. If the tag does not travel with the data, the derived table looks clean to the policy, and the mask never fires.

Tag propagation copies a governed tag from a source table or column to the tables and views derived from it, following lineage. Table tags propagate to derived tables. Column tags propagate to the corresponding derived column.

So the chain stays intact. Source email is tagged PII. The gold table built from it inherits the tag on that column. The existing ABAC policy matches it immediately, without anyone tagging the new column by hand first.

![diagram 73-2](/assets/img/databricks-edu-series/diagram-73-2-propagation.svg)

Two details decide whether this works or gives you false confidence.

First, propagation is per tag and off by default. You enable it for each governed tag individually. Turning on ABAC without enabling propagation for your sensitivity tag leaves the downstream gap wide open.

Second, column tags do not inherit from the parent table. Tagging a table as sensitive does not tag its columns. In a MATCH COLUMNS clause, has_tag checks tags set directly on the column only. If your policy matches columns, the column itself must carry the tag, directly or by propagation. A table-level label will not save you.

Conflicts are the third thing to plan for. A derived column can come from two sources with the same tag key and different values. One source says sensitivity equals pii. Another says sensitivity equals internal. Which wins?

Databricks lets you set a default propagation value for exactly this case. Set it to the most restrictive value. When in doubt, the derived data should be treated as more sensitive, not less. Failing closed is a design choice. Make it on purpose.

Now be honest about the limits, because ABAC is not magic.

ABAC only protects what is tagged. An untagged PII column in a new table is invisible to the policy. Tagging discipline at creation time still matters. Propagation helps downstream, but the source still has to be labelled correctly in the first place.

The policy is also only as good as the taxonomy. If three teams use three different values for the same idea, your policy matches one of them and misses the rest. Governed tags with controlled values exist to prevent exactly that drift. Use them, and keep the value list short.

And test as each group, the same as yesterday. Query as an account user and confirm you see the mask. Query as a pii-reader and confirm you see real values. Then create a derived table from a tagged source and confirm the tag arrived and the mask fired without manual tagging. That last test is the one that proves propagation, not just policy.

A few habits make this pattern hold up:

- Write policies at the catalog level, not per table. One rule that follows the label beats fifty rules that follow a checklist.

- Use governed tags for anything a policy depends on. Never base security on a label anyone can remove.

- Enable propagation for your sensitivity tags, and set the conflict default to the most restrictive value.

- Tag columns directly where policies match columns. Table tags do not flow down to columns on their own.

- Audit for untagged sensitive columns regularly. ABAC cannot protect data it cannot see.

![diagram 73-3](/assets/img/databricks-edu-series/diagram-73-3-habits.svg)

Row filters and column masks protect a table. ABAC and tag propagation protect a classification, wherever that data travels through bronze, silver, and gold. That is the shift: stop asking whether every table was wired up correctly, and start asking whether the label travelled with the data.

If someone built a gold table from your most sensitive silver table tonight, would the PII mask follow the email column on its own, or would it wait for a human to remember?
