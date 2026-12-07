---
layout: daily-post
title: "ML: What a Data Engineer Should Know — and the Ways to Serve Data"
description: "You don't need to be an ML expert to be a good data engineer — but you need to know enough to serve models data you can stand behind."
date: 2026-12-07
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![ML: What a Data Engineer Should Know — and the Ways to Serve Data](/assets/img/book-series/51-ml-what-a-data-engineer-should-know-ways-to-serve-data.svg)

Here's the thing nobody tells new data engineers: you don't need to be a machine learning expert. You need to understand ML just well enough to serve it honestly.

Chapter 9 lays out what that means. Know the difference between supervised and unsupervised, batch and online learning, and when deep learning is overkill — a simple model on good data often wins. Because every value a model sees gets turned into a number. If your features can't be encoded cleanly, the model is wrong before training even starts.

And serving that data is a choice, not a default. Files, databases, streaming, query federation, semantic layers, notebooks — each one fits a different consumer. A data scientist exploring in a notebook doesn't need the same pipe as a model scoring in real time. Pick by the use case, not by what's fashionable.

From my own work:

On the $4M Medicaid churn model, most of my time went to feature engineering — turning messy claims data into clean features the model could actually use. The model itself was the easy part. Getting the data right was the job.

The takeaway: you don't need to build models. You need to know enough about them to serve them data you can stand behind.

Day 51 of my read-through of Fundamentals of Data Engineering.
