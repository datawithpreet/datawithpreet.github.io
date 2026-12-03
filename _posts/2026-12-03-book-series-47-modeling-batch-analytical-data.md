---
layout: daily-post
title: "Modeling Batch Analytical Data"
description: "Inmon, Kimball, Data Vault, or a wide table — the right batch data model is the one that matches how your team actually asks questions."
date: 2026-12-03
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Modeling Batch Analytical Data](/assets/img/book-series/47-modeling-batch-analytical-data.svg)

The Inmon vs Kimball debate is the wrong argument. No dashboard ever cared which school you picked.

The chapter lays out the three big approaches to modeling batch data. Inmon builds one normalized warehouse, a single source of truth, then serves each department through its own data mart. Kimball flips it: model the question directly, with a fact table of numbers at the center and dimension tables around it, the what, where, and when of each event. Data Vault is built for source systems that keep changing — hubs hold the business keys, links hold the relationships, satellites hold the details.

My take: pick the model that matches how your team actually asks questions. A star schema wins most of the time because people ask "how much, by whom, by when" — and that is exactly what facts and dimensions are.

From my own work:

On our churn model, the claims warehouse was heavily normalized, which was right for keeping one clean version of the truth. But nobody could answer a question without five joins. So we built a star on top of it: one row per claim line as the fact, with member, date, and provider as dimensions. The questions the business actually asked suddenly took one simple query.

The takeaway: model for the questions, not for the theory. The warehouse keeps the truth; the star schema makes it usable.

Day 47 of my read-through of Fundamentals of Data Engineering.
