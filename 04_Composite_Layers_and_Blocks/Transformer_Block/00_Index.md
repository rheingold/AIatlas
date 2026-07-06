---
title: Transformer Block
status: explained
requires: [Attention, MLP, LayerNorm]
enables: [GPT]
---

# Transformer Block

## Why
The transformer lets every token communicate with every other token while remaining highly parallel on GPUs.

## Intuition
Each token alternates between **asking other tokens for information** (attention) and **thinking privately about what it has learned** (MLP).

## Information Flow
Embedding → Q,K,V → Attention → Wo → Residual → LayerNorm → MLP → Residual → Next Block.

## Mathematics
Q=XWq
K=XWk
V=XWv

Attention = softmax(QKᵀ/√d)V

Output = Attention·Wo

Then a two-layer feed-forward network transforms each token independently.

## Walkthrough
During prompt processing every prompt token creates K and V entries.
During generation only the newest token computes a fresh query against cached keys.

## Software
PyTorch → GGUF → llama.cpp / LM Studio / Ollama.

## Hardware
Mostly GEMMs plus memory traffic.

## Summary
Attention exchanges information between tokens. MLP computes richer features within each token.
