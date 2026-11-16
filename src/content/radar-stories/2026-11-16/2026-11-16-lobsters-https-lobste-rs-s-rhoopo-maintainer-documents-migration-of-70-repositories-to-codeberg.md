---
story_id: story_df3284cd8c334a3d9e401faa2c3604ab
authors:
  - yorickpeterse.com by yorickpeterse
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: lobsters
section: open-source
tags:
  - codeberg-migration
  - repository-migration
  - forgejo-actions
  - ci-runners
  - self-hosting
  - storage-quotas
title: Maintainer documents migration of 70+ repositories to Codeberg
url: https://yorickpeterse.com/articles/migrating-from-github-to-codeberg
why_read: The migration details expose concrete operational tradeoffs for maintainers evaluating Codeberg and Forgejo as GitHub alternatives.
status: released
source_published_at: 2026-11-16T05:10:34.000Z
source_external_id: https://lobste.rs/s/rhoopo
source_adapter: rss
discussion: https://lobste.rs/s/rhoopo/migrating_from_github_codeberg
discussions:
  - source: lobsters
    url: https://lobste.rs/s/rhoopo/migrating_from_github_codeberg
interest_score: 8
utility_score: 8
novelty_score: 7
depth_score: 8
impact_score: 6
---

Yorick Peterse documents migrating actively maintained personal and Inko repositories from GitHub to Codeberg, covering more than 70 repositories. The migration also replaced GitHub Actions with Forgejo Actions and introduced self-hosted runners.

The account describes importer limitations, including missing user mapping and unsupported GitHub issue types. Codeberg's shared runners were considered too constrained for the workload, so Peterse used an M1 Mac Mini and AMD64 hardware for multi-platform and multi-architecture testing. Buildah was used for container images because nested Podman or Docker builds were unavailable on shared runners.

Peterse reports slower service performance, recent outages, and restrictive storage quotas. The Inko organisation therefore continued using GitHub's container registry for some images while awaiting a quota response.
