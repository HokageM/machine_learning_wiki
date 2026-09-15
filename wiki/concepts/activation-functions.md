---
title: "Activation Functions"
type: concept
tags: [neural-networks, activation-functions, sigmoid, non-linearity, deep-learning]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh12]
exam_relevance: medium
---

# Activation Functions

## Definition
An **activation function** $g$ is the **non-linearity** applied to the affine part
of a [[neural-networks|neural-network]] neuron: a neuron computes
$$l(x;w,b)=g\!\left(x^\top w+b\right).$$

## Why they are essential
**Without activation functions, stacking multiple layers is pointless** — a
composition of affine maps is again a single affine map, so the whole network
would just be **linear**. The non-linearity is exactly what lets deep networks
represent complex, non-linear decision boundaries.

## Sigmoid
The example from the notes is the **logistic sigmoid**
$$\sigma(x)=\frac{1}{1+\exp(-x)}\in[0,1].$$
- It **maps $\mathbb{R}\to[0,1]$**, so its output can be read as the
  **probability** of belonging to class 0 or 1 — turning a linear neuron into a
  probabilistic classifier (cf. [[logistic-regression]]).
- Convenient derivative for [[backpropagation]]:
  $$\sigma'(x)=\sigma(x)\bigl(1-\sigma(x)\bigr),$$
  which **reuses the forward activation** (a shared subexpression), making the
  backward pass cheap.

## Related
- [[neural-networks]]
- [[backpropagation]]
- [[logistic-regression]]
- [[smooth-max]]

## Sources
- [[wdh12]]
