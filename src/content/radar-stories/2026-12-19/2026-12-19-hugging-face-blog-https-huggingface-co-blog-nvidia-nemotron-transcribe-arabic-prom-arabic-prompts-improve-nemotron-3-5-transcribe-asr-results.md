---
story_id: story_4a6efa0c764b4f17a00541247c5d7b69
authors: []
date: 2026-12-19
generated_at: 2026-12-19T13:09:54.901Z
source: hugging-face-blog
section: ai
tags:
  - arabic-asr
  - prompt-language
  - speech-recognition
  - nemotron-transcribe
  - wer-evaluation
  - instruction-following
title: Arabic prompts improve Nemotron 3.5 Transcribe ASR results
url: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
why_read: Engineers deploying Arabic ASR can evaluate prompt language and wording as part of transcription configuration before changing model weights.
status: released
source_published_at: 2026-12-18T05:00:13.000Z
source_external_id: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
source_adapter: rss
interest_score: 8
utility_score: 8
novelty_score: 8
depth_score: 9
impact_score: 6
---

NVIDIA’s article reports that Arabic-language instructions improve Arabic transcription with Nemotron 3.5 Transcribe. On 6,189 SADA clips, the Arabic prompt reduced WER from 56.55% to 45.27% and cut predominantly non-Arabic outputs from 2,317 to 422.

The experiments kept audio, weights, decoding, and scoring fixed for the matched comparison. Probes found identical encoded audio representations in inspected clips, while language-model states and first script-bearing tokens differed. The article attributes most of the gain to switching scripts and improved accuracy, but does not identify the internal cause.

Across six test sets, Arabic prompts produced lower reported error rates, although English and Arabic runs used different hardware. Engineers should validate prompts on representative deployment audio.
