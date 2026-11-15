---
story_id: story_b0623f3fd60d4c28b0bae9a1b441eb1b
authors: []
date: 2026-11-15
generated_at: 2026-11-15T07:30:13.730Z
source: simon-willison
section: web-development
tags:
  - datasette-plugin
  - leaflet
  - openstreetmap-tiles
  - referrer-policy
  - strict-origin-when-cross-origin
title: datasette-leaflet 0.3 updates OpenStreetMap tile referrer policy
url: https://simonwillison.net/2026/Nov/13/datasette-leaflet
why_read: Datasette plugin authors can verify the request-level policy change needed for OpenStreetMap tile integration.
status: released
source_published_at: 2026-11-13T22:30:54.000Z
source_external_id: https://simonwillison.net/2026/Nov/13/datasette-leaflet/
source_adapter: atom
interest_score: 5
utility_score: 6
novelty_score: 6
depth_score: 5
impact_score: 3
---

datasette-leaflet 0.3 is a released update to the Datasette plugin that bundles Leaflet for use by other Datasette plugins. The release addresses OpenStreetMap tile-server referrer requirements.

Datasette table pages previously used the `Referrer-Policy: no-referrer` header, so tile requests lacked a referrer. The plugin now sets the policy on tile requests themselves to `strict-origin-when-cross-origin`, passing the host while omitting the full page path.

The change gives Datasette plugin authors a concrete compatibility adjustment for OpenStreetMap tiles. The supplied release note does not describe broader implementation details or effects beyond this request-level policy change.
