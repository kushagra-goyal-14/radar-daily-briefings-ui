---
story_id: story_375568d757c347f08131154b66daa64d
authors:
  - iter.ca via pgr0ss
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: lobsters
section: security
tags:
  - universal-xss
  - ublock-origin
  - browser-extension-security
  - trusted-filter-injection
  - firefox-mv2
  - element-picker
title: uBlock Origin fixes website-driven universal XSS
url: https://iter.ca/post/ubo-uxss
why_read: Security engineers can understand the extension-origin attack chain and the message-authentication control used in the fix.
status: fixed
source_published_at: 2026-11-16T05:12:27.000Z
source_external_id: https://lobste.rs/s/x0ykkw
source_adapter: rss
discussion: https://lobste.rs/s/x0ykkw/universal_xss_ublock_origin_from_website
discussions:
  - source: lobsters
    url: https://lobste.rs/s/x0ykkw/universal_xss_ublock_origin_from_website
interest_score: 9
utility_score: 8
novelty_score: 8
depth_score: 9
impact_score: 8
---

A technical writeup describes a fixed universal XSS in uBlock Origin’s Firefox MV2 version. A malicious website could use the extension’s element picker to add arbitrary trusted filters, according to the author.

The attack involved discovering the extension’s internal UUID, embedding the web-accessible picker in an iframe, and sending crafted messages through a MessageChannel. A newline in a controlled option field could inject a trusted scriptlet filter. The website could then overlay or hide the iframe to induce a click.

Trusted filters could execute JavaScript in other sites’ contexts. One described fix authenticates picker messages with a secret passed by the content script; the supplied evidence gives no fixed version.
