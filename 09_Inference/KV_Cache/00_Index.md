---
title: KV Cache
status: explained
requires:
  - Attention
  - Prefill
enables:
  - Token Generation
---


# KV Cache

Only Keys and Values are stored.

Queries are computed only for the currently processed token.

During generation:

Q(new) × K(cache)ᵀ
→ Softmax
→ weighted sum of V(cache)

This avoids recomputing previous tokens and reduces generation complexity dramatically.
