---
title: "Source: Machine Learning Wdh 4"
type: source
tags: [revision, ridge, lasso, elastic-net, robust-regression, mle, map, feature-scaling]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh4.pdf
---

# Source: Machine Learning Wdh 4

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus one exercise ("Ex 4"). 13 pages, scanned.

## What it is
Revision sheet 4: a **catalogue of regression models** and the **probabilistic
view of machine learning**. It shows how different loss functions and
regularizers give different regression models (ridge, LASSO, elastic net, robust
regression), why and how to scale features, and then derives the deep connection
between probability and learning: **maximum likelihood ≡ empirical risk
minimization** and **maximum a posteriori ≡ regularized risk minimization**.
Closes with exercise set "Ex 4" (MLE with Gaussian vs. Laplace noise).

## Topics covered
- [[regression-models]] — the family: different noise distributions and priors
  give rise to different ML models.
- [[regularization|Ridge regression]] — LSR with an L2 regularizer.
- [[lasso]] — L1 regularization for sparse solutions / feature selection (e.g.
  gene expression, $n \ll d$).
- [[elastic-net]] — interpolates between ridge and LASSO.
- [[robust-regression]] — L1 / Huber loss for outliers (non-Gaussian noise).
- [[feature-scaling]] — put features on a common scale (centering + normalising).
- [[maximum-likelihood-estimation]] — the ML principle; the coin example; MLE.
- [[maximum-a-posteriori]] — MAP estimation via Bayes' law with a prior.
- [[probabilistic-view-of-regression]] — MLE ≡ ERM, MAP ≡ RRM; noise ↔ loss,
  prior ↔ regularizer, variance ↔ $\lambda$.

## Key formulas / definitions
- Ridge: $\min_w \tfrac{1}{2n}\lVert Xw - y\rVert_2^2 + \tfrac{\lambda}{2}\lVert w\rVert_2^2$.
- LASSO: $\min_w \tfrac{1}{2n}\lVert Xw - y\rVert_2^2 + \lambda\lVert w\rVert_1$.
- Elastic net: $\min_w \tfrac{1}{2n}\lVert Xw - y\rVert_2^2 + \lambda\big(\alpha\lVert w\rVert_1 + \tfrac{1-\alpha}{2}\lVert w\rVert_2^2\big)$.
- Robust: $\min_w \tfrac{1}{n}\lVert Xw - y\rVert_1$ (or Huber loss).
- $p$-norm: $\lVert w\rVert_p = (\sum_i |w_i|^p)^{1/p}$ — a norm for $p \ge 1$.
- Normalisation: $X^{\text{centered}}_{:,j} = X_{:,j} - \bar x_j$, then
  $X^{\text{scaled}}_{:,j} = X^{\text{centered}}_{:,j} / \lVert X^{\text{centered}}_{:,j}\rVert_2$.
- MLE: $\theta^* = \arg\max_\theta \prod_i p(y^i \mid \theta)$.
- Bayes / MAP: $p(\theta\mid \text{obs}) = \frac{p(\text{obs}\mid\theta)\,p(\theta)}{p(\text{obs})}$,
  $\theta^* = \arg\max_\theta p(\text{obs}\mid\theta)\,p(\theta)$.
- Gaussian noise → squared (L2) loss; Laplace noise → absolute (L1) loss.

## Exercises included (Ex 4)
See [[mle-map-qa]] for full worked solutions.
1. Measurement model $\ell^i = \ell^* + \varepsilon$, $\varepsilon \sim N(0,1)$:
   derive the MLE → $\ell^* = \tfrac1n\sum_i \ell^i$ (the **mean**).
2. $\varepsilon \sim \text{Laplace}(0,1)$: derive the MLE → $\ell^* = \text{Median}(\ell)$.
3. Which estimator is more robust against outliers? The Laplacian, because the
   error is not squared.
4. Solve with scikit-learn: `ElasticNetCV(alphas, l1_ratios).fit(X, y)`.

## Open questions
- Coordinate descent / proximal solvers for LASSO are not covered (only "solve via
  subgradient method").
- The Beta-prior MAP example is worked for the coin, not fully for regression.
