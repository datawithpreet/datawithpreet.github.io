---
layout: daily-post
title: "MCP Apps in Genie One"
description: "A custom MCP service can return an interactive MCP App that Genie One renders inline in chat, under your own credentials."
date: 2026-12-19
categories: [daily, databricks]
source_url: "https://docs.databricks.com/aws/en/release-notes/product/2026/december"
source_title: "MCP Apps in Genie One"
---

Genie One chat just stopped being text-only.

A custom MCP service can now return an MCP App. Genie One renders that interactive view inline in the conversation, below the tool call.

It loads under your own credentials. Each user authenticates individually, and OAuth tokens are not shared between users.

You can use the app right there. It can call tools on its own MCP server to load more data or take an action.

The catch matters. Approve the tool call, and the app can call any tool on that server without asking again. Your tool-approval settings do not apply to those calls.

In healthcare analytics, that is the line. Interactive internal tools inside chat are useful. An untrusted MCP server with open tool access is not.

Trusted servers only. Would you let an MCP app act inside your Genie One chat?
