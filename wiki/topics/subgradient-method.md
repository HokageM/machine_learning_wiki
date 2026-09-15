---
title: Subgradient Method
type: topic
tags: [optimization, subgradient, non-differentiable, convexity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: medium
---

# Subgradient Method

> A generalisation of [[gradient-descent]] to convex functions that are **not
> differentiable everywhere**, using subgradients in place of the gradient.

## Intuition
Many ML losses are not differentiable everywhere — e.g. the $\ell_1$ loss
$L(w) = \lVert Xw - y\rVert_1$ has kinks where the gradient does not exist. At such
points we replace the gradient by a **subgradient**: any slope of a line that
stays below the function. These problems are very common in ML.

## Formal definition / math

### Subgradient and subdifferential
Let $f : \mathbb{R}^d \to \mathbb{R}$. A vector $g \in \mathbb{R}^d$ is a
**subgradient** of $f$ at $x \in \operatorname{dom}(f)$ if
$$f(y) \ge f(x) + g^\top (y - x) \qquad \forall y \in \operatorname{dom}(f).$$
The set of all subgradients at $x$ is the **subdifferential** $\partial f(x)$.
- Where $f$ is differentiable, the subgradient equals the gradient.
- Where $f$ is not differentiable, $\partial f(x)$ is the **convex hull of the
  gradients of nearby points**. Formally, for convex $f$ with open domain,
  $$\partial f(x) = \operatorname{conv}\Big(\big\{ \lim_{n\to\infty} \nabla f(x_n) \;\big|\; \lim_{n\to\infty} x_n = x \big\}\Big).$$
  Intuition: *just take a point nearby and take its gradient.*

The convex hull of vectors $V = \{v_1,\dots,v_m\}$ is
$\operatorname{conv}(V) = \{ \sum_{i=1}^m \lambda_i v_i \mid \lambda_i \ge 0,\ \sum_i \lambda_i = 1 \}$.

### Update rule
$$w^{t+1} = w^t - \gamma_t \, g, \qquad g \in \partial L(w^t).$$

## Algorithm / procedure
Looks just like gradient descent, but with a subgradient $g$ instead of the
gradient, and typically a decreasing step schedule such as
$$\gamma_t = \frac{1}{\sqrt{t}}.$$

## Assumptions & when to use
Use when the (convex) objective is not differentiable. It **converges to the
global minimum on convex functions** with a suitable small step length.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Handles non-differentiable convex problems (very common in ML).
- **−** **Not a descent method**: the function value does *not* decrease at every
  iteration, so [[line-search]] strategies cannot be used.
- **−** Convergence guarantees are much slower than for gradient descent.
- **−** The norm of the subgradient does **not** tell you how close you are to the
  optimal solution (no reliable stopping signal).

## Common exam questions
- Define a subgradient and the subdifferential $\partial f(x)$.
- Give the subgradient method update rule; how does it differ from gradient descent?
- Why can line search not be used? (Not a descent method.)
- What step length is used and why is convergence slower?

## Related
- [[gradient-descent]]
- [[convexity]]
- [[line-search]]
- [[matrix-calculus]]

## Sources
- [[wdh2]]
