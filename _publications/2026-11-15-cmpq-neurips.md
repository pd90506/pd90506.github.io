---
title: "CMPQ: Compensatory Quantization via Input-Aware Hessian Damping"
collection: publications
category: conferences
permalink: /publication/2026-11-15-cmpq-neurips
excerpt: 'This paper proposes CMPQ, a low-bit post-training quantization method that redirects error compensation away from corrupted input directions.'
date: 2026-11-15
venue: 'To appear in Advances in Neural Information Processing Systems (NeurIPS 2026)'
authors: 'Pan, D., Khvatskii, G., Huang, X., Li, P., Gao, S., Hua, T., Chawla, N.'
citation: 'Pan, D., Khvatskii, G., Huang, X., Li, P., Gao, S., Hua, T., Chawla, N. (2026). &quot;CMPQ: Compensatory Quantization via Input-Aware Hessian Damping.&quot; <i>To appear in Advances in Neural Information Processing Systems (NeurIPS 2026)</i>.'
---

**Abstract:**
With the recent advancement of large language models (LLMs) scaling, post-training weight quantization (PTQ) has become one of the standard tools for making models deployable on commodity hardware with minimal performance degradation. However, existing quantization solvers such as GPTQ calibrate each weight matrix against a corrupted signal: the calibration input observed at any deep layer is the output of the cumulative quantized chain, not a clean full-precision reference. We propose CMPQ (Compensatory Quantization), which reframes the corruption as evidence about which input directions have become unreliable and tells the solver to stop spending its compensation budget on them. CMPQ measures the divergence between the quantized and full-precision input and uses it to reshape the curvature that GPTQ already relies on, redirecting compensation onto weights attached to clean input subspaces and cutting the propagation path of upstream noise. On the Qwen3 family at three sizes (4B / 8B / 14B), CMPQ matches GPTQ-family baselines at 3-bit and substantially outperforms them at 2-bit, where standard solvers collapse to near-random accuracy.

Code is available at [GitHub](https://github.com/pd90506/CMP-Q).
