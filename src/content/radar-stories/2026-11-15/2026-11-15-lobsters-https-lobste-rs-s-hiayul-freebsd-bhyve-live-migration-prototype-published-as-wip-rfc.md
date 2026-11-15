---
story_id: story_492918008d874717857cca92996736ef
authors:
  - gyptazy.com via fuzzy
date: 2026-11-15
generated_at: 2026-11-15T07:30:13.730Z
source: lobsters
section: infrastructure
tags:
  - freebsd
  - bhyve
  - live-migration
  - virtualization
  - dirty-page-tracking
  - pre-copy-migration
title: FreeBSD bhyve live-migration prototype published as WIP RFC
url: https://gyptazy.com/blog/freebsd-bhyve-live-migration-support-rfc
why_read: It gives FreeBSD virtualization engineers concrete migration mechanics, observed downtime, failure behavior, and blockers before upstream evaluation.
status: proposed
source_published_at: 2026-11-15T06:44:44.000Z
source_external_id: https://lobste.rs/s/hiayul
source_adapter: rss
discussion: https://lobste.rs/s/hiayul/freebsd_bhyve_live_migration_moving_vms
discussions:
  - source: lobsters
    url: https://lobste.rs/s/hiayul/freebsd_bhyve_live_migration_moving_vms
interest_score: 8
utility_score: 8
novelty_score: 8
depth_score: 9
impact_score: 6
---

A WIP RFC presents a first working implementation of live migration for amd64 bhyve guests on FreeBSD 15.1. A running guest can move between two hosts over TCP, with only a final stop-and-copy pause. The work remains a proposal rather than an upstreamed or production-supported feature.

The implementation builds on experimental BHYVE_SNAPSHOT support, adding kernel dirty-page tracking and migration protocol support in bhyve and bhyvectl. It pre-copies memory, transfers remaining dirty pages after pausing the guest, restores vCPU, kernel, device, and snapshot state, then uses a commit message before destination startup.

Reported downtime for a slowly dirtying 512 MiB guest was roughly 138–171 ms. The RFC still identifies correctness, compatibility, transport security, storage, networking, and test-coverage requirements.
