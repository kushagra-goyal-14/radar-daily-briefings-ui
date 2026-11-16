---
story_id: story_99686618ff4847acafeeeea89484bf63
authors: []
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: simon-willison
section: security
tags:
  - datasette
  - access-control
  - database-download
  - security-fix
title: Datasette 0.65.6 backports a database access-control security fix
url: https://simonwillison.net/2026/Nov/15/datasette-2
why_read: Operators using custom Datasette database routes should assess exposure and upgrade to the released version.
status: released
source_published_at: 2026-11-15T23:18:17.000Z
source_external_id: https://simonwillison.net/2026/Nov/15/datasette-2/
source_adapter: atom
interest_score: 7
utility_score: 8
novelty_score: 3
depth_score: 4
impact_score: 6
---

Datasette 0.65.6 is a released update containing a minor security fix backported from Datasette 1.0a43.

The release note describes a route-based access-control issue. When a database was registered with `add_database(db, name=..., route=...)` and the route differed from its name, an actor denied access could still download it from `/<route>.db`.

Datasette operators using custom database routes should review their configuration and upgrade to 0.65.6. The supplied release note does not explain the implementation, testing, or the full range of affected versions.
