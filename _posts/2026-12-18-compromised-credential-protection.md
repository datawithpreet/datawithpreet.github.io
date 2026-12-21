---
layout: daily-post
title: "Compromised credential protection for PATs and OAuth secrets"
description: "Compromised credential protection is on by default: Databricks watches for leaked PATs and OAuth secrets and can revoke them or strip high-risk scopes."
date: 2026-12-18
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Compromised credential protection for PATs and OAuth secrets"
---

A leaked Databricks token in a public repo can now be revoked before you even see it.

Compromised credential protection is on by default for your account and workspaces. Nothing to configure.

It covers personal access tokens for users and service principals, plus OAuth secrets for service principals.

Databricks watches for reported exposure, including through GitHub secret scanning, and for suspicious token use. If it finds a problem, it notifies you and can revoke the credential or remove high-risk scopes.

Yes, that can break jobs, BI tools, and integrations using that credential. That breakage is the point. A dead pipeline is better than a live leaked token.

But do not treat this as cover. No notice does not mean your credentials are safe. Detection cannot find everything.

In healthcare analytics, service principal tokens sit in CI, BI tools, and scripts. Scoped, short-lived OAuth credentials still matter. This is a backstop, not a cleanup plan.

When did you last audit the PATs still active in your workspace?
