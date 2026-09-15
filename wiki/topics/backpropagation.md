---
title: "Backpropagation & Automatic Differentiation"
type: topic
tags: [neural-networks, backpropagation, automatic-differentiation, reverse-mode, computational-graph, chain-rule, gradients]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh12]
exam_relevance: high
---

# Backpropagation & Automatic Differentiation

## Intuition
A [[neural-networks|neural network]] is just a **function** built by composing
elementary operations. To train it we need its **gradient**. **Backpropagation**
is **reverse-mode automatic differentiation (autodiff)**: evaluate the function on
a **forward pass**, then apply the **chain rule** backward through the
**computational graph** to accumulate derivatives — a **backward / reverse pass**.

## Computational graph
Break the function into intermediate variables $s_1,s_2,\dots$ (one per
elementary operation) and draw them as a graph.

- **Forward pass (evaluation).** Walk the graph left→right, computing each $s_k$
  and finally the output $f$.
- **Backward pass (differentiation).** Walk the graph right→left, multiplying the
  local derivative on each edge (chain rule) to get $\partial f/\partial(\cdot)$.

### Worked example a — $f(a)=\log(\sin(a^2))$
Intermediates $s_1=a^2$, $s_2=\sin(a^2)$. Graph:
$a \xrightarrow{\,2a\,} (\cdot)^2=s_1 \xrightarrow{\,\cos(s_1)\,} \sin(s_1)=s_2
\xrightarrow{\,1/s_2\,} \log(s_2)=f.$
Multiplying the edge derivatives (backward pass):
$$\frac{df}{da}=\frac{1}{\sin(a^2)}\cdot\cos(a^2)\cdot 2a.$$

### Worked example b — $f(a,b)=\log(\sin(a\cdot b))$
Intermediates $s_1=a\cdot b$, $s_2=\sin(a\cdot b)$. The multiply node has **two
inputs**, so each variable gets its own backward path:
$$\frac{df}{da}=\frac{1}{\sin(ab)}\cos(ab)\cdot b,\qquad
\frac{df}{db}=\frac{1}{\sin(ab)}\cos(ab)\cdot a.$$

> **Symbolic differentiation and autodiff are basically the same** — *when* the
> symbolic engine is allowed to **reuse common subexpressions** (e.g. compute
> $\sin(ab)$ once). Autodiff makes that sharing automatic and keeps the derivative
> the same size as the function.

## Single sigmoid neuron (scalar)
Loss $f(x,w,b,y)=\bigl(\sigma(xw+b)-y\bigr)^2$, $x\in\mathbb{R}^n$,
$y\in\{0,1\}$, with $s_2=xw+b$, $s_4=\sigma(xw+b)-y$. Using
$\sigma'=\sigma(1-\sigma)$ and the chain rule:
$$\frac{\partial f}{\partial w}=2\bigl(\sigma(xw+b)-y\bigr)\cdot
\sigma(xw+b)\bigl(1-\sigma(xw+b)\bigr)\cdot x,$$
$$\frac{\partial f}{\partial b}=2\bigl(\sigma(xw+b)-y\bigr)\cdot
\sigma(xw+b)\bigl(1-\sigma(xw+b)\bigr)\cdot 1.$$

## One-layer network (vectorized)
Loss $L(x,W,b,y)=\bigl\lVert\sigma(x^\top W+b^\top)-y^\top\bigr\rVert^2$,
$x\in\mathbb{R}^n$, $y\in\{0,1\}^d$, with $s_2=x^\top W+b^\top$,
$s_4=\sigma(x^\top W+b^\top)-y^\top$. The gradients use the **element-wise
(Hadamard) product** $\odot$:
$$\frac{\partial L}{\partial W}=x\Bigl(\sigma(x^\top W+b^\top)\odot
\bigl(1-\sigma(x^\top W+b^\top)\bigr)\odot 2\bigl(\sigma(x^\top W+b^\top)-y^\top\bigr)\Bigr),$$
$$\frac{\partial L}{\partial b}=\sigma(x^\top W+b^\top)\odot
\bigl(1-\sigma(x^\top W+b^\top)\bigr)\odot 2\bigl(\sigma(x^\top W+b^\top)-y^\top\bigr).$$
Handy matrix-derivative rules (see [[matrix-calculus]]):
$$\frac{d}{dx}\bigl(x^\top w\bigr)=w^\top,\qquad
\frac{d}{dw}\bigl(x^\top w\bigr)=x.$$
The **same procedure extends to many layers** — just keep applying the chain rule
layer by layer.

## Summary / properties
- **Forward pass** evaluates the function; **reverse pass** computes the
  derivative via **reverse-mode autodiff**.
- Computing the gradient costs **only a constant factor (≈2) more** than
  evaluating the function itself — cheap regardless of the number of parameters.
- **Must store all intermediate results** ($s_1,s_2,\dots$) for the backward pass
  → **large memory consumption** (the main practical cost).

## Common exam questions
- **What are the two passes of backprop?** *(Forward = evaluate + cache
  intermediates; backward = chain-rule derivatives.)*
- **Differentiate $\log(\sin(a^2))$ with a computational graph.** *(See example
  a: $\frac{1}{\sin(a^2)}\cos(a^2)\,2a$.)*
- **How much more expensive is the gradient than the function value?** *(Only a
  constant factor ≈2.)*
- **What is the main memory cost of backprop?** *(Storing every intermediate
  activation for the reverse pass.)*
- **Why is $\sigma'=\sigma(1-\sigma)$ convenient?** *(Reuses the already-computed
  forward activation — a shared subexpression.)*

## Related
- [[neural-networks]]
- [[stochastic-gradient-descent]]
- [[matrix-calculus]]
- [[activation-functions]]
- [[gradient-descent]]
- [[optimization-for-ml]]

## Sources
- [[wdh12]]
