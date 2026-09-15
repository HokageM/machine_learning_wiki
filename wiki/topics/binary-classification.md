---
title: "Binary Classification"
type: topic
tags: [classification, hyperplane, sign, 0-1-loss, erm]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5]
exam_relevance: high
---

# Binary Classification

## Intuition
Instead of predicting a real number (regression), we predict one of **two
labels**. Geometrically, we look for a **hyperplane** that separates the two
classes — e.g. blue points (label $-1$) from red points (label $+1$) — and we
classify a new point by which side of the hyperplane it falls on.

## Formal setup
- Input space $\mathcal X = \mathbb R^d$.
- Output space $\mathcal Y = \{-1, +1\}$.
- Training data $(x^i, y^i)_{i=1}^n$.
- **Goal:** learn a linear function $f:\mathcal X\to\mathcal Y$ that separates
  the classes on the given examples.

Any hyperplane is described by
$$H = \{x\in\mathbb R^d \mid x^\top w + b = 0\},$$
where $w$ is the **normal vector** and $b$ the **offset**. A point lies on one
side if $x^\top w + b > 0$ (return $+1$) and on the other if $x^\top w + b < 0$
(return $-1$). Hence the hypothesis class and prediction are
$$\mathcal F=\{f(x)=x^\top w + b \mid w\in\mathbb R^d, b\in\mathbb R\},\qquad
  \hat y = \operatorname{sign}(f(x)) = \operatorname{sign}(x^\top w + b).$$

## The natural loss and why it fails
The natural choice is the **0-1 loss**
$$\ell(y,\hat y) = \begin{cases}0 & y=\hat y\\ 1 & y\neq\hat y.\end{cases}$$
Empirical risk minimization ([[risk-minimization|ERM]]) with the 0-1 loss,
$\min_{w,b}\sum_i \ell(y^i,\hat y^i)$, leads to an **NP-hard** problem: the loss
has a **jump** (it is neither continuous nor convex), so gradient-based
optimization cannot be applied.

**Fix.** Replace the 0-1 loss with a smooth/convex **surrogate loss** on the
*margin* $t = y(x^\top w + b)$ (correct & confident ⇒ large positive $t$). This
gives the two classifiers of this sheet:
- [[logistic-regression]] — the smooth logistic loss $\log(1+\exp(-t))$.
- [[support-vector-machine]] — the [[hinge-loss|hinge loss]] $\max(0,1-t)$.

See [[hinge-loss]] for the comparison of 0-1, logistic, hinge and squared-hinge
losses.

## Common exam questions
- *Why can't we just minimize the 0-1 loss directly?* Because it is
  non-convex with a jump ⇒ ERM is NP-hard; we use a convex surrogate instead.
- *What does the sign of $x^\top w + b$ mean?* The predicted class; the
  magnitude / $\lVert w\rVert$ is the signed distance to the hyperplane
  (the [[margin]]).

## Related
- [[logistic-regression]]
- [[support-vector-machine]]
- [[hinge-loss]]
- [[margin]]
- [[risk-minimization]]

## Sources
- [[wdh5]]
