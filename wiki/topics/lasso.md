---
title: LASSO
type: topic
tags: [regression, regularization, l1, sparsity, feature-selection]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: high
---

# LASSO

> Least-squares with an **L1** penalty. It drives many weights exactly to zero,
> producing a **sparse** model that performs feature selection.

## Intuition
Consider LSR with **many features** (or many [[basis-functions]]). A motivating
example: **gene expression data** $X \in \mathbb{R}^{n\times d}$ — each data
point is the expression of $d$ genes of one patient, label $y$ = how severely the
patient developed a disease. Typically only a few patients are available, so
$n \ll d$. Goal: **find out which genes might have caused the disease.** Ordinary
LSR would give infinitely many solutions $w^*$; we instead want a regressor where
**many coefficients $w_i$ are zero** — a **sparse solution**, which allows better
interpretability (only a few features are "active").

## Formal definition / math
Ideally we would solve, with the L0 "norm" $\lVert w\rVert_0$ = number of
non-zero entries:
$$\min_w \lVert Xw - y\rVert^2 \quad \text{s.t.}\quad \lVert w\rVert_0 \le \epsilon.$$
But this is **NP-hard**. So we relax L0 to the nearest *convex* norm, L1.

**$p$-norms** ([[p-norms]]): $\lVert w\rVert_p = \big(\sum_{i=1}^d |w_i|^p\big)^{1/p}$.
- A norm for $p \ge 1$; **not** a norm for $p < 1$ (not convex).
- L1 ($p=1$) is the *closest convex norm to* $\lVert\cdot\rVert_0$, and its
  diamond-shaped level sets have corners on the axes → the optimum tends to land
  on an axis → **sparse solutions**.

**LASSO objective:**
$$\min_w\; \frac{1}{2n}\lVert Xw - y\rVert_2^2 + \lambda\lVert w\rVert_1.$$
LASSO = **Least Absolute Shrinkage and Selection Operator.**

## Algorithm / procedure
- The L1 term is non-differentiable at $0$, so solve with the
  [[subgradient-method]] (no closed form).
- Tune $\lambda$ via the [[regularization|regularization path]] +
  [[cross-validation]].

## Assumptions & when to use
- High-dimensional problems, especially $n \ll d$, where a sparse / interpretable
  model is desired (feature selection).
- [[feature-scaling|Scale features]] first — L1 is not scale-invariant.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Performs automatic **feature selection** (sparse $w$).
- **+** Convex problem (unlike the L0 formulation).
- **−** No closed form; needs subgradient / specialised solvers.
- **−** With correlated features it arbitrarily picks one → use [[elastic-net]].

## Worked examples
- **Gene expression:** $n \ll d$; LASSO yields a $w$ with few non-zero entries,
  flagging the handful of genes associated with the disease.

## Common exam questions
- *Why not minimise the L0 norm directly?* It is NP-hard; L1 is the closest
  convex relaxation.
- *Why does L1 give sparse solutions?* Its level sets have corners on the axes,
  so the optimum tends to set coordinates to exactly $0$.
- *How is LASSO solved?* Subgradient method (L1 is non-differentiable at $0$).

## Related
- [[regularization]]
- [[regression-models]]
- [[elastic-net]]
- [[p-norms]]
- [[subgradient-method]]
- [[least-squares-regression]]

## Sources
- [[wdh4]]
