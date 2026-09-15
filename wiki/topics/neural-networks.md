---
title: "Neural Networks"
type: topic
tags: [supervised-learning, neural-networks, deep-learning, activation-functions, universal-approximation, classification, non-linear-models]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh12]
exam_relevance: high
---

# Neural Networks

## Intuition
A **neural network (NN)** is a flexible **model class** $\mathcal{F}$ for
[[foundations-of-ml|supervised learning]]: given input space $X$, output space
$Y$, and training data $(x^i,y^i)_{i=1..n}\subset X\times Y$, learn a function
$f:X\to Y$ from $\mathcal{F}$ that fits the examples. The class $\mathcal{F}$ must
be **selected well** for the problem — NNs are attractive because, by adding
neurons and layers, the *same* architecture can represent almost anything.

The **simplest NN** is a single **linear function**
$$x\mapsto x^\top w+b,\qquad x,w\in\mathbb{R}^d,\ b\in\mathbb{R}.$$
Drawn as a graph: inputs $x_1,x_2$ feed one node computing $x^\top w+b$, which
outputs $\hat y$.

## From linear to non-linear
- **Classification.** Add a **non-linear** mapping that squashes
  $\mathbb{R}\to[0,1]$, e.g. the **sigmoid** $\sigma(x)=\dfrac{1}{1+\exp(-x)}$
  (see [[activation-functions]]). The output $\sigma(x^\top w+b)$ is read as the
  **probability of belonging to class 0 or 1**. A single such neuron solves any
  **linearly separable** task — it is essentially
  [[logistic-regression]] / a linear [[support-vector-machine|SVM]].
- **More complex boundaries.** Introduce **more neurons** and **combine their
  outputs with another neuron**:
  - each neuron in the **first (hidden) layer** defines a **halfspace**;
  - the **second layer combines** those halfspaces;
  - with **enough neurons** you can model **any decision boundary**
    (universal-approximation intuition);
  - you can also **stack more layers** on top of each other.
- **Logical-circuit analogy.** Think of a deep NN as a logical circuit: using more
  **layers** can drastically **reduce the number of neurons** needed for the same
  expressiveness (classic examples: **XOR**, checkerboard data). Deeper nets are
  also often **easier to optimize** — it is easier to find good $w_i,b_i$.

## Terminology
- **Neuron** — a single unit computing $g(x^\top w+b)$.
- **Layer** — a group of neurons; **input layer**, **hidden layer(s)**, **output
  layer**.
- **[[activation-functions|Activation function]]** $g$ — the non-linearity.
  **Without activations, stacking layers is pointless** — the composition of
  linear maps is again linear.

## Formal expression
A neural network maps input data to output data, i.e. a function
$f:\mathbb{R}^d\to\mathbb{R}$.
- **One neuron:**
  $$l(x;w,b)=g\!\left(x^\top w+b\right),\qquad g=\text{activation function}.$$
- **One layer** (many neurons, weight matrix $W$, bias vector $b$):
  $$l(x;W,b)=g\!\left(x^\top W+b\right).$$
- **Many layers:** compose one-layer maps, alternating linear maps and
  activations.

## Training
Learning = **minimize a loss function** over the training data,
$$\min_{W,b}\ \frac1n\sum_{i=1}^{n} l\!\left(W,b;x^i\right).$$
- This is usually a **non-convex** optimization problem (see [[convexity]]) with
  **many local minima and saddle points**.
- Counter-intuitively, one **can show that adding more neurons actually makes the
  optimization problem easier** (over-parameterization smooths the landscape).
- We need an **[[optimization-for-ml|optimization method]]** and, for it, the
  ability to **evaluate the function value and its gradient**. The gradient is
  computed efficiently by **[[backpropagation]]** (reverse-mode autodiff), and the
  minimization is run with **[[stochastic-gradient-descent|SGD]]** / Adam.

## Strengths / weaknesses
- **+** Extremely flexible model class; one architecture family covers regression,
  classification, and complex non-linear boundaries; depth buys expressiveness
  cheaply; scales to huge data with SGD.
- **–** Non-convex training (local minima, saddle points); many design choices
  (width, depth, activation); needs [[backpropagation]] and lots of memory to
  store intermediate activations; less interpretable than linear models.

## Common exam questions
- **Why do we need activation functions?** *(Without a non-linearity, multiple
  layers collapse to a single linear map — see [[activation-functions]].)*
- **What does a single sigmoid neuron compute, and to what classical model does it
  correspond?** *(Probability $\sigma(x^\top w+b)$ of class 1 —
  [[logistic-regression]] / linear SVM.)*
- **Why can a two-layer NN model any decision boundary?** *(First layer = many
  halfspaces; second layer combines them.)*
- **Why prefer more layers over more neurons in one layer?** *(Depth reduces the
  neuron count needed for the same expressiveness — e.g. XOR.)*
- **Why is NN training hard?** *(Non-convex loss with local minima / saddle
  points.)*

## Related
- [[activation-functions]]
- [[backpropagation]]
- [[stochastic-gradient-descent]]
- [[logistic-regression]]
- [[support-vector-machine]]
- [[optimization-for-ml]]
- [[risk-minimization]]

## Sources
- [[wdh12]]
