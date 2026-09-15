---
title: "Source: Machine Learning Wdh 2"
type: source
tags: [revision, optimization, gradient-descent, convexity, subgradient]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh2.pdf
---

# Source: Machine Learning Wdh 2

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus an exercise set ("Ex 2"). 11 pages, scanned.

## What it is
Revision sheet 2: **optimization for machine learning** — how to minimise loss
functions by gradient descent, why convexity matters, how to detect it, and what
to do when the loss is not differentiable (subgradients). Followed by four
exercises with worked solutions.

## Topics covered
- [[optimization-for-ml]] — why we need optimization, the general problem
  $\min_w L(w)$, the five key questions.
- [[gradient-descent]] — the update rule $w^{t+1} = w^t - \gamma_t \nabla L(w^t)$,
  convergence on convex functions.
- [[matrix-calculus]] — computing gradients, denominator layout, the Jacobian,
  common vector/matrix derivatives.
- [[convexity]] — convex sets, convex functions, local vs. global minima, and the
  theorem that every local minimum of a convex function is global.
- [[positive-semidefinite-matrix]] — PSD/PD, the eigenvalue test, and the Hessian
  test for convexity.
- [[line-search]] — exact and backtracking line search for choosing the step
  length.
- [[subgradient-method]] — optimizing non-differentiable convex functions.
- Applied recap: solving [[least-squares-regression]] by gradient descent (the
  loss is convex, so GD finds the true global minimum).

## Key formulas / definitions
- Gradient descent: $w^{t+1} = w^t - \gamma_t \nabla L(w^t)$.
- Common gradients: $\nabla \lVert w\rVert^2 = 2w$; $\nabla (w^\top A w) = (A + A^\top)w$.
- LSR gradient/Hessian: $\nabla L = X^\top(Xw - y)$, $\nabla^2 L = X^\top X$ (PSD).
- Convex set: $\lambda x + (1-\lambda)y \in C$ for all $x,y\in C$, $\lambda\in[0,1]$.
- Convex function: $f(\lambda x + (1-\lambda)y) \le \lambda f(x) + (1-\lambda)f(y)$.
- Convexity test: $\nabla^2 f(x) \succeq 0$ (PSD) everywhere on a convex domain.
- Subgradient: $g$ with $f(y) \ge f(x) + g^\top(y-x)\;\forall y$.

## Exercises included (Ex 2)
See [[optimization-qa]] for full worked solutions.
1. Compute gradients of $\lVert w\rVert^2$, $w_1+w_2+w_3$, and $w_1 w_2 w_3$.
2. Which sets are convex? ($\mathbb{R}$, $\mathbb{Q}$, $\mathbb{Z}$, unit ball,
   unit sphere, $\ell_1$-ball.)
3. Which functions $\mathbb{R}^3\to\mathbb{R}$ are convex? (via the Hessian PSD test.)
4. Proof: every local minimum of a convex function is also a global minimum.

## Open questions
- Momentum, Adam, and stochastic gradient descent are not covered — expected later.
- Strong convexity / convergence *rates* only mentioned qualitatively.
