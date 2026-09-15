---
title: "Source: Machine Learning Wdh 3"
type: source
tags: [revision, polynomial-regression, basis-functions, model-selection, regularization, bias-variance]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh3.pdf
---

# Source: Machine Learning Wdh 3

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus one exercise. 7 pages, scanned.

## What it is
Revision sheet 3: **model complexity, model selection, and regularization**. It
shows how to extend the linear model to non-linear problems (polynomial and
general basis functions), how too much or too little complexity leads to
over-/underfitting, how to pick the right complexity via validation and k-fold
cross validation, how regularization constrains the parameters, and finally the
bias–variance decomposition that explains the trade-off formally. Closes with
one exercise (the ridge-regression closed form).

## Topics covered
- [[polynomial-regression]] — fit a polynomial by mapping $x \mapsto \tilde{x} =
  (x^d, \dots, x, 1)$, which reduces to linear [[least-squares-regression]].
- [[basis-functions]] — the same trick with arbitrary basis functions
  $f_1, \dots, f_d$ (e.g. $\sin, \cos, \sqrt{\cdot}$); model anything.
- [[overfitting-underfitting]] — underfitting (too simple) vs. overfitting (fits
  the noise); train/validation/test split; the error-vs-complexity diagram.
- [[model-selection]] — use validation error to choose complexity; full
  procedure (find best complexity, then best parameters).
- [[cross-validation]] — k-fold cross validation for small data sets.
- [[regularization]] — constrain the norm of $w$; constrained vs. penalised
  form; the regularization path; L2 (ridge) and L1.
- [[risk-minimization]] — Empirical Risk Minimization (ERM) and Regularized Risk
  Minimization (RRM).
- [[bias-variance-tradeoff]] — the decomposition of expected prediction error
  into (bias)$^2$ + variance for [[least-squares-regression]].

## Key formulas / definitions
- Polynomial feature map: $x \mapsto \tilde{x} = (x^d, \dots, x, 1)^\top \in
  \mathbb{R}^{d+1}$; then $\min_w \tfrac12\lVert Xw - y\rVert^2$.
- Multivariate monomials of degree $\le d$ in $m$ features: $\binom{m+d}{d}$ terms.
- Basis-function model: $f(x) = \sum_{k=1}^{d} w_k f_k(x)$, design matrix
  $X_{ik} = f_k(x^i)$.
- Regularized objective: $\min_w L(w) + \tfrac{\lambda}{2}\lVert w\rVert_2^2$
  (equivalent to $\min_w L(w)$ s.t. $\lVert w\rVert_2^2 \le t$).
- Ridge closed form: $w = (X^\top X + \lambda n I)^{-1} X^\top y$.
- Bias–variance: $\mathbb{E}[(f_n(x) - f^*(x))^2] =
  \underbrace{\mathbb{E}[(f_n(x) - \mathbb{E}[f_n(x)])^2]}_{\text{variance}} +
  \underbrace{(\mathbb{E}[f_n(x)] - f^*(x))^2}_{\text{bias}^2}$.

## Exercises included (Ex on p.7)
See [[regularization-qa]] for the full worked solution.
1. Derive the closed-form solution of regularized (ridge) least-squares
   regression by setting the gradient of
   $\tfrac{1}{2n}\lVert Xw - y\rVert_2^2 + \tfrac{\lambda}{2}\lVert w\rVert_2^2$
   to zero, obtaining $w = (X^\top X + \lambda n I)^{-1} X^\top y$.

## Open questions
- Only L2 (ridge) is derived; L1 (lasso) is mentioned but not solved.
- The exact form of the bias–variance decomposition is stated for squared loss /
  LSR only.
