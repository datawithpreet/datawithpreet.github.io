---
layout: daily-post
title: "Data Modeling — Concepts, Conceptual, Logical, Physical, and Normalization"
description: "Data modeling is the step most teams skip — and the reason dashboards disagree. Conceptual, logical, physical models, grain, and normalization, in plain words."
date: 2026-12-02
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Data Modeling — Concepts, Conceptual, Logical, Physical, and Normalization](/assets/img/book-series/46-data-modeling-concepts-conceptual-logical-physical-normalization.svg)

Data modeling is the most skipped step in data engineering. It's also why half your dashboards disagree with each other.

The book's point is simple: a data model is a decision about what your data means, made before you build anything. It moves in three layers. The conceptual model is the business logic — what counts as a customer, an order, a claim. The logical model adds the detail — keys, types, relationships. The physical model is the actual tables in your warehouse.

Two ideas from the chapter I keep coming back to. First, grain: model at the finest grain you can, because you can always roll it up later, but you can never recover detail you threw away. Second, normalization: don't repeat yourself in your tables. One fact, one place. When a value changes, it should change in exactly one spot.

From my own work:

In healthcare claims data, "member" meant something different to every team. For our churn model, whether someone counted as an active member depended on a definition that lived nowhere. We modeled claims at the finest grain we had, one row per claim line, so we could roll up to member-month however the question needed. The model only started behaving once the definitions were written down.

The takeaway: if two teams can't agree on what a customer is, no pipeline will fix that. Model first, build second.

Day 46 of my read-through of Fundamentals of Data Engineering.
