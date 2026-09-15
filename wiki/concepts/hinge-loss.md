---
title: "Classification Loss Functions (Hinge & friends)"
type: concept
tags: [classification, hinge-loss, logistic-loss, 0-1-loss, surrogate-loss, margin]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5]
exam_relevance: high
---

# Classification Loss Functions (Hinge & friends)

All classification losses on this sheet are functions of the **margin**
$t = y(x^\top w + b)$: $t>0$ means correctly classified, and larger $t$ means
more confident. A good surrogate is convex, is small for large $t$, and
penalizes small or negative $t$.

## The losses
- **0-1 loss:** $\ell = \mathbb 1[t<0]$ (jump at $0$). The "natural" loss, but
  non-convex ⇒ ERM is NP-hard. All others below are **convex surrogates**.
- **Logistic loss:** $\log(1+\exp(-t))$. Smooth, convex, asymptotically linear;
  used by [[logistic-regression]].
- **Hinge loss:** $\max(0,\,1-t)$. Convex, piecewise-linear, **zero once
  $t\ge 1$** (point is correct *and* outside the margin). Used by the
  [[support-vector-machine]]. Non-differentiable at $t=1$ ⇒ optimized with the
  [[subgradient-method]] (or the constrained/slack formulation).
- **Squared hinge loss:** $\max(0,\,1-t)^2$. Like the hinge but smooth and
  penalizes margin violations quadratically.

## Why surrogates
The [[binary-classification]] 0-1 loss has a jump, so
[[risk-minimization|ERM]] on it is NP-hard. Replacing it with a convex surrogate
(logistic or hinge) makes the training problem convex and efficiently solvable
(by [[gradient-descent]] or the [[subgradient-method]]), while still driving
points to the correct, confident side of the boundary.

## Related
- [[binary-classification]]
- [[logistic-regression]]
- [[support-vector-machine]]
- [[smooth-max]]
- [[subgradient-method]]

## Sources
- [[wdh5]]
