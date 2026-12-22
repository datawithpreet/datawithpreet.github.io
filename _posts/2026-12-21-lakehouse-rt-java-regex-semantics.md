---
layout: daily-post
title: "Lakehouse//RT now uses Java regular expression semantics"
description: "Lakehouse//RT switched regex from RE2 to Java semantics to match Databricks SQL and Runtime. Lookarounds work now. Some old patterns break."
date: 2026-12-21
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Lakehouse//RT uses Java regular expression semantics (Public Preview)"
---

Same regex. Different answer. That is the bug nobody budgets for.

Lakehouse//RT now evaluates regular expressions with Java semantics, not RE2. Public Preview, rolling out gradually.

That matches Databricks SQL and Databricks Runtime. One pattern, one meaning, across all three.

Lookaheads, lookbehinds, and backreferences now run. They used to fail.

The flip side is real. Some RE2 patterns now error, like (?P<name>...) named groups. POSIX classes like [[:alpha:]] fail too. Rewrite them in Java syntax.

Some results change quietly. regexp_replace('xyz', '.*', 'abc') now returns abcabc, not abc. That one query also tells you which behavior your workspace has.

I parse messy healthcare text for a living. Claim notes, provider names, free-text fields. Regex differences between engines are exactly where silent data bugs hide.

Consistency across engines is worth more than extra syntax. But test your existing patterns before you trust them.

Have you ever had the same regex return different results in two engines?
