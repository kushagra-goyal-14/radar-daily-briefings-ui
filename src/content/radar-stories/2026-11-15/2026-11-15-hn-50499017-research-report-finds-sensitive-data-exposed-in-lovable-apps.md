---
story_id: story_332ce24e522043ed84ec39fad1e4ff30
authors:
  - armcat
date: 2026-11-15
generated_at: 2026-11-15T07:30:13.730Z
source: hn
section: security
tags:
  - lovable
  - data-exposure
  - access-control
  - supabase
  - ai-coding-platform
  - privacy-risk
title: Research report finds sensitive data exposed in Lovable apps
url: https://www.crissyfield.de/research/lovable-en
why_read: The findings highlight access-control review requirements for AI-built applications handling confidential data and the limits of automated checks.
status: released
source_published_at: 2026-11-14T17:43:10.000Z
hn_id: "50499017"
comments: https://news.ycombinator.com/item?id=50499017
interest_score: 9
utility_score: 8
novelty_score: 7
depth_score: 7
impact_score: 8
---

A Crissy Field research report analyzed 159,041 Lovable projects and found numerous cases where sensitive application data was accessible without login. The report describes exposed profiles, messages, sales records, identity-document details, contracts, invoices, and internal communications.

The investigation focused on Supabase integrations. Of 24,664 sites that sent Supabase records during initial loading, read-only follow-up requests found email addresses in 10,560 tables across 7,403 sites.

The report says the 30% figure is not a confirmed leak rate and that its Common Crawl sample is not representative. It recommends expert access-control reviews before confidential data is used.
