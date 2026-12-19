---
story_id: story_a14f589970f144f789bd2d88f3971c1c
authors: []
date: 2026-12-19
generated_at: 2026-12-19T13:09:54.901Z
source: simon-willison
section: programming
tags:
  - datasette
  - open-data
  - data-import
  - socrata
  - datasette-plugins
  - csv-json-import
title: Datasette adds plugins for open-data search and URL imports
url: https://simonwillison.net/2026/Dec/18/search-open-data-portals
why_read: Datasette users gain a documented workflow for discovering public data and importing it into queryable tables.
status: released
source_published_at: 2026-12-18T21:31:00.000Z
source_external_id: https://simonwillison.net/2026/Dec/18/search-open-data-portals/
source_adapter: atom
interest_score: 6
utility_score: 7
novelty_score: 6
depth_score: 4
impact_score: 5
---

A Datasette Advent post introduces two plugins for working with public data. `datasette-import-from-url` provides a UI for importing CSV, TSV, and JSON data from a supplied URL, while `datasette-open-data-search` searches Socrata government open-data portals.

The search plugin finds URLs to data and pre-populates the import form, connecting portal discovery with table creation. The post says both plugins can be tried directly in Datasette Lite in a browser.

This gives Datasette users a straightforward open-data import workflow. The supplied evidence does not describe the plugins’ architecture, constraints, or performance.
