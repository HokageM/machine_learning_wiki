---
title: Bias-Variance Tradeoff
type: topic
tags: [bias-variance, generalization, model-complexity, expected-error]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Bias-Variance Tradeoff

> The expected prediction error decomposes into (bias)$^2$ + variance; reducing
> one typically increases the other, so we must trade them off.

## Intuition
We want a model that captures the training data accurately **and** generalises
well to unseen data.
- **High-variance** models can fit the training data arbitrarily well but might
  **overfit** (high model complexity).
- **High-bias** models have small model complexity but might **underfit** the
  data.
- We must **trade off bias vs. variance**.

Dartboard picture: low variance = tight cluster; low bias = centred on the
bullseye. We want **low bias and low variance**, but complexity moves us between
the two.

## Formal definition / math (for least-squares regression)
Setup: training points, a regression method, and a loss function. We care about
the **generalization error** — the expected prediction error on an unseen point
$x$. Let $f^*$ be the **true** function and $f_n$ the model returned by the
algorithm from model class $\mathcal{F}$, learned from $n$ training points ($f_n$
is a random variable, over draws of the training set).

**Bias–variance decomposition:**
$$\mathbb{E}\!\left[(f_n(x) - f^*(x))^2\right]
  = \underbrace{\mathbb{E}\!\left[(f_n(x) - \mathbb{E}[f_n(x)])^2\right]}_{\text{variance}}
  + \underbrace{(\mathbb{E}[f_n(x)] - f^*(x))^2}_{\text{bias}^2}.$$
- **Variance term:** the variance of the random variable $f_n(x)$ — how much the
  fitted model varies across different training sets.
- **Bias term:** how much the *average* model $\mathbb{E}[f_n(x)]$ deviates from
  the true function $f^*(x)$.

In words: **Predicted Error = Bias + Variance.**

## Error vs. model complexity
As model complexity increases:
- **Bias decreases** (more flexible models can match $f^*$).
- **Variance increases** (more flexible models are more sensitive to the
  training sample).
- **Test error** is U-shaped: minimised at the complexity that best balances the
  two (cf. [[overfitting-underfitting]]).

## Assumptions & when to use
- Decomposition stated here for squared loss / [[least-squares-regression]].
- Explains *why* [[model-selection]] and [[regularization]] work: they move the
  model to the bias–variance sweet spot.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Gives a precise, quantitative account of the over-/underfitting picture.
- **−** Bias and variance are not directly observable (they involve $f^*$ and an
  expectation over training sets); in practice we estimate error by validation.

## Worked examples
- Low-var/low-bias vs. high-var/high-bias dartboards; and the
  error-vs-complexity plot with separate bias (decreasing) and variance
  (increasing) curves summing to the test error.

## Common exam questions
- *State the bias–variance decomposition.*
  $\mathbb{E}[(f_n - f^*)^2] = \mathrm{Var}(f_n) + (\mathbb{E}[f_n] - f^*)^2$.
- *Which has high bias / high variance — a simple or a complex model?* Simple →
  high bias (underfits); complex → high variance (overfits).
- *How do bias and variance change with complexity?* Bias $\downarrow$, variance
  $\uparrow$.

## Related
- [[overfitting-underfitting]]
- [[model-selection]]
- [[regularization]]
- [[least-squares-regression]]
- [[polynomial-regression]]
- [[basis-functions]]

## Sources
- [[wdh3]]
