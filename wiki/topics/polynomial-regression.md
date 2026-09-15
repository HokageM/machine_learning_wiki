---
title: Polynomial Regression
type: topic
tags: [supervised, regression, non-linear, feature-map, model-complexity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Polynomial Regression

> Fit a polynomial to data by mapping the input to its powers, turning a
> non-linear fit into an ordinary linear [[least-squares-regression]] problem.

## Intuition
A straight line often cannot capture curved data. Instead of learning a linear
function of $x$, we learn a linear function of the **features**
$(x^d, \dots, x^2, x, 1)$ — the powers of $x$. Fitting is still linear *in the
weights*, so all the LSR machinery still applies.

## Formal definition / math

### 1D case
- Input space $\mathcal{X} = \mathbb{R}$, output space $\mathcal{Y} = \mathbb{R}$;
  model class $\mathcal{F}$ = all polynomials.
- Model: $f(x) = w_d x^d + \dots + w_1 x + w_0$, weights
  $w = (w_d, \dots, w_0) \in \mathbb{R}^{d+1}$.
- Squared loss $\ell(y, \hat y) = \tfrac12 (y - \hat y)^2$; objective
$$\min_w \sum_{i=1}^n \tfrac12\big(y^i - \hat y^i\big)^2, \qquad
  \hat y^i = f(x^i) = \sum_{v=0}^{d} w_v (x^i)^v.$$
- **Feature map:** $x \mapsto \tilde{x} = (x^d, \dots, x, 1)^\top \in
  \mathbb{R}^{d+1}$, so that $\hat y^i = \tilde{x}^{i\top} w$ and
$$\min_w \sum_i \tfrac12\big(y^i - \tilde{x}^{i\top} w\big)^2
  = \min_w \tfrac12 \lVert Xw - y\rVert^2,$$
  i.e. exactly **linear least-squares regression** on the mapped features.

Design and target matrices:
$$X = \begin{pmatrix} (x^1)^d & \cdots & x^1 & 1 \\ \vdots & & \vdots & \vdots \\
  (x^n)^d & \cdots & x^n & 1 \end{pmatrix}, \qquad
  y = \begin{pmatrix} y^1 \\ \vdots \\ y^n \end{pmatrix}.$$

### Multidimensional case
- Input $x = (x_1, \dots, x_m) \in \mathbb{R}^m$.
- A **monomial** of degree $d$ is $x_1^{\alpha_1} x_2^{\alpha_2} \cdots
  x_m^{\alpha_m}$ with $\sum_i \alpha_i = d$.
- Polynomial regression uses *all* monomials of degree **up to** $d$. E.g. for
  $m = 3$, $d = 2$: $x_1^2, x_2^2, x_3^2, x_1 x_2, x_1 x_3, x_2 x_3, x_1, x_2,
  x_3, 1$.
- Number of such monomials: $\binom{m+d}{d}$ → **impractical for large $m$**
  (combinatorial blow-up).

## Algorithm / procedure
1. Choose the degree $d$ (a model-complexity hyperparameter → see
   [[model-selection]]).
2. Build the design matrix $X$ of monomial features.
3. Solve the linear least-squares problem $\min_w \tfrac12\lVert Xw - y\rVert^2$
   by the normal equations or [[gradient-descent]].

## Assumptions & when to use
- Use when the input–output relationship is smooth but non-linear.
- Higher $d$ → more flexible → lower [[bias-variance-tradeoff|bias]] but higher
  variance; risk of [[overfitting-underfitting|overfitting]]. Pick $d$ by
  validation, not by training error.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Reduces exactly to linear LSR — same closed form, same convex objective.
- **+** Can approximate smooth functions arbitrarily well as $d$ grows.
- **−** Feature count $\binom{m+d}{d}$ explodes with dimension $m$.
- **−** High-degree polynomials overfit and extrapolate badly.

## Worked examples
- $m = 3$ features, monomials up to degree $2$: the 10 features listed above form
  each row of $X$; solve the resulting LSR problem.

## Common exam questions
- *Why can polynomial regression be solved with linear regression tools?* Because
  the model is linear in the weights after the polynomial feature map.
- *How many features for degree $\le d$ in $m$ dimensions?* $\binom{m+d}{d}$.

## Related
- [[least-squares-regression]]
- [[basis-functions]]
- [[overfitting-underfitting]]
- [[model-selection]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh3]]
