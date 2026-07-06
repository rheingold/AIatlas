---
title: Reading Path: Prompt Processing vs Token Generation
status: draft
requires:

enables:

---


# Reading Path

Motivating question:

> Why does LM Studio show **Processing Prompt** and **Generating Tokens**, and why do they stress the GPU differently?

Suggested route:

1. Prompt Processing (Prefill)
2. Embeddings
3. Attention
4. Softmax
5. Transformer Block
6. KV Cache
7. Token Generation
8. Sampling
9. GPU GEMM execution
10. Memory bandwidth

This investigation introduces the core ideas of decoder-only transformer inference while remaining driven by a real-world observation.
