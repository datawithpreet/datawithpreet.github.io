---
layout: daily-post
title: "Control who receives email notifications from your account (Beta)"
description: "Account admins can approve outside email domains and allow or block recipients for job, pipeline, and alert email. New recipients receive nothing until allowed, with no error at config time."
date: 2026-12-26
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "Control who receives email notifications from your account (Beta)"
---

Your job alerts can email anyone. From February 1, they can't.

Databricks added notification recipient controls in Beta on Dec 21. Account admins approve which outside email domains can receive job, pipeline, and alert email, and allow or block individual recipients.

Existing recipients keep receiving mail. Databricks pre-filled the approved domains and allowed every address already in use, including webmail.

New recipients are the trap. Until they are allowed, they sit in Needs review and receive nothing.

Worse, there is no error. Add an ineligible address and the UI, API, and Terraform all accept it. Databricks skips it silently at send time.

I work with healthcare data every day. A dashboard subscription sent to a personal inbox is a quiet leak path. This closes it.

The review window opens Jan 4. On Feb 1, 2027, the controls apply to every account, preview or not.

Who reviews your external notification recipients today, anyone?
