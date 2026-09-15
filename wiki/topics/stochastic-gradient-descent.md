---
title: "Stochastic Gradient Descent (SGD)"
type: topic
tags: [optimization, sgd, stochastic-gradient-descent, mini-batch, adam, learning-rate, neural-networks]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh12]
exam_relevance: high
---

# Stochastic Gradient Descent (SGD)

## Intuition
Training a [[neural-networks|neural network]] means minimizing an **average loss**
over the data,
$$\min_{W,b}\ \frac1n\sum_{i=1}^{n} l\!\left(W,b;x^i\right).$$
We would run [[gradient-descent]], but **with lots of data, evaluating the loss
and its gradient can take a long time** — each step touches all $n$ examples.

**Key observation:** the objective is a **sum** (an average). So we can
**sample** it. Pick a **random subset** $S\subseteq\{1,\dots,n\}$ (a *mini-batch*)
and approximate:
$$\frac{1}{|S|}\sum_{i\in S} l\!\left(W,b;x^i\right)\;\approx\;
\frac1n\sum_{i=1}^{n} l\!\left(W,b;x^i\right),\qquad
\widehat{\nabla}\;\approx\;\nabla.$$
This is a **good approximation** of both the loss and its gradient. Replacing the
full gradient by this **stochastic gradient** gives **Stochastic Gradient Descent
(SGD)**.

## Algorithm
1. Initialize parameters $(W,b)$.
2. Sample a random mini-batch $S\subseteq\{1,\dots,n\}$.
3. Compute the stochastic gradient $\widehat{\nabla}=\frac{1}{|S|}\sum_{i\in S}
   \nabla l(W,b;x^i)$ (via [[backpropagation]]).
4. Update $(W,b)\leftarrow(W,b)-\eta\,\widehat{\nabla}$.
5. Repeat until convergence.

## Practical notes
- **Step size / learning rate $\eta$.** Must be **picked** (tuned).
  Crucially, **[[line-search]] does not work** here: the gradient is noisy /
  stochastic, so an exact line search along it is meaningless.
- **Speed-up variants like Adam** adapt the step size per parameter (using
  running estimates of gradient moments) and typically converge faster.
- **NN summary:** neural networks are trained with a **stochastic optimization
  method** — SGD (and its variants) is the workhorse of deep learning.

## Strengths / weaknesses
- **+** Each step is **cheap** (independent of $n$); scales to massive datasets;
  gradient noise can help **escape saddle points / shallow local minima**.
- **–** Noisy updates; requires **tuning** the learning rate (and schedule);
  cannot use exact line search; convergence is only *in expectation*.

## Common exam questions
- **Why use SGD instead of full-batch gradient descent?** *(The loss is a sum over
  $n$ points; sampling a mini-batch approximates the gradient cheaply, so each
  step is independent of $n$.)*
- **Why does line search fail for SGD?** *(The stochastic gradient is noisy — an
  exact line search along it is not meaningful.)*
- **What is Adam?** *(A speed-up variant of SGD with per-parameter adaptive step
  sizes.)*
- **Is the mini-batch gradient unbiased?** *(Yes — the expected stochastic
  gradient equals the full gradient.)*

## Related
- [[gradient-descent]]
- [[optimization-for-ml]]
- [[line-search]]
- [[neural-networks]]
- [[backpropagation]]
- [[risk-minimization]]

## Sources
- [[wdh12]]
