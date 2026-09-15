---
title: Basis Functions
type: topic
tags: [supervised, regression, feature-map, non-linear, model-complexity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Basis Functions

> Generalise the polynomial trick: replace the raw input with the outputs of a
> chosen set of functions, then fit a linear model on top.

## Intuition
[[polynomial-regression|Polynomial regression]] is a special case of a broader
idea. The powers $x^d, \dots, x, 1$ are just one family of feature functions. We
can pick **any** functions $f_1, \dots, f_d$ (e.g. $\sin, \cos, \sqrt{\cdot}$,
Gaussians) and still fit a linear model in the weights — so the design-matrix
machinery of [[least-squares-regression]] works unchanged.

## Formal definition / math
- Choose $d$ basis functions $f_1, \dots, f_d$.
- Model: linear combination of the basis functions,
$$f(x) = w_1 f_1(x) + w_2 f_2(x) + \dots + w_d f_d(x).$$
- **Feature map:** $x \mapsto (f_1(x), \dots, f_d(x))$.
- Design matrix and objective:
$$X = \begin{pmatrix} f_1(x^1) & f_2(x^1) & \cdots & f_d(x^1) \\
  \vdots & & & \vdots \\ f_1(x^n) & f_2(x^n) & \cdots & f_d(x^n) \end{pmatrix},
  \qquad \min_w \tfrac12\lVert Xw - y\rVert^2.$$
- Polynomial regression is recovered by choosing $f_k(x) = x^{k}$.

## Algorithm / procedure
1. Pick the basis functions $f_1, \dots, f_d$ (this fixes the model class /
   complexity).
2. Evaluate them on the data to build $X$.
3. Solve $\min_w \tfrac12\lVert Xw - y\rVert^2$ as ordinary linear LSR.

## Assumptions & when to use
- Use when domain knowledge suggests a good basis (e.g. periodic data →
  $\sin/\cos$).
- "Just use many basis functions and we can model anything" — but the more
  flexible the model, the higher the variance.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Extremely flexible: with enough basis functions, model (almost) any
  function.
- **+** Still a linear (convex) problem in the weights → same closed form as LSR.
- **−** Flexibility cuts both ways: as the model becomes as flexible as possible,
  the [[bias-variance-tradeoff|bias]] goes to $0$ but the **variance goes up**,
  so the total error goes up → [[overfitting-underfitting|overfitting]].
- **−** Need to choose *which* and *how many* basis functions — a model-selection
  problem.

## Worked examples
- Fourier-style fit: $f(x) = w_1 \sin(x) + w_2 \cos(x) + w_3$ — three basis
  functions $\sin, \cos, 1$; build $X$ and solve.

## Common exam questions
- *How do basis functions generalise polynomial regression?* Polynomials use
  $f_k(x) = x^k$; basis functions allow any $f_k$.
- *What is the downside of using very many basis functions?* Bias $\to 0$ but
  variance (and total error) increase — overfitting.

## Related
- [[polynomial-regression]]
- [[least-squares-regression]]
- [[overfitting-underfitting]]
- [[bias-variance-tradeoff]]
- [[regularization]]
- [[kernel-methods]]

## Sources
- [[wdh3]]
