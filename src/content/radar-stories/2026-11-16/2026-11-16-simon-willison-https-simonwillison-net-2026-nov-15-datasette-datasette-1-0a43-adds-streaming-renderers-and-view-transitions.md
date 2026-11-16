---
story_id: story_73840a9394874e9ab9efb0da29429304
authors: []
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: simon-willison
section: programming
tags:
  - datasette
  - streaming-renderers
  - response-stream
  - security-fixes
  - view-transitions
  - web-components
title: Datasette 1.0a43 adds streaming renderers and view transitions
url: https://simonwillison.net/2026/Nov/15/datasette
why_read: Datasette users and plugin authors can assess new streaming APIs, query-metadata exposure fixes, and browser-dependent navigation improvements.
status: released
source_published_at: 2026-11-15T23:20:27.000Z
source_external_id: https://simonwillison.net/2026/Nov/15/datasette/
source_adapter: atom
interest_score: 7
utility_score: 8
novelty_score: 7
depth_score: 7
impact_score: 6
---

Simon Willison has released Datasette 1.0a43, an open-source tool for exploring and publishing data. The release adds streaming output renderers, security fixes, and browser-oriented interface improvements.

Built-in TSV and CSV exports now use streaming. Plugins can register support for streaming every row through the new Response.stream() method. The row-page JSON representation was redesigned, and new copy-button and modal utilities were added.

One security fix addresses exposure of private stored-query titles and SQL without allowing execution. CSS multi-page view transitions make navigation feel more like an SPA, with support reported for Safari and Chrome; Firefox support remains prospective in the supplied note.
