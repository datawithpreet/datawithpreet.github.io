---
layout: daily-post
title: "Cross-workspace access is now generally available"
description: "Cross-workspace access for serverless workloads is GA. Account admins set allow and deny rules between workspaces on a network policy, and both sides must agree."
date: 2026-12-28
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Cross-workspace access is now generally available"
---

Your workspaces can talk to each other now. Only the ones you name.

Cross-workspace access for serverless workloads went GA on Dec 28.

Account admins set allow and deny rules between workspaces on the Cross-workspace tab of a network policy.

- A request needs both sides to agree. Egress allow on the source policy. Ingress allow on the destination policy.

- Deny rules are checked first, at ingress only.

- Compatibility mode is still the default. Restricted access is opt-in, and it needs Enterprise tier, restricted egress, and dry run off on both sides.

- Serverless only. Classic compute is not governed. Cross-cloud is not supported.

I work with healthcare data every day. Dev, prod, and regulated workspaces should not all reach each other just because they sit in one account. This is the control that was missing.

One trap. Terraform does not support these settings. Update the policy through Terraform or REST without them and it resets to compatibility mode and deletes your rules.

How isolated are your workspaces today, by policy or by hope?
