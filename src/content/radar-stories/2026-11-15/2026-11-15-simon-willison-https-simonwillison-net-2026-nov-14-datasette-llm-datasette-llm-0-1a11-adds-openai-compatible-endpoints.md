---
story_id: story_64b7f7877f344e74b0893993fe0aed79
authors: []
date: 2026-11-15
generated_at: 2026-11-15T07:30:13.730Z
source: simon-willison
section: ai
tags:
  - datasette-llm
  - openai-compatible-endpoints
  - local-models
  - lm-studio
  - ollama
  - llama-cpp
title: datasette-llm 0.1a11 adds OpenAI-compatible endpoints
url: https://simonwillison.net/2026/Nov/14/datasette-llm
why_read: Engineers can connect Datasette plugins to local or remotely hosted compatible models using documented configuration.
status: released
source_published_at: 2026-11-14T23:59:28.000Z
source_external_id: https://simonwillison.net/2026/Nov/14/datasette-llm/
source_adapter: atom
interest_score: 7
utility_score: 8
novelty_score: 6
depth_score: 5
impact_score: 5
---

datasette-llm 0.1a11 is a released Datasette plugin update that adds support for OpenAI-compatible LLM endpoints. It is intended for other Datasette plugins that need configurable language-model access.

The release documents a configuration containing a model name and API base URL. With `uvx` and Datasette Agent, users can point Datasette at local models served by LM Studio, Ollama, or llama.cpp through an OpenAI-compatible web protocol.

This broadens model-hosting options for Datasette-based workflows, especially local development. The supplied description does not include architecture details, benchmarks, or a complete account of endpoint compatibility.
