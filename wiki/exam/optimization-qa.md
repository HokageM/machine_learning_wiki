---
title: "Exam Q&A: Optimization (Ex 2)"
type: exam
tags: [exam, optimization, gradient, convexity, proof]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: high
---

# Exam Q&A: Optimization (Ex 2)

Worked solutions to exercise set **Ex 2** from [[wdh2]]. Topic pages:
[[optimization-for-ml]], [[gradient-descent]], [[convexity]],
[[matrix-calculus]], [[positive-semidefinite-matrix]].

## Ex 1 — Compute the gradients
Using the rules in [[matrix-calculus]]:

1. $L(w) = \lVert w\rVert_2^2 = w_1 w_1 + w_2 w_2 + w_3 w_3 + \dots$
   $$\nabla L(w) = 2w.$$
2. $L(w) = w_1 + w_2 + w_3$
   $$\nabla L(w) = (1, 1, 1)^\top.$$
3. $L(w) = w_1 w_2 w_3$
   $$\nabla L(w) = (w_2 w_3,\; w_1 w_3,\; w_1 w_2)^\top.$$

## Ex 2 — Which sets are convex?
Apply the line-segment test $\lambda x + (1-\lambda)y \in C$ for all $\lambda\in[0,1]$
([[convexity]]).

| Set | Convex? | Reason |
|---|---|---|
| $\mathbb{R}$ | **Yes** | Closed under addition and scalar multiplication; $\lambda x + (1-\lambda)y \in \mathbb{R}$. |
| $\mathbb{Q}$ | **No** | E.g. a convex combination can be irrational: $\pi \notin \mathbb{Q}$. |
| $\mathbb{Z}$ | **No** | E.g. midpoint of $1$ and $2$ is $1.5 \notin \mathbb{Z}$. |
| $\{w \in \mathbb{R}^d : \lVert w\rVert_2 \le 1\}$ (ball) | **Yes** | The unit ball is convex. |
| $\{w \in \mathbb{R}^d : \lVert w\rVert_2 = 1\}$ (sphere) | **No** | The midpoint of two antipodal points has norm $< 1$, leaving the sphere. |
| $\{w \in \mathbb{R}^d : \lVert w\rVert_1 \le 1\}$ ($\ell_1$-ball) | **Yes** | Norm balls are convex. |

## Ex 3 — Which functions $\mathbb{R}^3 \to \mathbb{R}$ are convex?
Test via the Hessian ([[positive-semidefinite-matrix]]): $f$ convex $\iff$
$\nabla^2 f \succeq 0$.

1. $L(w) = \lVert w\rVert_2^2$: $\nabla L = 2w$, $\nabla^2 L = 2I \succeq 0$
   (eigenvalues all $2$). **Convex.**
2. $L(w) = w_1 + w_2 + w_3$: $\nabla L = (1,1,1)^\top$, $\nabla^2 L = 0 \succeq 0$.
   **Convex** (affine).
3. $L(w) = w_1 w_2 w_3$: $\nabla^2 L = \begin{pmatrix} 0 & w_3 & w_2 \\ w_3 & 0 & w_1 \\ w_2 & w_1 & 0 \end{pmatrix}$.
   Then $x^\top \nabla^2 L\, x = 2x_1 x_2 w_3 + 2 x_2 x_3 w_1 + 2 x_1 x_3 w_2$,
   which can be negative (e.g. $w = (-1,-1,-1)$). **Not convex** (not PSD).
4. $L(w) = w^\top \operatorname{diag}(c)\, w = c\,w_1^2 + c\,w_2^2 + c\,w_3^2$:
   $\nabla L = 2c\,w$, $\nabla^2 L = 2c\,I \succeq 0$ for $c > 0$. **Convex.**

## Ex 4 — Every local minimum of a convex function is global
**Claim.** If $f$ is convex and $x$ is a local minimum, then $x$ is a global minimum.

**Proof (by contradiction).** Suppose $x$ is a local minimum but *not* a global
minimum. Then there exists a point $x'$ with $f(x') < f(x)$. Consider the segment
between $x$ and $x'$:
$$\tilde{x}(\lambda) = \lambda x' + (1-\lambda) x, \qquad \lambda \in [0,1].$$
Since $f$ is convex,
$$f(\tilde{x}(\lambda)) \le \lambda f(x') + (1-\lambda) f(x) < \lambda f(x) + (1-\lambda) f(x) = f(x).$$
So $f(\tilde{x}(\lambda)) < f(x)$ for every $\lambda \in (0,1]$. As $\lambda \to 0^+$,
$\tilde{x}(\lambda)$ lies in every neighbourhood of $x$, yet has strictly smaller
value — contradicting that $x$ is a local minimum. Hence no such $x'$ exists and
$x$ is a global minimum. $\blacksquare$

(Definitions used: convex function $f(\lambda x + (1-\lambda)y) \le \lambda f(x) + (1-\lambda)f(y)$;
local minimizer $\tilde{x}$: $f(\tilde{x}) \le f(x)$ for $x$ in a neighbourhood.)

## Related
- [[convexity]]
- [[gradient-descent]]
- [[matrix-calculus]]
- [[positive-semidefinite-matrix]]

## Sources
- [[wdh2]]
