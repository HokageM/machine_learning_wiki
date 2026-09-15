---
title: Optimization for Machine Learning
type: topic
tags: [optimization, loss-function, gradient-descent]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: high
---

# Optimization for Machine Learning

> Training a model means minimising a loss function $L(w)$ over the parameters
> $w$. When there is no closed-form solution, we use iterative optimization.

## Intuition
Learning a model reduces to an optimization problem: find the weights $w$ that
make the loss as small as possible. Sometimes we can solve
$\nabla L(w) = 0$ in closed form (e.g. the normal equations of
[[least-squares-regression]]), but **setting the gradient to zero does not always
work** — either it is not a system of linear equations, or it is not
computationally efficient to solve. We then resort to iterative optimization
methods, chiefly [[gradient-descent]].

## Formal definition / math
The general problem:
$$\min_{w \in \mathbb{R}^d} L(w).$$

Example:
$$\min_{w \in \mathbb{R}^2} \; w_1^2 + 2\,w_2^2,$$
whose level sets are nested ellipses around the minimum at the origin.

## Algorithm / procedure
The workhorse is [[gradient-descent]]:
1. Compute the gradient $\nabla L$ at the current point $w^t$.
2. The gradient points in the direction of steepest **ascent**, so step a small
   amount in the **negative** gradient direction:
   $$w^{t+1} = w^t - \gamma_t \, \nabla L(w^t).$$
3. Repeat until convergence.

## Assumptions & when to use
Use iterative optimization whenever the closed-form solution is unavailable or
too expensive. Convergence to the *global* minimum is guaranteed when the loss is
[[convexity|convex]] (see the five questions below).

## The five key questions
The notes frame optimization for ML around five questions:
1. **How do we compute the gradient?** → [[matrix-calculus]].
2. **How do we pick the step length $\gamma_t$?** → [[line-search]].
3. **Does it always converge?** → Yes, on [[convexity|convex]] functions.
4. **How fast does it converge?** → Depends on curvature / conditioning.
5. **Can we do better?** → Line searches, second-order info, etc.

## Related
- [[gradient-descent]]
- [[convexity]]
- [[matrix-calculus]]
- [[line-search]]
- [[subgradient-method]]
- [[least-squares-regression]]
- [[risk-minimization]]

## Sources
- [[wdh2]]
