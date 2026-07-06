---
title: Feed Forward Network (MLP)
status: partial
requires:
  - Dense Layer
  - Activation Functions
enables:
  - Transformer Block
---


# Feed Forward Network (FFN / MLP)

Inside a transformer, the MLP is a small neural network applied independently to every token.

Typical structure:

Dense → GELU (or SwiGLU) → Dense

Unlike attention, it does not exchange information between tokens.
It performs richer nonlinear computation within each token representation.
