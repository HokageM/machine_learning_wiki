---
title: Least Squares Regression (LSR)
type: topic
tags: [supervised, regression, linear-model, least-squares]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh1, wdh2, wdh3]
exam_relevance: high
---

# Least Squares Regression (LSR)

> A linear model fit by minimising the sum of squared errors between predictions
> and targets.

## Intuition
Fit a line (1D) or hyperplane (multi-D) through the data so that the total
squared vertical distance to the points is as small as possible.

## Formal definition / math

### 1D case
- Model class: $\mathcal{F} = \{ f : \mathbb{R} \to \mathbb{R} \mid f(x) = wx + b,\; w,b \in \mathbb{R} \}$.
- Prediction: $\hat{y} = f(x) = wx + b$.
- Loss: $\ell(y, \hat{y}) = \tfrac12 (y - \hat{y})^2$.
- Objective:
$$\min_{w,b} \sum_{i=1}^{n} \tfrac12\big(y^i - (wx^i + b)\big)^2$$
- Closed-form solution:
$$w = \frac{\sum_i (y^i - \bar y)\,x^i}{\sum_i (x^i - \bar x)\,x^i}, \qquad b = \bar y - w\bar x,$$
where $\bar x, \bar y$ are the means of the $x^i, y^i$.

### Multidimensional case
- Input space $\mathcal{X} = \mathbb{R}^d$, output space $\mathcal{Y} = \mathbb{R}$,
  $x^i = (x^i_1, \dots, x^i_d) \in \mathbb{R}^d$.
- Model class (all linear functions):
  $\mathcal{F} = \{ f : \mathbb{R}^d \to \mathbb{R} \mid f(x) = x^\top w + b,\; w \in \mathbb{R}^d,\, b \in \mathbb{R} \}$
  ($w$ = weights, $b$ = offset).
- Absorb the bias: augment $\tilde{x}^i = (x^i_1, \dots, x^i_d, 1)^\top$ and
  $\tilde{w} = \binom{w}{b} \in \mathbb{R}^{d+1}$, giving
  $\min_{\tilde{w}} \sum_i \tfrac12 (y^i - \tilde{x}^{i\top}\tilde{w})^2 = \min_{w} \tfrac12 \lVert Xw - y \rVert^2.$

## Algorithm / procedure (normal equations)
Solve by taking the gradient and setting it to zero:
$$\nabla L = X^\top (Xw - y) \overset{!}{=} 0 \iff (X^\top X)\,w = X^\top y.$$
Solve the linear system $(X^\top X)w = X^\top y$ (e.g. Gaussian elimination).

## Assumptions & when to use
- Linear relationship between features and target; squared-error loss (sensitive
  to outliers). A concrete model class realising the [[inductive-bias]] of a
  "simple" linear input–output relationship (see [[foundations-of-ml]]).
- The system always has a solution because the objective is [[convexity|convex]] —
  see Exercise 3 in [[least-squares-regression-qa]].

## Solving by gradient descent (alternative to the normal equations)
Besides the closed-form normal equations, LSR can be solved iteratively with
[[gradient-descent]] ([[wdh2]]). With $L(w) = \tfrac12\lVert Xw - y\rVert^2$:
- Gradient: $\nabla L(w) = X^\top(Xw - y)$ (derived in [[matrix-calculus]]).
- Hessian: $\nabla^2 L(w) = X^\top X$, which is symmetric and
  [[positive-semidefinite-matrix|PSD]].
- Therefore $L$ is [[convexity|convex]], and gradient descent **always finds the
  true global minimum**.

## Extensions (non-linear fits and regularization)
LSR is the computational core of several later methods ([[wdh3]]):
- [[polynomial-regression]] and [[basis-functions]] apply a feature map, then
  solve exactly this linear problem $\min_w \tfrac12\lVert Xw - y\rVert^2$ on the
  mapped features.
- [[regularization|Ridge regression]] adds an L2 penalty, giving the always-
  invertible closed form $w = (X^\top X + \lambda n I)^{-1} X^\top y$ (derivation
  in [[regularization-qa]]).
- The generalization behaviour of LSR is analysed by the
  [[bias-variance-tradeoff]] and controlled via [[model-selection]] /
  [[cross-validation]].

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Closed-form solution; convex objective with a global minimum.
- **+** Simple, interpretable weights (see Exercise 1).
- **−** Assumes linearity; squared loss is sensitive to outliers.
- **−** Solving the normal equations costs $O(nd^2 + nd + d^3)$ (see below).

### Computational complexity
$O(nd^2 + nd + d^3)$, from:
- $X^\top X$: $O(nd^2)$
- $X^\top y$: $O(nd)$
- solving $Aw = b$ with Gaussian elimination: $O(d^3)$

## Worked examples
Exercises from [[wdh1]] (full solutions in [[least-squares-regression-qa]]):
- **Ex 1 — Interpreting parameters.** $w$ = strength and direction of the
  relationship between each feature and the target; $b$ = baseline prediction
  when all features are zero.
- **Ex 2 — Gradient derivation.** Show $\nabla L = X^\top (Xw - y)$ via the
  chain rule on $L = \tfrac12 \sum_j (y_j - x_j^\top w)^2$.
- **Ex 3 — Existence of a solution.** The normal equations always have a
  solution (unique if $X^\top X$ invertible, otherwise infinitely many; never
  none, by convexity).
- **Ex 4 — LSR in Python.** Add a bias column and solve; or use
  `np.linalg.lstsq(X, y)[0]`.

## Common exam questions
See [[least-squares-regression-qa]].

## Related
- [[foundations-of-ml]]
- [[inductive-bias]]
- [[least-squares-regression-qa]]
- [[gradient-descent]]
- [[convexity]]
- [[matrix-calculus]]
- [[polynomial-regression]]
- [[basis-functions]]
- [[regularization]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh1]]
- [[wdh2]]
- [[wdh3]]
