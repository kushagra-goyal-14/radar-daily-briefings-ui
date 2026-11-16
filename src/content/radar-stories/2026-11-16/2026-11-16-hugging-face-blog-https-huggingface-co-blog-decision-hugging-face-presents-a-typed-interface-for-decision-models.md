---
story_id: story_77fec7ee93674a639d6b1b4482260d7f
authors: []
date: 2026-11-16
generated_at: 2026-11-16T07:30:25.156Z
source: hugging-face-blog
section: ai
tags:
  - decision-models
  - structured-prediction
  - probabilistic-classification
  - zero-shot-classification
  - transformers
  - typed-decisions
title: Hugging Face presents a typed interface for decision models
url: https://huggingface.co/blog/decision
why_read: Engineers can compare decision-model interfaces with classification and structured generation when designing probabilistic application control flows.
status: released
source_published_at: 2026-11-10T00:00:00.000Z
source_external_id: https://huggingface.co/blog/decision
source_adapter: rss
interest_score: 8
utility_score: 8
novelty_score: 7
depth_score: 8
impact_score: 7
---

Hugging Face presents decision models as a way to evaluate application-defined questions and return typed decisions with probabilities, rather than generating a complete text response. The article documents the interface and associated Transformers support.

A request contains state and questions. Choice selects among named alternatives, Score computes the expected value of an ordered distribution, and Noul returns the probability of a binary statement. The article also describes DecisionPipeline, AutoModelForDecision, DecisionConfig, and a /v1/systemone endpoint.

The approach can make routing and structured application decisions explicit. However, Hugging Face characterizes the area as young and fast-moving, and the supplied material provides no independent performance or calibration comparison.
