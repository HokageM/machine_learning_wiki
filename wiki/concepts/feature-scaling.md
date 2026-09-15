---
title: Feature Scaling
type: concept
tags: [preprocessing, normalization, standardization, regularization]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: medium
---

# Feature Scaling

> Put all features on roughly the same scale before training — especially
> important because regularizers are **not** scale-invariant.

## Why
- **All features should be roughly on the same scale.**
- Some methods are **invariant** to feature scaling, some are not. In particular,
  **regularizers are usually *not* invariant** to feature scaling (so the result
  changes with the units of a feature). So **always scale your features to be on
  the safe side.**
- Also allows for **better interpretability**.

## How
Two common options:
- **Rescale** each feature to a fixed range, e.g. $[0,1]$ or $[-1,1]$; or
- **Normalise** the data (centre + scale, below).

**Remember:** use the **same scaling method and scaling parameters** (computed on
the training set) **also for the test data** — otherwise you leak/mismatch.

### Normalising data
Let $X_{ij} = x^i_j$ be the data matrix (row $i$ = sample, column $j$ = feature).
1. **Centre** each feature — subtract the column mean:
$$X^{\text{centered}}_{:,j} = X_{:,j} - \bar x_j, \qquad
  \bar x_j = \frac1n \sum_{i=1}^{n} X_{ij}.$$
2. **Scale** each column to have 2-norm one:
$$X^{\text{scaled}}_{:,j} = \frac{X^{\text{centered}}_{:,j}}{\lVert X^{\text{centered}}_{:,j}\rVert_2}.$$

## When to use
- Before any [[regularization|regularized]] model
  ([[regularization|ridge]], [[lasso|LASSO]], [[elastic-net]]) and generally
  before distance/gradient-based methods.

## Common exam questions
- *Why scale features before regularization?* Regularizers are not
  scale-invariant, so unscaled features are penalised inconsistently.
- *What must you remember for the test set?* Apply the **same** scaling
  parameters learned on the training set.

## Related
- [[regularization]]
- [[regression-models]]
- [[lasso]]
- [[least-squares-regression]]

## Sources
- [[wdh4]]
