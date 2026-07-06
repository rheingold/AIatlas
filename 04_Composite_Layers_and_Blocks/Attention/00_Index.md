---
title: Attention
status: explained
---

# Attention

## Human analogy
Library:
- Query = what book am I searching for?
- Key = catalogue entry.
- Value = book contents.

## Mathematics
Q=XWq
K=XWk
V=XWv

A=softmax(QKᵀ)

Output=AV

## Tiny example
If 'capital' matches 'Prague' much better than 'Norway', softmax assigns more weight to Prague's value vector.

Attention is communication between tokens.
