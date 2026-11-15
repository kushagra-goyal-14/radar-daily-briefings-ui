---
story_id: story_3212509256eb4d78a437e1cfb9ee67d5
authors: []
date: 2026-11-15
generated_at: 2026-11-15T07:30:13.730Z
source: hugging-face-blog
section: ai
tags:
  - 3d-generation
  - fine-tuning
  - lora-adapters
  - trellis-2
  - hugging-face-jobs
  - geometry-evaluation
title: Hugging Face publishes TRELLIS.2 footwear fine-tuning guide
url: https://huggingface.co/blog/3d-lora-finetuning
why_read: The guide shows how to select trainable TRELLIS.2 components, run containerized jobs, and evaluate geometry adaptation on limited data.
status: released
source_published_at: 2026-11-12T00:00:00.000Z
source_external_id: https://huggingface.co/blog/3d-lora-finetuning
source_adapter: rss
interest_score: 8
utility_score: 9
novelty_score: 7
depth_score: 9
impact_score: 6
---

Hugging Face has published a guide, scripts, and containers for fine-tuning TRELLIS.2 on custom 3D assets. The documented experiment adapts the model for footwear geometry using LoRA adapters.

The workflow preprocesses meshes into TRELLIS.2 latent representations, renders 16 conditioning views per object, and trains separate adapters for the sparse-structure and shape flow DiTs. The texture flow DiT remains frozen because the dataset lacks separate material maps.

Using 188 footwear objects from Google Scanned Objects, with nine held out, the guide reports higher F-score and normal consistency and lower Chamfer distance with both adapters. These results come from a narrow dataset and limited evaluation set.
