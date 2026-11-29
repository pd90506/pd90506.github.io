---
title: "Does Thinking Help Fairness? Reasoning Tokens Resolve Some Biases but Create More"
collection: publications
category: conferences
permalink: /publication/2025-01-03-chain-of-thought-bias
excerpt: 'This paper shows that thinking in reasoning language models both resolves and creates counterfactual-fairness violations, with created flips outnumbering resolved ones.'
date: 2026-11-01
venue: 'Findings of the Association for Computational Linguistics: EMNLP 2026'
authors: 'Pan, D., Germino, J., Ma, Y., Daly, E., Moniz, N., Hua, T., Chawla, N.'
paperurl: 'https://aclanthology.org/2026.findings-emnlp.1466.pdf'
citation: 'Pan, D., Germino, J., Ma, Y., Daly, E., Moniz, N., Hua, T., Chawla, N. (2026). &quot;Does Thinking Help Fairness? Reasoning Tokens Resolve Some Biases but Create More.&quot; <i>Findings of the Association for Computational Linguistics: EMNLP 2026</i>.'
---

**Abstract:**
Thinking in reasoning language models (RLMs) has been subject to debate on whether it resolves or amplifies bias. Prior works have shown competing conclusions in both directions. Using a within-model thinking-vs.-non-thinking ablation across QwQ-32B, DeepSeek-R1-Distill-Qwen-32B, and Qwen3-32B on three high-stakes decision tasks (Adult, COMPAS, Credit), we show that thinking has an asymmetric dual effect on counterfactual fairness: it both resolves counterfactual flips produced by the non-thinking baseline and creates new flips at near-saturating model confidence. In all nine (model, dataset) combinations, the created flips outnumber the resolved flips by roughly 5×. To explain the effect, we treat the thinking trace itself as a measurable site of fairness change and study it through two dynamic instruments: 1) We propose Counterfactual Depth Probability Gap (CDPG) to track bias evolution along thinking depth, and observe that bias propagates and amplifies with thinking. 2) We also formulate Bias Transition Matrices (BTM) to show how predictions of counterfactual pairs change from non-thinking to thinking, and find that the asymmetric dual effect originates in the pair-state joint transition.
