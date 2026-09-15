---
title: Convexity
type: topic
tags: [optimization, convexity, convex-set, convex-function]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: high
---

# Convexity

> Convexity is the property that makes optimization *tractable*: on a convex
> problem, gradient descent converges to a global optimum and every local minimum
> is global.

## Intuition
A set is convex if the straight line between any two of its points stays inside
the set. A function is convex if its graph never lies above the chord connecting
two points — a "bowl" shape. Convexity is exactly what rules out the local-minima
trap that [[gradient-descent]] can otherwise fall into.

## Formal definition / math

### Convex set
A set $C$ is **convex** if the line segment between any two points of $C$ lies in
$C$: for all $x, y \in C$ and any $\lambda$ with $0 \le \lambda \le 1$,
$$\lambda x + (1-\lambda) y \in C.$$

### Convex function
A function $f : \mathbb{R}^d \to \mathbb{R}$ is **convex** if
1. $\operatorname{dom}(f)$ is a convex set, and
2. for all $x, y \in \operatorname{dom}(f)$ and $\lambda \in [0,1]$,
$$f(\lambda x + (1-\lambda) y) \le \lambda f(x) + (1-\lambda) f(y)$$
(the function lies below its chords).

### Local vs. global minimum
Let $\min_{x \in X} f(x)$, $X \subseteq \mathbb{R}^d$, be an optimization problem.
- $x^\ast$ is a **local minimizer** if there is $\varepsilon > 0$ such that
  $f(x^\ast) \le f(y)$ for all $y \in X$ with $\lVert x^\ast - y\rVert \le \varepsilon$.
- $x^\ast$ is a **global minimizer** if $f(x^\ast) \le f(y)$ for all $y \in X$.

## Key theorems
- **Theorem.** Every local minimum of a convex function is also a global minimum.
  (Proved in Ex 4 — see [[optimization-qa]].)
- **Critical points.** Let $f$ be differentiable over an open domain. A point $x$
  is a **critical point** if $\nabla f(x) = 0$. If $f$ is *convex* and
  differentiable, then **every critical point is a global minimum** — so
  "$\nabla f = 0$" is sufficient for optimality.

## Detecting convexity (the Hessian test)
Suppose $\operatorname{dom}(f)$ is open and $f$ is twice differentiable, so the
Hessian $\nabla^2 f(x)$ exists everywhere. Then $f$ is convex **iff**
$\operatorname{dom}(f)$ is convex and
$$\nabla^2 f(x) \succeq 0 \quad \text{(positive semidefinite) for all } x.$$
See [[positive-semidefinite-matrix]] for the PSD test (all eigenvalues $\ge 0$).

The **2nd-order Taylor approximation** explains why:
$$f(x + \Delta x) \approx f(x) + \nabla f(x)^\top \Delta x + \tfrac12 \Delta x^\top \nabla^2 f(x)\,\Delta x,$$
so a PSD Hessian means the function curves upward (locally quadratic and convex).

## Assumptions & when to use
Establishing convexity of a loss lets you (a) trust gradient descent to reach the
global optimum, and (b) certify optimality via $\nabla f = 0$. This is why
[[least-squares-regression]] (Hessian $X^\top X \succeq 0$) is so well behaved.

## Worked examples
From Ex 2 ([[optimization-qa]]):
- **Convex sets:** $\mathbb{R}$ ✓, unit ball $\{w : \lVert w\rVert_2 \le 1\}$ ✓,
  $\ell_1$-ball $\{w : \lVert w\rVert_1 \le 1\}$ ✓; **not** convex: $\mathbb{Q}$,
  $\mathbb{Z}$, unit sphere $\{w : \lVert w\rVert_2 = 1\}$.
- **Convex functions** (via Hessian PSD): $\lVert w\rVert^2$ ✓,
  $w_1+w_2+w_3$ ✓ (Hessian $=0$), $w^\top \operatorname{diag}(c)\,w$ ✓ for $c>0$;
  **not** convex: $w_1 w_2 w_3$.

## Common exam questions
- Define a convex set / convex function.
- State and prove: every local minimum of a convex function is global (Ex 4).
- Is a given set / function convex? Justify (line-segment test / Hessian PSD).
- Why is convexity important for gradient descent?

## Related
- [[gradient-descent]]
- [[optimization-for-ml]]
- [[positive-semidefinite-matrix]]
- [[least-squares-regression]]
- [[optimization-qa]]

## Sources
- [[wdh2]]
