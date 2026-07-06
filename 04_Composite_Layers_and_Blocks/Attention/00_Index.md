---
title: Attention
status: explained
requires:
  - Matrix Multiplication
  - Softmax
  - Embeddings
enables:
  - Transformer Block
  - KV Cache
---


# Attention

Attention lets one token gather information from other tokens.

Pipeline:

1. Compute **Q=XWq**, **K=XWk**, **V=XWv**.
2. Compute similarity **QKᵀ**.
3. Apply **Softmax** to obtain attention weights.
4. Multiply by **V** to obtain a context-aware representation.

Conceptually:

- **Q** = what am I looking for?
- **K** = how can others find me?
- **V** = what information do I provide?

Attention is communication **between tokens**.
