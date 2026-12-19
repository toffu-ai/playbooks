---
id: posthog-funnel-analysis
title: PostHog Signup Funnel Analysis
description: "Pull 30 days of funnel conversion per step from PostHog, rank the steps by drop-off, and break the worst one down by source, plan and device."
tags:
  - analytics
  - conversions
  - posthog
author:
  name: Toffu
  pic_url: /toffu-logo.png
  profile_url: https://toffu.ai
tools:
  - PostHog
  - Google Sheets
---

1. Connect PostHog through its MCP server (AI Settings, then MCP Servers) if it is not connected yet
2. List available event types and identify the steps in your signup or onboarding funnel
3. Pull funnel conversion rates for each step over the past 30 days
4. Rank steps by drop-off rate to find the biggest leaks
5. Break down the worst-performing step by user properties (source, plan, device)
6. Summarize findings and top hypotheses for improving conversion
