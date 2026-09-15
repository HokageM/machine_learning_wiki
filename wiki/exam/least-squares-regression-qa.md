---
title: "Exam Q&A: Least Squares Regression"
type: exam
tags: [least-squares-regression, worked-solutions]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh1]
topic: [[least-squares-regression]]
---

# Exam Q&A: Least Squares Regression

Worked solutions to the "Ex 1" exercises from [[wdh1]]. Topic page:
[[least-squares-regression]].

## Q1 — How do you interpret the weights $w$ and offset $b$ in a least squares regression analysis?
- **Weights $w$:** indicate the **strength and direction** of the relationship
  between each feature and the target variable.
- **Offset $b$:** represents the **baseline prediction** when all features are
  zero.
- **Both:** parameters of a mapping $f(x) : \mathcal{X} \to \mathcal{Y}$ from
  input features to output.

## Q2 — Prove that $\nabla L = X^\top (Xw - y)$.
Let $L = \tfrac12 \sum_{j} (y_j - x_j^\top w)^2$ and
$\nabla L = \left(\tfrac{\partial L}{\partial w_1}, \dots, \tfrac{\partial L}{\partial w_m}\right)$.

Differentiate one component using the chain rule with $u(z) = z^2 \Rightarrow u'(z) = 2z$
and $v(w) = y_j - x_j^\top w$:
$$\frac{\partial L}{\partial w_i} = \sum_j (y_j - x_j^\top w)\cdot \frac{\partial}{\partial w_i}(y_j - x_j^\top w) = \sum_j (y_j - x_j^\top w)\,(-x_{ij}) = \sum_j x_{ij}\,(x_j^\top w - y_j).$$
Stacking over $i$ gives $\nabla L = X^\top (Xw - y)$. $\blacksquare$

## Q3 — Prove that the system of linear equations for LSR always has a solution.
The LSR normal equations are $(X^\top X)\,w = X^\top y$. Three cases:
- **Unique solution:** $\operatorname{rank}(X^\top X) = $ (rows), i.e. $X^\top X$
  is invertible (determinant non-zero).
- **Infinitely many solutions:** $\operatorname{rank}(X^\top X) < $ (rows), i.e.
  $X^\top X$ is not invertible (determinant zero).
- **No solution:** cannot happen. $L(w)$ is **convex** (a sum of squared,
  hence non-negative, terms), so it has a global minimum. Therefore a solution
  always exists. $\blacksquare$

## Q4 — LSR in Python.
```python
def regression(X, y):
    x_with_bias = np.c_[X, np.ones((X.shape[0], 1))]
    w = gaussian_elimination(x_with_bias.T @ x_with_bias,
                             x_with_bias.T @ y)
    return w

# or simply:
# w = np.linalg.lstsq(X, y)[0]
```
Add a bias (intercept) column of ones, then solve the normal equations
$(X^\top X)w = X^\top y$ — either by Gaussian elimination or with
`np.linalg.lstsq`.

## Sources
- [[wdh1]]
