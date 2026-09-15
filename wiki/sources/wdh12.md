---
title: "Source: Machine Learning Wdh 12"
type: source
tags: [revision, supervised-learning, neural-networks, backpropagation, automatic-differentiation, stochastic-gradient-descent, activation-functions]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh12.pdf
---

# Source: Machine Learning Wdh 12

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module. 5 pages, scanned. Covers **Neural Networks** end to
end: architecture and intuition, **activation functions**, formal expression,
**backpropagation / automatic differentiation** (with worked derivative
examples), and the **stochastic gradient descent (SGD)** optimizer.

## What it is
Revision sheet 12 walks through neural networks in four blocks:

1. **NN architecture & intuition** — from a single linear neuron
   $x\mapsto x^\top w+b$ to sigmoid classification, then more neurons / layers for
   complex decision boundaries (halfspaces combined by later layers; universal
   approximation; logical-circuit / XOR intuition).
2. **Terminology & formal expression** — neuron, layer, input/hidden/output layer;
   activation functions; one-neuron $l(x;w,b)=g(x^\top w+b)$ and one-layer
   $l(x;W,b)=g(x^\top W+b)$ maps; training as non-convex loss minimization.
3. **Computing derivatives** — backpropagation as reverse-mode autodiff on a
   computational graph, with worked examples $\log(\sin(a^2))$, $\log(\sin(ab))$,
   a single sigmoid neuron, and a vectorized one-layer network; forward/reverse
   pass; cost and memory properties.
4. **Optimizer** — full-batch gradient descent is expensive on large sums, so
   sample a mini-batch $S$ to form a stochastic gradient → **SGD**; learning rate,
   why line search fails, Adam.

## Topics covered
- [[neural-networks]] — architecture, activation, universal approximation, formal one-neuron / one-layer maps, non-convex training.
- [[backpropagation]] — reverse-mode autodiff on a computational graph; worked derivative examples; forward/reverse pass; cost ≈2× function, large memory.
- [[stochastic-gradient-descent]] — mini-batch sampling of the summed loss; learning rate; line search fails; Adam.
- [[activation-functions]] — non-linearity $g$; sigmoid $\sigma$; without it layers collapse to a linear map.

## Key formulas / definitions
- **Simple NN (linear neuron):** $x\mapsto x^\top w+b$, $x,w\in\mathbb{R}^d$, $b\in\mathbb{R}$.
- **Sigmoid activation:** $\sigma(x)=\dfrac{1}{1+\exp(-x)}\in[0,1]$, with
  $\sigma'(x)=\sigma(x)(1-\sigma(x))$.
- **One neuron:** $l(x;w,b)=g(x^\top w+b)$; **one layer:** $l(x;W,b)=g(x^\top W+b)$.
- **Training objective:** $\min_{W,b}\frac1n\sum_{i=1}^n l(W,b;x^i)$ — non-convex,
  many local minima & saddle points.
- **Single-neuron gradients** for $f=(\sigma(xw+b)-y)^2$:
  $\partial f/\partial w=2(\sigma(xw+b)-y)\,\sigma(xw+b)(1-\sigma(xw+b))\,x$,
  $\partial f/\partial b$ same with factor $1$.
- **One-layer gradients** (Hadamard product $\odot$) for
  $L=\lVert\sigma(x^\top W+b^\top)-y^\top\rVert^2$:
  $\partial L/\partial W=x\bigl(\sigma\odot(1-\sigma)\odot 2(\sigma-y^\top)\bigr)$,
  with $\sigma=\sigma(x^\top W+b^\top)$.
- **Matrix-derivative rules:** $\frac{d}{dx}(x^\top w)=w^\top$,
  $\frac{d}{dw}(x^\top w)=x$.
- **Backprop cost:** gradient ≈ **constant factor (≈2)** more than the function
  value; must **store all intermediates** → large memory.
- **SGD approximation:** $\frac{1}{|S|}\sum_{i\in S} l \approx \frac1n\sum_{i=1}^n l$
  for a random subset $S\subseteq\{1,\dots,n\}$; update with stochastic gradient;
  pick learning rate; line search does not work; Adam speeds it up.

## Exercises included
Two **worked derivative examples** (a, b) plus single-neuron and one-layer
gradient derivations — filed as worked examples in [[wdh12-qa]]. No formal
numbered exercise set.

## Open questions
- Exact multi-layer backprop bookkeeping (delta recursion across layers) is only
  sketched ("same for many layers").
- Adam's update rule (moment estimates) is named but not derived.
