---
story_id: story_983f260c1af84d928de0ad270e56e830
authors: []
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: hugging-face-blog
section: ai
tags:
  - xybench
  - llm-evaluation
  - benchmark-dataset
  - misconception-identification
  - intent-understanding
title: Ai2 releases XYBench benchmark for mistaken user assumptions
url: https://huggingface.co/blog/allenai/xybench
why_read: XYBench separates literal compliance from goal-directed assistance, giving engineers metrics for evaluating intent handling in prompts and model training.
status: released
source_published_at: 2026-11-13T17:02:35.000Z
source_external_id: https://huggingface.co/blog/allenai/xybench
source_adapter: rss
interest_score: 8
utility_score: 7
novelty_score: 8
depth_score: 9
impact_score: 7
---

Ai2 has released XYBench, a benchmark of 8,115 questions designed to test whether AI assistants recognize mistaken assumptions and address users’ underlying goals. The dataset covers programming and everyday activities, including cooking and home repair.

XYBench measures whether responses solve the stated request or inferred goal, which aspect they emphasize, and whether they discourage the mistaken approach. The article reports that five evaluated models more often addressed stated requests than underlying goals and primarily focused on the underlying goal in only 35–41% of Stack Overflow responses.

The benchmark also reports a gap between model-written answers and human references on misconception identification. It currently covers English-language, mainly procedural queries.
