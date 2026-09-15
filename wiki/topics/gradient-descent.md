---
title: Gradient Descent
type: topic
tags: [optimization, gradient-descent, convexity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: high
---

# Gradient Descent

> An iterative optimization method that repeatedly steps in the negative gradient
> direction to minimise a loss function.

## Intuition
The gradient $\nabla L(w)$ points in the direction of greatest **ascent**. To
*minimise* $L$, we take a small step in the opposite direction. Repeating this
walks the parameters downhill toward a minimum. Geometrically, on a bowl-shaped
(convex) loss the iterates spiral into the bottom; on a non-convex loss they may
get stuck in a local minimum.

## Formal definition / math
Update rule:
$$w^{t+1} = w^t - \gamma_t \, \nabla L(w^t),$$
where $\gamma_t > 0$ is the **step length** (learning rate) at iteration $t$.

## Algorithm / procedure
1. Compute the gradient $\nabla L$ at the current point $w^t$ (see [[matrix-calculus]]).
2. Update: $w^{t+1} = w^t - \gamma_t \nabla L(w^t)$.
3. Repeat until convergence (e.g. gradient norm small).

Choosing $\gamma_t$ is its own problem — see [[line-search]].

## Assumptions & when to use
- With an appropriately small step length, gradient descent **converges to a
  global optimum on [[convexity|convex]] functions**.
- On non-convex functions it may **end up in a local minimum** (see
  [[convexity#Local vs. global minimum]]).
- Requires the loss to be differentiable. If not, use the [[subgradient-method]].

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Simple, general, and works in high dimensions.
- **+** Global optimum guaranteed on convex problems.
- **−** May stall in local minima / saddle points on non-convex losses.
- **−** Performance depends heavily on the step length and problem conditioning.

## Worked examples
- **Least Squares by gradient descent** ([[wdh2]]): with
  $L(w) = \tfrac12\lVert Xw - y\rVert^2$ we have $\nabla L = X^\top(Xw - y)$ and
  Hessian $\nabla^2 L = X^\top X$, which is symmetric and PSD. Hence $L$ is
  convex and gradient descent **always finds the true global minimum**. See
  [[least-squares-regression]].
- Gradient computations for Ex 1 are worked in [[optimization-qa]].

## Common exam questions
- Write down the gradient descent update rule.
- Why the negative gradient? (Direction of steepest descent.)
- When is convergence to the global minimum guaranteed? (Convex loss.)
- What can go wrong on a non-convex loss? (Local minima.)

## Related
- [[optimization-for-ml]]
- [[convexity]]
- [[line-search]]
- [[subgradient-method]]
- [[matrix-calculus]]

## Sources
- [[wdh2]]
