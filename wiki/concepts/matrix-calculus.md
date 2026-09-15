---
title: Matrix Calculus (Computing Gradients)
type: concept
tags: [optimization, gradient, matrix-calculus, jacobian]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: high
---

# Matrix Calculus (Computing Gradients)

> The mechanics of differentiating scalar- and vector-valued functions of vectors
> — needed to compute the gradients that drive [[gradient-descent]].

## Definition
For a scalar function $L : \mathbb{R}^d \to \mathbb{R}$, the gradient collects the
partial derivatives:
$$\nabla L = \left( \frac{\partial L}{\partial w_1}, \dots, \frac{\partial L}{\partial w_d} \right)^\top.$$

For a vector-valued function $L : \mathbb{R}^d \to \mathbb{R}^m$, the **Jacobian**
$L'$ (general case) stacks the partials:
$$L' = \begin{pmatrix} \partial L_1/\partial w_1 & \cdots & \partial L_m/\partial w_1 \\ \vdots & & \vdots \\ \partial L_1/\partial w_d & \cdots & \partial L_m/\partial w_d \end{pmatrix}.$$
The notes use **denominator layout** — *be careful with the transpose signs*.

## Common derivatives (memorise these)
| Function $L(w)$ | Gradient $\nabla L(w)$ |
|---|---|
| $w_1^2 + w_2^2$ | $(2w_1,\, 2w_2)^\top$ |
| $\lVert w\rVert_2^2 = w^\top w$ | $2w$ |
| $w^\top A w$ | $(A + A^\top)\,w$ |
| $\lVert Xw - y\rVert^2$ | $2X^\top(Xw - y)$ |

**Product rule (scalar case)** for $w \cdot A \cdot w$: differentiate each factor,
$\;\mathrm{d}(w\!\cdot\! A\!\cdot\! w) = w\cdot A + A\cdot w$. Note $Aw$ differentiates
to $A^\top$ in denominator layout.

## Worked derivation: least-squares gradient
$$L(w) = \lVert Xw - y\rVert^2 = (Xw - y)^\top(Xw - y) = w^\top X^\top X w - y^\top X w - w^\top X^\top y + y^\top y.$$
Differentiating (using $X^\top X$ symmetric):
$$\nabla L(w) = 2 X^\top X\,w - 2 X^\top y = 2 X^\top (Xw - y).$$

## Why it matters
Every step of [[gradient-descent]] and the [[subgradient-method]] needs a
gradient. The Hessian (matrix of second derivatives) built from these rules is the
basis of the [[convexity]] test via [[positive-semidefinite-matrix|PSD]].

## Related
- [[gradient-descent]]
- [[positive-semidefinite-matrix]]
- [[least-squares-regression]]
- [[optimization-qa]]

## Sources
- [[wdh2]]
