---
title: "Exam Q&A: Backpropagation derivative examples (Wdh 12)"
type: exam
tags: [exam, neural-networks, backpropagation, automatic-differentiation, chain-rule, gradients, computational-graph]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh12]
exam_relevance: high
---

# Exam Q&A: Backpropagation derivative examples (Wdh 12)

Worked derivative examples from [[wdh12]], computed with a **computational graph**
and reverse-mode autodiff. Topic pages: [[backpropagation]], [[neural-networks]],
[[activation-functions]].

## Q1 — Differentiate $f(a)=\log(\sin(a^2))$

**Problem.** Using a computational graph, compute $df/da$.

**Solution.** Introduce intermediates $s_1=a^2$ and $s_2=\sin(a^2)$. Forward pass:
$$a \xrightarrow{(\cdot)^2} s_1 \xrightarrow{\sin} s_2 \xrightarrow{\log} f.$$
Local edge derivatives: $\dfrac{ds_1}{da}=2a$, $\dfrac{ds_2}{ds_1}=\cos(s_1)$,
$\dfrac{df}{ds_2}=\dfrac{1}{s_2}$. Multiply along the backward pass (chain rule):
$$\boxed{\ \frac{df}{da}=\frac{1}{\sin(a^2)}\cdot\cos(a^2)\cdot 2a.\ }$$

## Q2 — Differentiate $f(a,b)=\log(\sin(a\cdot b))$

**Problem.** Compute $df/da$ and $df/db$.

**Solution.** Intermediates $s_1=a\cdot b$, $s_2=\sin(a\cdot b)$. The multiply node
has **two inputs**, so the backward pass branches: the local derivative of $s_1$
w.r.t. $a$ is $b$, and w.r.t. $b$ is $a$. Hence
$$\boxed{\ \frac{df}{da}=\frac{1}{\sin(ab)}\cos(ab)\cdot b,\qquad
\frac{df}{db}=\frac{1}{\sin(ab)}\cos(ab)\cdot a.\ }$$
*Note:* symbolic differentiation gives the same result once **common
subexpressions** (here $\sin(ab)$) are shared — which is exactly what autodiff
does automatically.

## Q3 — Gradient of a single sigmoid neuron

**Problem.** For the squared loss of one neuron
$f(x,w,b,y)=\bigl(\sigma(xw+b)-y\bigr)^2$ with $x\in\mathbb{R}^n$, $y\in\{0,1\}$,
derive $\partial f/\partial w$ and $\partial f/\partial b$.

**Solution.** Let $s_2=xw+b$ and $s_4=\sigma(xw+b)-y$. Chain the derivatives of
$(\cdot)^2$, the sigmoid (using $\sigma'=\sigma(1-\sigma)$), and the affine part:
$$\boxed{\ \frac{\partial f}{\partial w}=2\bigl(\sigma(xw+b)-y\bigr)\,
\sigma(xw+b)\bigl(1-\sigma(xw+b)\bigr)\,x,\ }$$
$$\boxed{\ \frac{\partial f}{\partial b}=2\bigl(\sigma(xw+b)-y\bigr)\,
\sigma(xw+b)\bigl(1-\sigma(xw+b)\bigr)\cdot 1.\ }$$

## Q4 — Gradient of a one-layer network (vectorized)

**Problem.** For $L(x,W,b,y)=\bigl\lVert\sigma(x^\top W+b^\top)-y^\top\bigr\rVert^2$
with $x\in\mathbb{R}^n$, $y\in\{0,1\}^d$, give $\partial L/\partial W$ and
$\partial L/\partial b$.

**Solution.** With $s_2=x^\top W+b^\top$, $s_4=\sigma(s_2)-y^\top$ and the
**element-wise (Hadamard) product** $\odot$, and writing
$\sigma=\sigma(x^\top W+b^\top)$:
$$\boxed{\ \frac{\partial L}{\partial W}=x\Bigl(\sigma\odot(1-\sigma)\odot
2(\sigma-y^\top)\Bigr),\quad
\frac{\partial L}{\partial b}=\sigma\odot(1-\sigma)\odot 2(\sigma-y^\top).\ }$$
This uses the matrix rules $\frac{d}{dx}(x^\top w)=w^\top$ and
$\frac{d}{dw}(x^\top w)=x$, and **extends unchanged to many layers**.

## Q5 — Cost & memory of backpropagation

**Problem.** How expensive is computing the gradient compared to evaluating the
function, and what is the dominant memory cost?

**Solution.** Reverse-mode autodiff computes the full gradient in
$$\boxed{\ \approx 2\times\ \text{the cost of one forward evaluation},\ }$$
i.e. only a **constant factor** more, **independent of the number of parameters**.
The price is memory: **all intermediate results** of the forward pass must be
**stored** for the backward pass, giving **large memory consumption**.

## Related
- [[backpropagation]]
- [[neural-networks]]
- [[activation-functions]]
- [[matrix-calculus]]
- [[stochastic-gradient-descent]]

## Sources
- [[wdh12]]
