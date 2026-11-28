---
title: "BOS Summary: The First Token Matters"
collection: publications
category: preprints
permalink: /publication/2026-08-02-bos-summary
excerpt: 'This paper introduces BOS Summary, a training-free inference-time method that lets the beginning-of-sequence token aggregate input context.'
date: 2026-08-02
venue: 'Under review at AAAI 2027'
authors: 'Zhu, H., Zare Zade, S., Sultan, R. I., Pan, D., Zhu, D.'
citation: 'Zhu, H., Zare Zade, S., Sultan, R. I., Pan, D., Zhu, D. (2026). &quot;BOS Summary: The First Token Matters.&quot; <i>Under review at AAAI 2027</i>.'
---

**Abstract:**
Large vision-language models (LVLMs) and language models (LLMs) often exhibit attention sinks, whereby particular positions, such as the beginning-of-sequence (BOS) token, receive a disproportionate share of attention. Under standard causal masking, however, the BOS query attends only to itself, so the representation that later tokens repeatedly access carries no information about the input. We introduce BOS Summary, a training-free inference-time method that repurposes this persistent pathway to carry input context. At a single transformer layer during prefill, BOS Summary relaxes the causal constraint for the BOS query row alone, letting BOS aggregate all visual and textual input tokens into a self-derived context representation while every other token retains standard causal attention. The enriched representation then remains accessible to the model throughout decoding, with no additional parameters, auxiliary modules, or decoding-time overhead. Across multiple VLM and LLM families and eight multimodal and text-only benchmarks, BOS Summary improves over direct and Chain-of-Thought prompting and outperforms recent sink-intervention methods on multi-step reasoning tasks. A mechanistic analysis shows that making BOS input-specific also weakens its sink dominance and redistributes attention toward content-bearing prompt tokens, indicating that changing what a sink carries reshapes how later layers allocate attention.
