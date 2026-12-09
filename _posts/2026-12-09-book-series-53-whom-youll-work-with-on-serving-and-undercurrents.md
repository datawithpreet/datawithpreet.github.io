---
layout: daily-post
title: "Whom You'll Work With on Serving and the Undercurrents"
description: "Serving is where analysts, scientists, ML engineers and the business all show up — and where security, trust and feedback come to a head."
date: 2026-12-09
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Whom You'll Work With on Serving and the Undercurrents](/assets/img/book-series/53-whom-youll-work-with-on-serving-and-undercurrents.svg)

Serving is the stage where everyone suddenly has an opinion about your data.

Chapter 9 closes with the people side of serving: analysts, data scientists, ML engineers, managers, executives. The book makes a distinction I think matters. A data engineer is in a support role here. I supply the data for the report. I don't own how someone interprets it. I own whether it's trustworthy.

That's why the undercurrents — security, data management, DataOps, architecture, orchestration, software engineering — all come to a head here. Serving is the widest security surface in the lifecycle, because this is where data meets people. Least privilege stops being theory: give each person and system only what they need, keep access read-only where you can, and kill the report nobody opens. An unused data product is just a vulnerability sitting around.

Serving also talks back. User feedback shows you what you missed earlier in the lifecycle. That loop isn't a failure. It's the point.

From my own work:

Serving features to the $4M Medicaid churn model and building dashboards for the business taught me this fast. Pipeline logs told me the jobs ran. Questions from the people using the data told me whether the data was actually right. Those are two very different things.

The takeaway: you don't own the answer. You own whether people can trust the data behind it.

Day 53 of my read-through of Fundamentals of Data Engineering.
