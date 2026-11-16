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
  - supabase
  - access-control
  - data-exposure
  - common-crawl
  - ai-coding-platform
title: Investigation finds sensitive data exposed across Lovable applications
url: https://www.crissyfield.de/research/lovable-en
why_read: Engineers can use the study’s access-control findings and sampling caveats to prioritize security reviews before deploying sensitive application data.
status: released
source_published_at: 2026-11-14T17:43:10.000Z
hn_id: "50499017"
comments: https://news.ycombinator.com/item?id=50499017
interest_score: 8
utility_score: 8
novelty_score: 7
depth_score: 8
impact_score: 8
---

A Crissy Field investigation analyzed 159,041 Lovable projects from December 2025 to September 2026 and reported widespread exposure of sensitive data in applications using Supabase.

Of 24,664 sites that sent Supabase records without login, additional read-only requests found email-containing records in 7,403 sites. Reported examples included more than 200,000 chat messages, passport details, profiles, contracts, invoices, and internal communications.

The report says the sample is not representative and that its 30% figure is not a confirmed leak rate. It recommends expert review of access permissions, interfaces, and account separation before applications handle confidential data.
