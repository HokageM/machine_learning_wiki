---
title: Regularization
type: topic
tags: [regularization, model-complexity, ridge, lasso, overfitting]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Regularization

> Fight overfitting by constraining the magnitude (norm) of the model parameters,
> equivalently by adding a penalty term to the loss.

## Intuition
When a model overfits, one remedy is to reduce its complexity. Regularization
does this *softly*: instead of removing parameters, it discourages large
parameter values, keeping the fitted function smoother and less able to chase
noise. "In case of overfitting, reduce model complexity → constrain the model
parameters $w$ → regularization."

## Formal definition / math
**Constrained form** and its equivalent **penalised form**:
$$\min_w\; L(w) \quad \text{s.t.}\quad \lVert w\rVert_2^2 \le t
  \qquad\Longleftrightarrow\qquad
  \min_w\; L(w) + \frac{\lambda}{2}\lVert w\rVert_2^2.$$
- Regularization = **constrain the magnitude / norm of the model parameters.**
- Any norm can be used, e.g. $\lVert\cdot\rVert_2$ ([[regularization|ridge]] / L2),
  $\lVert\cdot\rVert_1$ ([[lasso|LASSO]] / L1); **different norms give different
  outcomes** (L1 promotes sparsity — see [[p-norms]]). The [[regression-models]]
  family (ridge, LASSO, [[elastic-net]], [[robust-regression]]) is built this way.
- The constrained and penalised forms are linked via the **Lagrangian**; $\lambda$
  is the Lagrange multiplier / regularization strength.
- Minimising the penalised objective is **regularized risk minimization** (RRM,
  see [[risk-minimization]]).

## Ridge regression (L2) closed form
For $L(w) = \tfrac{1}{2n}\lVert Xw - y\rVert_2^2$ with an L2 penalty:
$$\min_w\; \frac{1}{2n}\lVert Xw - y\rVert_2^2 + \frac{\lambda}{2}\lVert w\rVert_2^2
  \;\Longrightarrow\;
  w = (X^\top X + \lambda n I)^{-1} X^\top y.$$
Full derivation in [[regularization-qa]]. Note the $+\lambda n I$ term always
makes the matrix invertible, unlike the plain [[least-squares-regression|normal
equations]].

## Regularization path
Choosing $\lambda$ is itself a [[model-selection]] problem:
1. Solve the minimization problem for **many** values of $\lambda$.
2. Perform **[[cross-validation|k-fold cross validation]]** and plot the results
   (this curve is the **regularization path**).
3. Pick the best $\lambda^*$ with **minimal validation error**.
4. **Retrain on all training data** (train + validation) using $\lambda^*$.

## Assumptions & when to use
- Use when a flexible model ([[polynomial-regression]], many
  [[basis-functions]]) overfits.
- Larger $\lambda$ → simpler effective model (more bias, less variance); smaller
  $\lambda$ → closer to the unregularized fit (see [[bias-variance-tradeoff]]).

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Controls overfitting without discarding features.
- **+** L2 (ridge) has a closed form and always-invertible system.
- **+** L1 (lasso) yields sparse solutions (feature selection).
- **−** Introduces a hyperparameter $\lambda$ that must be tuned by CV.
- **−** Different norms require different (sometimes non-smooth) solvers.

## Worked examples
- **Ex (Wdh 3):** derive the ridge closed form
  $w = (X^\top X + \lambda n I)^{-1} X^\top y$ — see [[regularization-qa]].

## Common exam questions
- *State the constrained and penalised forms of regularization and relate them.*
  $\min L(w)$ s.t. $\lVert w\rVert_2^2 \le t$ $\Leftrightarrow$
  $\min L(w) + \tfrac{\lambda}{2}\lVert w\rVert_2^2$ (Lagrangian).
- *What is the regularization path?* Solving for many $\lambda$, cross-validating,
  and picking $\lambda^*$ with minimal validation error.
- *Why does ridge always have a solution?* $X^\top X + \lambda n I$ is positive
  definite for $\lambda > 0$, hence invertible.

## Related
- [[risk-minimization]]
- [[regression-models]]
- [[lasso]]
- [[elastic-net]]
- [[robust-regression]]
- [[p-norms]]
- [[probabilistic-view-of-regression]]
- [[regularization-qa]]
- [[model-selection]]
- [[cross-validation]]
- [[overfitting-underfitting]]
- [[bias-variance-tradeoff]]
- [[least-squares-regression]]

## Sources
- [[wdh3]]
