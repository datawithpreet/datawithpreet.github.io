---
layout: daily-post
title: "Restrict workspace admins across every workspace in an account"
description: "Account admins can now set RestrictWorkspaceAdmins once for every workspace, including new ones. The catch: the account value replaces all three fields everywhere."
date: 2026-12-25
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Restrict workspace admins across every workspace in an account"
---

One setting. Every workspace. Including the ones that do not exist yet.

That is the Dec 22 change to RestrictWorkspaceAdmins. Account admins can now set it at the account level, and it applies to every workspace in the account.

Before this, you configured it workspace by workspace. New workspace, new chance to forget.

It caps three things. Workspace admins cannot hand job, query, or legacy alert ownership to someone else. They cannot create PATs for service principals they lack the Service Principal User role on. And they can be blocked from creating governed tags and domains, both Public Preview fields.

Read the fine print before you patch it. The account value replaces all three fields everywhere. Set status to ALLOW_ALL by accident and a stricter workspace quietly loosens.

Also remove it from workspace-level Terraform or scripts first. Those updates will fail while the account value is in effect.

I work with healthcare data every day. Least privilege that covers tomorrow's workspace, not just today's, is the right default.

Worth doing. Just audit every workspace first.

Who sets your workspace admin baseline today, each team or one account owner?
