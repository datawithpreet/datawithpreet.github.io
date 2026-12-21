---
layout: daily-post
title: "Zero-downtime deployments are now the default for new Databricks apps"
description: "New Databricks apps deploy with zero downtime by default. The old version keeps serving until the new one starts successfully."
date: 2026-12-20
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Zero-downtime deployments are now the default for new Databricks apps"
---

Your Databricks app no longer has to go down to go up.

Zero-downtime deployments are now the default for new Databricks apps. Existing apps can turn it on in Settings.

The current version keeps serving while the new one builds and starts. Traffic moves only after the new deployment starts successfully.

If the build or startup fails, the old version stays live. That alone removes a class of bad-deploy outages.

Two gotchas before you rely on it.

New apps do not get the pre-installed Python libraries. Declare every dependency in requirements.txt or pyproject.toml, or startup fails with ModuleNotFoundError.

Local files and in-memory data do not carry over. Persist state in Unity Catalog volumes, tables, or Lakebase.

And configure a health check if your app loads a model or warms a cache at startup. Without one, traffic can switch before the app is ready to respond.

In healthcare analytics, internal apps sit in front of real operational decisions. A failed deploy should never become a downtime event.

Have you turned this on for your existing Databricks apps yet?
