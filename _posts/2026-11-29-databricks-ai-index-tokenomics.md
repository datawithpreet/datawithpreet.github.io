---
layout: daily-post
title: "Introducing the Databricks AI Index: the state of enterprise AI tokenomics"
description: "Same 89.1% task success, $0.05 vs $1.62 per task: the Databricks AI Index shows token price is the wrong number to pick a model by."
date: 2026-11-29
categories: [daily, databricks]
source_url: "https://www.databricks.com/blog/introducing-databricks-ai-index-state-enterprise-ai-tokenomics"
source_title: "Introducing the Databricks AI Index: The state of enterprise AI tokenomics"
---

Token price is the wrong number to pick a model by.

Databricks made its model evaluation suite public as the Databricks AI Index. Updated weekly, it draws on anonymized usage from 10,000+ companies on Unity Gateway, plus coding-agent benchmarks on real Databricks engineering work.

GPT-6 Luna and Claude Opus 5.5 both scored 89.1% task success. Luna averaged $0.05 per finished task. Opus 5.5 averaged $1.62. Same result, roughly 32x the cost.

Cost per task is turns, retries, and long outputs, not token price. Gemini 3.8 Flash has a low token price and still averaged $11.97 per task, after 140 turns.

Claude Fable 5.1 leads the benchmark at 96.0% success for $7.47 a task. Muse Wonder scores 94.9% at $1.53. That last 1.1 points costs nearly 5x.

Multi-AI is now the norm. In July, 64% of Unity Gateway enterprises used one provider. By November 2, that was 28%. Open-weight token share went from 7.3% to 30.9% in under four months.

This is how I want to run agents in a governed lakehouse. Route routine work to the cheap model, keep the premium one for work that needs it, and measure cost per finished task on your own workloads.
