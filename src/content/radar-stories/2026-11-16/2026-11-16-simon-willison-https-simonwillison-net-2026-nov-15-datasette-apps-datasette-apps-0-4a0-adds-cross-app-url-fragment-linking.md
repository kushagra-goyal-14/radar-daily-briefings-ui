---
story_id: story_a5861e18cc7942849f4e25a2f3af187c
authors: []
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: simon-willison
section: web-development
tags:
  - datasette-apps
  - sandboxed-javascript
  - sql-applications
  - url-fragments
  - cross-app-linking
  - datasette-agent
title: datasette-apps 0.4a0 adds cross-app URL fragment linking
url: https://simonwillison.net/2026/Nov/15/datasette-apps
why_read: The release enables record-focused and search applications to share navigation through URL fragments and Datasette Agent integration.
status: released
source_published_at: 2026-11-15T04:02:45.000Z
source_external_id: https://simonwillison.net/2026/Nov/15/datasette-apps/
source_adapter: atom
interest_score: 6
utility_score: 7
novelty_score: 7
depth_score: 5
impact_score: 5
---

datasette-apps 0.4a0 adds URL-fragment linking for sandboxed HTML and JavaScript applications that run inside Datasette. The release describes these apps as capable of running SQL queries against Datasette data.

With the new support, an app can read and use fragments from its URL. Supported URL schemes are also reported to Datasette Agent, which can help write applications that link to one another.

The documented use case separates record search from record details: one app finds records and links to representations in another. The supplied announcement does not include implementation details, performance data, or compatibility results.
