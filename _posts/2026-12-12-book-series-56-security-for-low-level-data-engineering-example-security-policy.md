---
layout: daily-post
title: "Security for low-level data engineering, and a policy people will actually follow"
description: "A short security policy people follow, and why every library, node and cache under your pipeline is part of the security chain."
date: 2026-12-12
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Security for low-level data engineering, and a policy people will actually follow](/assets/img/book-series/56-security-for-low-level-data-engineering-example-security-policy.svg)

A security policy nobody reads protects nobody.

That is why I like the example policy in Chapter 10. It is short and practical. Use single sign-on with multifactor authentication. Never share passwords. Keep secrets out of code and in a secrets manager. Delete old credentials. Give people only the access the job needs. Manage devices so they can be wiped if lost. Share one window on a call, not your whole desktop. Keep your browser and operating system updated.

Then the book goes one level deeper. If you work in the guts of storage and processing, every library, storage system, compute node, memory and cache is part of the security chain. A flaw in some obscure logging library can undo access controls and encryption above it. No link gets a free pass.

That is also why the engineer closest to a system matters. You know its odd corners better than a central security team ever will. If you spot a hole, raise it and help fix it. Do not wait for someone else to find it.

From my own work:

In healthcare data, this is daily discipline for me. PHI means least-privilege access, secrets handled properly, dependencies patched, and audit trails I can actually answer questions from. And on calls, I share only what people need to see.

The takeaway: keep the policy short enough to follow, and treat every layer under your pipeline as part of security.
