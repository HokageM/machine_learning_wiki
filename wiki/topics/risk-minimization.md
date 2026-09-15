---
title: Risk Minimization (ERM and RRM)
type: topic
tags: [risk-minimization, loss-function, regularization, empirical-risk]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Risk Minimization (ERM and RRM)

> The two objectives at the heart of supervised learning: minimise average loss
> (ERM), optionally plus a regularization penalty (RRM).

## Intuition
Learning = picking the weights $w$ that make the model's predictions match the
targets. We measure mismatch with a loss function and minimise its average over
the data. Adding a penalty on $w$ gives the regularized version.

## Formal definition / math

### Empirical Risk Minimization (ERM)
- Empirical risk = average loss over the training set:
$$L(w) = \frac{1}{n}\sum_{i=1}^{n} \ell\big(y^i, \hat y^i\big).$$
- **ERM:** minimise it, $\displaystyle \min_w L(w)$.

### Regularized Risk Minimization (RRM)
- Add a penalty on the parameters:
$$\min_w\; L(w) + \lVert w\rVert \qquad\text{(more generally } + \tfrac{\lambda}{2}\lVert w\rVert^2\text{).}$$
- The penalty is [[regularization]]; $\lambda$ trades data-fit against parameter
  size.

### Probabilistic interpretation
These two objectives are exactly the two probabilistic estimators
([[probabilistic-view-of-regression]]): **ERM ≡ [[maximum-likelihood-estimation|MLE]]**
(the noise distribution fixes the loss) and **RRM ≡
[[maximum-a-posteriori|MAP]]** (the prior fixes the regularizer).

## Algorithm / procedure
- ERM: solve $\min_w L(w)$ (e.g. normal equations or [[gradient-descent]]).
- RRM: solve $\min_w L(w) + \tfrac{\lambda}{2}\lVert w\rVert_2^2$; for LSR this is
  ridge regression with closed form
  $w = (X^\top X + \lambda n I)^{-1} X^\top y$ (see [[regularization-qa]]).

## Assumptions & when to use
- ERM is the default objective; use RRM when the model overfits or when the
  ERM problem is ill-posed (non-invertible $X^\top X$).

## Strengths / weaknesses (Vor- und Nachteile)
- **+** ERM is simple and directly targets training fit.
- **−** Pure ERM can overfit; RRM adds a bias toward simpler solutions and
  regularises the problem.

## Worked examples
- LSR: ERM is $\min_w \tfrac{1}{2n}\lVert Xw - y\rVert^2$; RRM adds
  $\tfrac{\lambda}{2}\lVert w\rVert_2^2$ → ridge regression.
- Classification: [[support-vector-machine|soft-margin SVM]] is RRM with the
  [[hinge-loss|hinge loss]],
  $\min_{w,b}\tfrac12\lVert w\rVert_2^2 + \tfrac{C}{n}\sum_i\max(0,1-y^i(x^{i\top}w+b))$;
  [[logistic-regression]] is RRM with the logistic loss.

## Common exam questions
- *Write the ERM and RRM objectives.* $\min_w \tfrac1n\sum_i \ell(y^i, \hat y^i)$
  and $\min_w L(w) + \tfrac{\lambda}{2}\lVert w\rVert^2$.
- *What does the regularization term do?* Constrains the norm of $w$ to reduce
  overfitting ([[bias-variance-tradeoff]]).

## Related
- [[regularization]]
- [[least-squares-regression]]
- [[optimization-for-ml]]
- [[bias-variance-tradeoff]]
- [[probabilistic-view-of-regression]]
- [[maximum-likelihood-estimation]]
- [[maximum-a-posteriori]]
- [[support-vector-machine]]
- [[logistic-regression]]
- [[hinge-loss]]
- [[regularization-qa]]

## Sources
- [[wdh3]]
