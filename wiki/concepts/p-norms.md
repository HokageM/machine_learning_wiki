---
title: p-Norms
type: concept
tags: [norm, l1, l2, l0, convexity, sparsity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: medium
---

# p-Norms

> The family $\lVert w\rVert_p = (\sum_i |w_i|^p)^{1/p}$, the workhorse of
> regularizers. Which $p$ you choose controls sparsity and convexity.

## Definition
For $p > 0$,
$$\lVert w\rVert_p = \Big(\sum_{i=1}^{d} |w_i|^p\Big)^{1/p}.$$
- It is a **norm** for $p \ge 1$ (satisfies the triangle inequality; unit ball is
  [[convexity|convex]]).
- It is **not a norm** for $p < 1$ (the "unit ball" is non-convex — star-shaped;
  triangle inequality fails).

## Special cases
| Norm | Formula | Geometry | Use |
|---|---|---|---|
| $\lVert w\rVert_0$ | # of non-zero entries | — (not a norm) | ideal sparsity; NP-hard |
| $\lVert w\rVert_1$ | $\sum_i |w_i|$ | diamond (corners on axes) | [[lasso\|LASSO]]; sparse, convex |
| $\lVert w\rVert_2$ | $\sqrt{\sum_i w_i^2}$ | circle/ball | [[regularization\|ridge]]; smooth shrinkage |
| $\lVert w\rVert_\infty$ | $\max_i |w_i|$ | box | — |

## Why L1 gives sparsity
$\lVert\cdot\rVert_0$ (count of non-zeros) is the ideal sparsity measure but
optimizing it is **NP-hard**. L1 is the **closest convex norm** to L0: its level
sets are diamonds with corners on the coordinate axes, so a constrained optimum
tends to sit on an axis, i.e. with some coordinates exactly $0$ →
[[lasso|sparse solutions]]. L2's round level sets have no such corners, so ridge
shrinks but does not zero out weights.

## Why convexity matters here
Regularized objectives are minimised numerically; a **convex** penalty ($p\ge1$)
keeps the problem convex so every local minimum is global ([[convexity]]).
Choosing $p<1$ would give sparser solutions but a non-convex, hard problem.

## Related
- [[lasso]]
- [[regularization]]
- [[elastic-net]]
- [[convexity]]
- [[subgradient-method]]

## Sources
- [[wdh4]]
