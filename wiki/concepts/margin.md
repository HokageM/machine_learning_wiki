---
title: "Margin (Large-Margin Principle)"
type: concept
tags: [classification, margin, hyperplane, signed-distance, svm]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5]
exam_relevance: high
---

# Margin (Large-Margin Principle)

## Definition
For a hyperplane $H=\{x\mid x^\top w + b = 0\}$, the **signed distance** of a
point $x$ to $H$ is
$$\operatorname{dist}(x,H)=\frac{x^\top w + b}{\lVert w\rVert_2}.$$
The **margin** of a correctly-classified dataset is the smallest (signed,
label-adjusted) distance $y^i\operatorname{dist}(x^i,H)$ over all points — i.e.
the width of the gap between the classes around the separator.

## Why prefer a large margin
The [[support-vector-machine]] chooses the separating hyperplane with the
**largest margin**, motivated by:
1. **Points contain noise.** A large margin means that perturbing (wiggling) the
   points still leaves them correctly classified ⇒ the classifier is **robust**.
2. **Small complexity.** A large margin corresponds to a **small complexity** of
   the classifier, which improves generalization (cf.
   [[bias-variance-tradeoff]], [[overfitting-underfitting]]).

## Connection to $\lVert w\rVert$
Because the signed distance divides by $\lVert w\rVert_2$, maximizing the margin
is equivalent to **minimizing $\lVert w\rVert_2$** (after fixing the scale so
that the closest points satisfy $y^i(x^{i\top}w+b)=1$). This is exactly why the
SVM objective is $\min \tfrac12\lVert w\rVert_2^2$, and why the L2 term acts as a
[[regularization|regularizer]] that controls complexity.

## Related
- [[support-vector-machine]]
- [[binary-classification]]
- [[regularization]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh5]]
