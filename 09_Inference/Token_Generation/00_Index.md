---
title: Token Generation
status: explained
requires:
  - Prefill
  - KV Cache
enables:
  - Sampling
---


# Token Generation

After prefill, generation proceeds token by token.

For each new token:

1. Compute its Q, K and V.
2. Append K and V to the cache.
3. Compare the new Q against all cached K vectors.
4. Use the resulting attention weights to combine cached V vectors.
5. Continue through the remaining transformer layers.
6. Produce logits and sample the next token.

The generated token is appended to the context and the process repeats.
