---
layout: daily-post
title: "Serverless Private Git is now generally available"
description: "Serverless Private Git is GA: Git folders reach a private Git server over PrivateLink with on-demand serverless compute, so the always-on Git proxy cluster can be paused."
date: 2026-12-11
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Serverless Private Git is now generally available"
---

Keeping a cluster running just so Git folders can pull is a strange tax.

Serverless Private Git is now generally available. That tax is now optional.

It connects Git folders to a private Git server, one the internet cannot reach, using serverless compute over PrivateLink.

Compute spins up only when a Git request arrives. No proxy cluster sitting warm all day for a few clones and pulls.

It is off by default. A workspace admin turns it on, and the setup is real network work: VPC endpoint service, network load balancer, private endpoint rules in the NCC.

Once it is on, it takes precedence over the classic Git proxy. The docs say to pause that cluster after setup.

In healthcare, Git often lives inside the network for good reason. This removes the always-on compute without opening the server up. Worth trying if your proxy cluster exists only for Git.

Is a proxy cluster still running in your workspace just for Git?
