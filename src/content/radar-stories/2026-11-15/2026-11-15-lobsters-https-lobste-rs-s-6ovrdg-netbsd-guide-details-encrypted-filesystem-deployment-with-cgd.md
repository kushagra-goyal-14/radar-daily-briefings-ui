---
story_id: story_4ed137b2b2d04ebfbe26a60a8823f74a
authors:
  - netbsd.org via jaypatelani
date: 2026-11-15
generated_at: 2026-11-15T07:30:13.730Z
source: lobsters
section: infrastructure
tags:
  - netbsd
  - disk-encryption
  - cgd
  - encrypted-filesystems
  - filesystem-layout
  - threat-modeling
title: NetBSD guide details encrypted filesystem deployment with cgd
url: https://netbsd.org/~nia/disk-encrypt
why_read: The guide gives advanced NetBSD operators a concrete encrypted-filesystem layout while documenting boot, recovery, and filesystem tradeoffs.
status: released
source_published_at: 2026-11-15T05:30:28.000Z
source_external_id: https://lobste.rs/s/6ovrdg
source_adapter: rss
discussion: https://lobste.rs/s/6ovrdg/disk_encryption_on_netbsd_achieving
discussions:
  - source: lobsters
    url: https://lobste.rs/s/6ovrdg/disk_encryption_on_netbsd_achieving
interest_score: 7
utility_score: 8
novelty_score: 5
depth_score: 8
impact_score: 5
---

A NetBSD guide describes a released configuration for protecting data on systems that might be stolen or lost. It retains a small unencrypted root filesystem while moving sensitive directories onto encrypted storage managed by NetBSD’s cgd driver.

The procedure covers disklabel and GPT disk-wedge layouts, Argon2id-based key configuration, cipher choices including Adiantum and AES, inner partition metadata for password verification, filesystem creation, migration, symbolic links, and early boot mounting.

The approach addresses confidentiality rather than tamper-proofing. It also depends on unencrypted boot software and metadata, and the author warns that the guide may contain human errors.
