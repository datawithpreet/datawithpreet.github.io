---
layout: daily-post
title: "Analytics: Business, Operational, Embedded"
description: "Business, operational, and embedded analytics serve different clocks. Before you serve data, ask what action it triggers — and how fast."
date: 2026-12-06
categories: [book-series]
---

*Part of my daily series on Fundamentals of Data Engineering by Joe Reis and Matt Housley — [read the whole series](/book-series/).*

![Analytics: Business, Operational, Embedded](/assets/img/book-series/50-analytics-business-operational-embedded.svg)

Every dashboard I've built falls into one of three buckets, and mixing them up wastes good data.

Chapter 9 lays it out cleanly: business analytics, operational analytics, and embedded analytics. Business analytics is the long view — dashboards for strategic calls. Operational analytics is the opposite: real-time data that triggers action now. And embedded analytics hands the numbers to the end user, inside the product itself.

The line that stuck with me: business analytics is about actionable insights, operational analytics is about immediate action. The difference is time. A monthly trend doesn't need to update every second — but a fraud alert does, and a batch refresh is useless there.

Real-time data without an action attached is just noise. If nobody knows what to do when the number moves, you haven't built analytics — you've built a distraction.

From my own work:

On the $4M Medicaid churn model, the business side was the monthly dashboards — who is churning, which segments, what changed. The operational side was different: fresh claims landing daily, and the team needing to know which members to reach out to now, not next month. Same data, two clocks — once we split them, both got better.

The takeaway: before you serve any data, ask what action it triggers and how fast. That answer tells you which kind of analytics you're building.

Day 50 of my read-through of Fundamentals of Data Engineering.
