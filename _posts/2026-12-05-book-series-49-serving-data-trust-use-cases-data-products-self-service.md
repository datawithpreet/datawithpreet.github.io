---
layout: daily-post
title: "Serving Data: Trust, Use Cases, Data Products, Self-Service"
description: "Serving data is where a pipeline gets judged. Trust comes first: build data products people act on, and match self-service to the person using it."
date: 2026-12-05
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Serving Data: Trust, Use Cases, Data Products, Self-Service](/assets/img/book-series/49-serving-data-trust-use-cases-data-products-self-service.svg)

Nobody cares how clean your pipeline is if nobody trusts the numbers coming out of it.

That's the first thing chapter 9 gets right about serving data. Serving isn't the last step — it's where the whole thing gets judged. A dashboard, a model, a report: each one is a product, and someone hires it to do a job. If it doesn't do that job, or if the numbers look wrong once, trust is gone. And trust takes forever to win back.

So before I build anything to serve, I ask two questions: what action will this data trigger, and who is taking that action? A dashboard nobody acts on is decoration.

Same with self-service. Handing everyone a self-serve tool sounds great until you watch an executive ignore it because they just wanted a clear dashboard, while your analyst was already writing SQL anyway. The tool has to fit the person, not the other way around.

From my own work:

Serving features for our $4M Medicaid churn model taught me this the hard way. The model was only as good as the definitions underneath it — who counts as a member, what counts as churn. The moment a number on a dashboard didn't match what the business believed, the questions stopped being about the model and started being about us. Now I lock definitions down in the model, not in someone's head.

The takeaway: serve data people can act on, and make sure they believe it first.

Day 49 of my read-through of Fundamentals of Data Engineering.
