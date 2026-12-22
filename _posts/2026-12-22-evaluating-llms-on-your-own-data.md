---
layout: daily-post
title: "Evaluating LLMs on your own data: \"it looks good\" is not a test"
description: "Evaluating LLMs on Databricks with MLflow: build an evaluation set from your own questions, mix deterministic scorers with LLM-as-judge, calibrate the judge, and rerun on every change."
date: 2026-12-22
categories: [daily, databricks-edu-series]
---

*Part of my daily Databricks series — the hardest topics, explained simply. Also published on [Substack](https://masterdataengineering.substack.com/) and in my LinkedIn newsletter, Master Data Engineering.*

Part of my daily Databricks series — the hardest topics, explained simply.

Evaluating LLMs on your own data: "it looks good" is not a test

Picture a team shipping an AI assistant over its own documents.

Someone asks it five friendly questions in a demo. The answers read well. The tone is confident, the formatting is clean, and everyone nods. The assistant goes live.

Then real users ask real questions. Some answers are wrong in ways nobody catches for weeks, because the answers still read well. Fluent and correct are two different things, and a language model is very good at the first one.

That gap is the whole subject of evaluation. "It looks good" is not a test. It is a vibe, and vibes do not survive contact with production.

![diagram 66-1](/assets/img/databricks-edu-series/diagram-66-1-fluent-vs-correct.svg)

Start with why the usual shortcuts fail.

Public benchmarks tell you how a model does on someone else's questions. They say almost nothing about your documents, your terminology, your users, or the questions that actually matter to your business.

A model can top a public leaderboard and still fail on your policy documents, because your documents use internal names, your questions are phrased the way your users phrase them, and your correct answers live in passages the model has never seen.

So the evaluation set has to come from your own data. That is not optional polish. It is the only measurement that describes the system you are actually shipping.

The good news is that a useful evaluation set is smaller than people fear.

You do not need thousands of examples to start. You need a set of representative questions with known-good answers, covering the cases you care about: the common questions, the tricky ones, the ones where a wrong answer is expensive, and the ones the system should refuse or escalate instead of guessing.

Where do those questions come from? Real user questions if you have them, support tickets, search logs, and the questions your subject-matter experts already answer every week. Synthetic questions generated from your documents can fill gaps, but a human should check them, because a generated question with a wrong expected answer teaches your evaluation to reward the wrong thing.

Each example needs two things: the input, and what a good output looks like. For a question-answering system, that usually means the expected answer, or at least the facts the answer must contain and the claims it must not make.

![diagram 66-2](/assets/img/databricks-edu-series/diagram-66-2-eval-set.svg)

Once the set exists, you need scorers. A scorer is just a rule that grades an output.

Some scorers are simple and deterministic. Did the answer cite a source? Did it stay within the allowed format? Did it mention the required disclaimer? Did it avoid the forbidden claim? These are cheap, fast, and they never get tired or change their mind.

Other qualities need judgement. Is this answer correct given the expected answer? Is it relevant to the question that was asked? Is it grounded in the retrieved passages, or did the model invent a detail that sounds plausible?

That is where LLM-as-judge comes in. A second model grades the first model's output against a rubric. On Databricks, MLflow's GenAI evaluation gives you built-in scorers for things like correctness and relevance, and lets you write custom scorers for your own rules.

Here is the shape of it.

```python
import mlflow
from mlflow.genai.scorers import Correctness, RelevanceToQuery

eval_dataset = [
    {
        "inputs": {"question": "What is the claim filing deadline?"},
        "expectations": {
            "expected_response": "Claims must be filed within 90 days."
        },
    },
    # More questions your users actually ask, with known-good answers.
]

results = mlflow.genai.evaluate(
    data=eval_dataset,
    predict_fn=answer_question,
    scorers=[Correctness(), RelevanceToQuery()],
)
```

Notice what this gives you that a demo never does. Every question gets a score. Every run is recorded. When you change the prompt, the model, the chunking, or the retrieval settings, you rerun the same set and compare numbers instead of impressions.

That comparison is the real product. Evaluation is not a grade you frame. It is a regression test for a system whose behaviour changes every time you touch any part of it.

And you will touch parts of it constantly. A new model version. A tweaked prompt. A different embedding model. Each change can fix three questions and quietly break five others. Without a fixed evaluation set, you will only ever hear about the three it fixed.

Now, LLM-as-judge has a catch, and pretending otherwise is how teams fool themselves.

The judge is also a language model. It can be lenient, inconsistent, or biased toward long, confident answers. A judge that has never been checked against human judgement is just a second opinion from someone who also was not in the room.

So calibrate it. Have humans grade a sample of outputs, compare the judge's grades with the humans', and tighten the rubric where they disagree. The judge earns trust the same way the system does: by being measured.

Human review does not disappear in this setup. It moves to where it matters most: building the evaluation set, checking the judge, and reading the failures the scores flag.

A few practical rules make this work in real teams.

- Build the evaluation set from your own questions and documents. Public benchmarks measure someone else's system, not yours.

- Start small and representative. Common questions, hard questions, expensive mistakes, and questions the system should not answer at all.

- Mix scorer types. Deterministic checks for format, citations, and forbidden claims; LLM judges for correctness, relevance, and groundedness.

- Calibrate the judge against human grades. An uncalibrated judge is an opinion, not a measurement.

- Rerun the same set on every change. Prompt, model, chunking, retrieval — if it can change behaviour, it gets evaluated before it ships.

- Read the failures, not just the average. A rising average can hide the one category of question that is getting worse.

![diagram 66-3](/assets/img/databricks-edu-series/diagram-66-3-rules.svg)

That last rule deserves emphasis, because averages lie politely.

A system can score well overall while failing every question about one product, one policy, or one user group. Slice the results by category and the failure becomes obvious. Look only at the headline number and it stays invisible until a user finds it for you.

The same applies over time. Evaluation is not a launch gate you pass once. Documents change, users change, models get updated underneath you. A set you rerun on a schedule catches drift while it is still a number on a dashboard, not a complaint in an inbox.

The honest summary is simple. Databricks gives you the machinery: MLflow evaluation, built-in and custom scorers, and tracked runs you can compare. That part is solved.

What is not solved for you is the judgement: which questions represent your users, what a good answer must contain, and whether your judge agrees with your humans. That work is yours, and it is the difference between shipping an assistant and shipping a demo.

So before your team calls the next version better, ask the plain question.

Better on which questions, measured how, and compared with what?
