---
layout: daily-post
title: "Security Starts With People, Not Tools"
description: "Security starts with people and processes, not tools: collect less, grant least privilege, verify requests, and test your backups."
date: 2026-12-10
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Security Starts With People, Not Tools](/assets/img/book-series/54-security-people-and-processes-least-privilege-backups.svg)

The best way to protect sensitive data is to never collect it in the first place.

Chapter 10 starts there. Security begins with people, then processes, then technology — in that order. We usually do it backwards: buy a tool, write a policy nobody reads, call it secure.

The authors push two habits I like. Think negatively on purpose: ask how a pipeline could leak and who could misuse it. And stay a little paranoid. If someone asks for credentials, slow down and verify, even if it looks internal. A two-minute check is cheaper than a breach.

Then make it a process, not theatre. Least privilege means a person or a service account gets only the access needed for the job, only for as long as it's needed. In the cloud, the vendor secures the hardware. Your configuration and access are still yours. And back up your data — then actually test restoring it. A backup you've never restored is a hope, not a plan.

From my own work:

In healthcare, this is daily life. PHI doesn't need to be in every table and dashboard. Mask what people don't need, limit who sees the rest, audit who did. Most of my security work is not fancy tooling. It's removing access, removing fields, and asking: do we actually need this data?

The takeaway: collect less, grant less, verify more. That is security as a habit, not a checkbox.
