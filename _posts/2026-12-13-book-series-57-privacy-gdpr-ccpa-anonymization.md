---
layout: daily-post
title: "Privacy: collect less, mask more, design for deletion"
description: "GDPR and CCPA are the floor, not the design. Collect less, mask identifiers, anonymize where you can, and design for deletion from day one."
date: 2026-12-13
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Privacy: collect less, mask more, design for deletion](/assets/img/book-series/57-privacy-gdpr-ccpa-anonymization.svg)

The safest private data is the data you never collected.

That is the privacy lesson I keep coming back to in Chapter 10. GDPR and CCPA matter, and you need to know the rules where your users live. But rules are the floor, not the design. If a field has no real downstream use, do not ingest it just because the source system offers it.

When you do need sensitive data, shrink who can see it and how much they can see. Mask personal identifiers. Build views with only the columns a person needs. Use row and column controls. Anonymize or aggregate before analysis when identity adds nothing. And treat deletion and access requests as engineering work, not paperwork you scramble through later.

Privacy is also an ethics call. If a request to collect data makes you uncomfortable, say so early. Legally allowed and right are not always the same thing.

From my own work:

In healthcare, PHI sets the bar for me every day. Least-privilege access, masked fields where possible, audit trails, and a simple question before any new feed: do we actually need this to help the member, or are we just hoarding it?

The takeaway: collect less, mask more, and design for deletion from day one.
