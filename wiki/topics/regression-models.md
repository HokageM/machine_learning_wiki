---
title: Regression Models (overview)
type: topic
tags: [regression, ridge, lasso, elastic-net, robust-regression, overview]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: high
---

# Regression Models (overview)

> A family of regression methods, all of the form *loss + regularizer*. Different
> loss functions and regularizers give rise to different models.

## Intuition
Every regression model in the module is built from two choices: a **loss
function** (how prediction errors are penalised) and a **regularizer** (how the
weights are constrained). *"Many different loss functions and many different
regularizers exist and can be combined; all have different characteristics and
application scenarios; combined with different [[basis-functions]] you should be
able to model almost any regression task and solve it."*

The probabilistic view ([[probabilistic-view-of-regression]]) explains *why*:
**different noise distributions and different priors give rise to different ML
models.**

## The family
General form: $\displaystyle \min_w \frac{1}{2n}\lVert Xw - y\rVert_2^2 + \lambda\, R(w)$
(the data term may itself change, as in robust regression).

| Model | Objective | Regularizer / loss | Key property |
|---|---|---|---|
| [[least-squares-regression\|LSR]] | $\tfrac{1}{2n}\lVert Xw-y\rVert_2^2$ | none | closed form; can be ill-posed if $X^\top X$ singular |
| [[regularization\|Ridge]] | $+\,\tfrac{\lambda}{2}\lVert w\rVert_2^2$ | L2 | shrinks weights; always invertible |
| [[lasso\|LASSO]] | $+\,\lambda\lVert w\rVert_1$ | L1 | **sparse** weights → feature selection |
| [[elastic-net\|Elastic net]] | $+\,\lambda(\alpha\lVert w\rVert_1 + \tfrac{1-\alpha}{2}\lVert w\rVert_2^2)$ | L1 + L2 | interpolates ridge ↔ LASSO |
| [[robust-regression\|Robust]] | $\tfrac1n\lVert Xw-y\rVert_1$ or Huber | L1 / Huber **loss** | insensitive to outliers |

## How to choose
- Correlated / many features, want shrinkage → **ridge**.
- Want a sparse, interpretable model ($n \ll d$, e.g. gene expression) → **LASSO**.
- Want sparsity but with correlated groups of features → **elastic net**.
- Outliers / non-Gaussian noise → **robust regression** (L1 / Huber).

Always [[feature-scaling|scale features]] first — regularizers are **not**
invariant to feature scaling. Tune $\lambda$ (and $\alpha$) by the
[[regularization|regularization path]] + [[cross-validation]].

## Related
- [[least-squares-regression]]
- [[regularization]]
- [[lasso]]
- [[elastic-net]]
- [[robust-regression]]
- [[feature-scaling]]
- [[probabilistic-view-of-regression]]
- [[basis-functions]]

## Sources
- [[wdh4]]
