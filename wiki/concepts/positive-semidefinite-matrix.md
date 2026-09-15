---
title: Positive Semidefinite Matrix (PSD)
type: concept
tags: [linear-algebra, psd, eigenvalues, hessian, convexity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: high
---

# Positive Semidefinite Matrix (PSD)

> The matrix property used to certify [[convexity]]: a twice-differentiable
> function is convex iff its Hessian is positive semidefinite everywhere.

## Definition
A **symmetric** matrix $A$ is
- **positive semidefinite** (PSD, written $A \succeq 0$) if
  $$x^\top A x \ge 0 \quad \forall x,$$
- **positive definite** (PD, $A \succ 0$) if
  $$x^\top A x > 0 \quad \forall x \ne 0.$$

## Eigenvalue test
- A symmetric matrix is **PSD iff all its eigenvalues are $\ge 0$**.
- A symmetric matrix is **PD iff all its eigenvalues are $> 0$**.

Eigenvalues are the roots of the characteristic polynomial $\det(A - \lambda I) = 0$.
- $2\times2$ determinant: $\det\begin{pmatrix} a_1 & a_2 \\ b_1 & b_2\end{pmatrix} = a_1 b_2 - a_2 b_1$.
- $3\times3$ determinant: Sarrus' rule.

## Examples
- Identity $I \succeq 0$: $x^\top I x = \lVert x\rVert_2^2 \ge 0$.
- $\operatorname{diag}(1,3) \succeq 0$, $\operatorname{diag}(1,2,3) \succeq 0$ — diagonal with
  non-negative entries.
- $\begin{pmatrix} 2 & -1 \\ -1 & 2\end{pmatrix} \succeq 0$.
- **Gram matrices are PSD:** $A = X^\top X \succeq 0$ because
  $w^\top X^\top X w = (Xw)^\top(Xw) = \lVert Xw\rVert_2^2 \ge 0$. This is why the
  least-squares Hessian is PSD (see [[least-squares-regression]]).

## Use: detecting convexity via the Hessian
Suppose $\operatorname{dom}(f)$ is open and $f$ is twice differentiable, so the
**Hessian**
$$\nabla^2 f(x) = \left( \frac{\partial^2 f}{\partial x_i \partial x_j} \right)_{i,j}$$
exists at every $x$. Then $f$ is [[convexity|convex]] iff $\operatorname{dom}(f)$
is convex and
$$\nabla^2 f(x) \succeq 0 \quad \text{for all } x.$$
A PD Hessian ($\succ 0$) means the local quadratic (2nd-order Taylor) model curves
strictly upward. If the Hessian is not PSD, the function is not convex.

## Related
- [[convexity]]
- [[matrix-calculus]]
- [[least-squares-regression]]
- [[optimization-qa]]

## Sources
- [[wdh2]]
