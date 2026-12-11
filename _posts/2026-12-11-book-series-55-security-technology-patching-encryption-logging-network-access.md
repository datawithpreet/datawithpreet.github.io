---
layout: daily-post
title: "Security technology: patching, encryption, logging, and network access"
description: "Encryption alone won't save an open system. Patch, encrypt, log, monitor, and close every network door you cannot explain."
date: 2026-12-11
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Security technology: patching, encryption, logging, and network access](/assets/img/book-series/55-security-technology-patching-encryption-logging-network-access.svg)

Encryption will not save a system that is open to the whole internet.

That is the sharp point in this part of Chapter 10. The authors treat security technology as basics done consistently, not magic. Patch systems and dependencies before known holes get used. Encrypt data at rest and in transit. Log who accessed what, monitor for strange patterns, and alert early. And know exactly which ports and IPs are open, to whom, and why.

None of that sounds exciting. That is why it gets skipped. A public storage bucket, a database reachable from anywhere, an old library nobody updated — these are not advanced attacks. They are open doors, and attackers only need one of them.

From my own work:

In healthcare data, I think about this in layers. PHI should be encrypted wherever it sits and wherever it moves. Access should be logged so we can answer who saw what. Unused permissions should disappear. And no pipeline endpoint should be broader than the job needs.

The takeaway: security technology is mostly discipline. Patch it, encrypt it, watch it, and close every door you cannot explain.
