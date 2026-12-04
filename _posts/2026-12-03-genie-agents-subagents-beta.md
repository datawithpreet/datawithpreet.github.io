---
layout: daily-post
title: "Genie Agents can now use other Genie Agents as subagents (Beta)"
description: "Genie Agents can now attach other Genie Agents as subagents in Beta, so one parent agent answers questions across domains and folds the answers into a single response."
date: 2026-12-03
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "December 2026 — Databricks platform release notes"
---

Stop building one mega-agent. Build a team instead.

Genie Agents can now use other Genie Agents as subagents, in Beta. One parent agent answers questions across several data domains by delegating to specialist agents underneath it.

In Agent mode, the parent decides which subagents can help. It asks them, then folds their answers, tables, and charts into a single response. Up to 50 subagents per parent, nested up to five levels deep.

This is the setup I have been waiting for. Most teams built a separate Genie Agent per domain. Claims has one. Quality has one. Ops has one. Users had to know which one to open. Now one entry point routes across all of them, and you do not rebuild anything.

Governance carries over. Each subagent only queries its own attached sources, and access is still evaluated against the end user's own Unity Catalog permissions. A workspace admin turns on the Subagents in Genie Agents preview to try it.

Where would a parent agent save your users from picking the wrong agent?
