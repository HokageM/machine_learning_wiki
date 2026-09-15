---
title: Elastic Net
type: topic
tags: [regression, regularization, l1, l2, sparsity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: medium
---

# Elastic Net

> A regression model that combines the L1 and L2 penalties, interpolating between
> [[lasso|LASSO]] and [[regularization|ridge regression]].

## Intuition
Ridge (L2) shrinks weights and handles correlated features gracefully but never
zeroes them; LASSO (L1) gives sparsity but picks arbitrarily among correlated
features. Elastic net mixes both, getting sparsity **and** stable handling of
correlated groups.

## Formal definition / math
$$\min_w\; \frac{1}{2n}\lVert Xw - y\rVert_2^2
  + \lambda\Big(\alpha\lVert w\rVert_1 + \frac{1-\alpha}{2}\lVert w\rVert_2^2\Big),
  \qquad \alpha \in [0,1].$$
- $\alpha = 1$ → pure [[lasso|LASSO]] (L1 only).
- $\alpha = 0$ → pure [[regularization|ridge]] (L2 only).
- $0 < \alpha < 1$ → **interpolates between ridge regression and LASSO.**

## Algorithm / procedure
- Solve with the [[subgradient-method]] (the L1 part is non-differentiable).
- Two hyperparameters, $\lambda$ (strength) and $\alpha$ (L1/L2 mix), tuned by
  [[cross-validation]] (see [[mle-map-qa|Ex 4.4]]: `ElasticNetCV`).

## Assumptions & when to use
- **Often used for gene expression data** and other high-dimensional problems with
  correlated features, where pure LASSO is unstable.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Sparsity (from L1) plus grouping / stability (from L2).
- **+** Generalises both ridge and LASSO as special cases.
- **−** Extra hyperparameter $\alpha$ to tune.
- **−** Still no closed form (L1 term).

## Worked examples
- scikit-learn: `ElasticNetCV(alphas, l1_ratios).fit(X, y)` cross-validates over
  both $\lambda$ (`alphas`) and $\alpha$ (`l1_ratios`) — see [[mle-map-qa]].

## Common exam questions
- *What does elastic net interpolate between, and via which parameter?* Ridge and
  LASSO, via $\alpha$ ($\alpha=0$ ridge, $\alpha=1$ LASSO).

## Related
- [[lasso]]
- [[regularization]]
- [[regression-models]]
- [[p-norms]]
- [[subgradient-method]]

## Sources
- [[wdh4]]
