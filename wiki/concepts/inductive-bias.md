---
title: Inductive Bias
type: concept
tags: [foundations, generalization, assumptions]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh1]
exam_relevance: high
---

# Inductive Bias

> The set of assumptions a learner uses to generalise beyond the training data.
> Roughly knowing what we are looking for. Learning without inductive bias
> cannot work.

## Why it is needed
We can only learn if there is something to learn. So we make assumptions:
- the output has something to do with the input;
- similar inputs lead to similar outputs;
- there is a "simple" relationship between input and output.

Without these assumptions, we cannot learn anything. We need to know roughly what
we are looking for — this is the **inductive bias**.

## Illustrative example (why bias is essential)
- Input space $\mathcal{X} = \{0, 0.01, 0.02, \dots, 1\}$ (101 values),
  output space $\mathcal{Y} = \{-1, +1\}$.
- Training data $(x^i, y^i)_{i=1..n} \subseteq \mathcal{X} \times \mathcal{Y}$
  (no label noise).
- Goal: learn $f : \mathcal{X} \to \mathcal{Y}$ with $f(x^i) = y^i$.
- The full function space has $|\mathcal{F}| = 2^{101}$ functions. Without
  assumptions, the training data barely constrains $f$ on unseen inputs — there
  are still exponentially many consistent functions, so we cannot choose.
- **With** a strong bias (e.g. assume $f$ is constant), a **single data point
  suffices** to identify the right $f$.

## Relation
Directly tied to the [[no-free-lunch-theorem]]: because no algorithm is best
everywhere, the bias must be chosen to fit the problem. See
[[least-squares-regression]] for a concrete linear inductive bias.

## Related
- [[foundations-of-ml]]
- [[no-free-lunch-theorem]]
- [[deductive-vs-inductive-inference]]

## Sources
- [[wdh1]]
