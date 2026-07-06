---
title: Transformer Block
status: explained
requires:
  - Attention
  - MLP
  - Residual Connections
  - LayerNorm
enables:
  - GPT
  - Decoder-only Transformer
---


# Transformer Block

Core pipeline:

Input
→ Attention (Q,K,V)
→ Wo projection
→ Residual
→ LayerNorm
→ Feed Forward Network (MLP)
→ Residual
→ Output

A decoder-only LLM repeats this block many times.
Early layers tend to process lower-level linguistic structure while later layers encode increasingly abstract relationships useful for next-token prediction.
