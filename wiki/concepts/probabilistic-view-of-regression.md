---
title: Probabilistic View of Regression
type: concept
tags: [probability, mle, map, erm, rrm, loss-function, regularizer]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: high
---

# Probabilistic View of Regression

> The bridge between probability and optimization: maximum likelihood ≡ empirical
> risk minimization, maximum a posteriori ≡ regularized risk minimization.

## The two equivalences
- **MLE ≡ ERM.** Maximising the likelihood of the data under a noise model equals
  minimising an empirical risk with a matching loss.
- **MAP ≡ RRM.** Maximising the posterior (likelihood × prior) equals minimising a
  regularized risk, with the prior playing the role of the regularizer.

## The dictionary
| Probability (max likelihood / posterior) | Optimization (min risk) |
|---|---|
| maximize | minimize |
| product $\prod_i$ | sum $\sum_i$ (after $\log$) |
| **noise distribution** | **loss function** |
| Gaussian noise | $\ell_2$ (squared) loss |
| Laplacian noise | $\ell_1$ (absolute) loss |
| **prior distribution** | **regularizer** |
| Gaussian prior $N(0,\tau^2 I)$ | $\ell_2$ regularizer (ridge) |
| Laplace prior | $\ell_1$ regularizer (LASSO) |
| variance parameters $(\sigma^2, \tau^2)$ | regularization parameter $\lambda$ |

Concretely $\lambda \propto \sigma^2/\tau^2$: more measurement noise $\sigma^2$ or
a tighter prior (small $\tau^2$) → stronger regularization.

## Why it matters
- **MLE ≡ empirical risk minimization**; **MAP ≡ regularized risk minimization**.
- **Noise corresponds to the loss function**; **the prior corresponds to the
  regularizer**; the **variance parameters correspond to $\lambda$**.
- Therefore **different noise distributions and different priors give rise to
  different ML models** — this is the unifying idea behind the whole
  [[regression-models|regression family]].

## MLE or MAP?
Use MLE when you have no prior information; use MAP (regularization) when you have
prior knowledge or little data (pure MLE can overfit). Choosing the noise model
picks the loss; choosing the prior picks the regularizer.

## Worked example (regression)
- Gaussian noise + no prior → $\min_w \sum_i (y^i - x^{i\top}w)^2$ =
  [[least-squares-regression|LSR]] (ERM).
- Gaussian noise + Gaussian prior $w\sim N(0,\tau^2 I)$ →
  $\min_w \sum_i (y^i - x^{i\top}w)^2 + \lambda\lVert w\rVert_2^2$ =
  [[regularization|ridge]] (RRM).
- Laplace noise → [[robust-regression|L1 / robust regression]].

## Related
- [[maximum-likelihood-estimation]]
- [[maximum-a-posteriori]]
- [[risk-minimization]]
- [[regularization]]
- [[regression-models]]
- [[robust-regression]]
- [[inductive-bias]]

## Sources
- [[wdh4]]
