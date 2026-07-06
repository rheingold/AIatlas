---
title: Prompt Processing (Prefill)
status: explained
requires:
  - Transformer Block
  - Attention
enables:
  - KV Cache
  - Token Generation
---


# Prompt Processing

The entire prompt is processed once.

Every prompt token computes fresh Q, K and V in every transformer layer.

The newly created K and V tensors are stored in the KV cache.

This phase performs O(n²) attention over the prompt and therefore usually drives GPU utilization and power to their maximum.
