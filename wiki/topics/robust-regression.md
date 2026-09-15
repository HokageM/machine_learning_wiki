---
title: Robust Regression
type: topic
tags: [regression, robust, outliers, l1-loss, huber-loss]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: medium
---

# Robust Regression

> Regression with a loss function that is **insensitive to outliers** — used when
> the noise is not Gaussian.

## Intuition
What do you do when there are **outliers** in the data — or equivalently, when
the noise is **not Gaussian distributed**? The squared (L2) loss squares large
residuals, so a few outliers dominate the fit and pull the line toward them. We
need a **robust loss** that grows more slowly for large residuals.

## Formal definition / math
Replace the squared loss by the **absolute (L1) loss**:
$$\min_w\; \frac{1}{n}\lVert Xw - y\rVert_1.$$
Because the error is not squared, large residuals are penalised only linearly, so
outliers have far less influence (this is the probabilistic counterpart of
**Laplace** noise — see [[probabilistic-view-of-regression]]).

**Huber loss.** Often the L1 norm is replaced by the **Huber loss**, because it
allows for faster and simpler optimization (it is differentiable at $0$):
$$\text{Huber}(x) = \begin{cases} \lVert x\rVert_2 & |x| \le 1 \quad (\text{quadratic near }0) \\ \lVert x\rVert_1 & |x| > 1 \quad (\text{linear for large residuals}) \end{cases}$$
i.e. quadratic for small residuals (like L2) and linear for large ones (like L1,
robust).

## Algorithm / procedure
- The L1 loss is non-differentiable → solve with the [[subgradient-method]].
- Huber loss is differentiable → can use plain [[gradient-descent]].
- A regularizer (L2, L1, …) can additionally be added.

## Assumptions & when to use
- Data contains outliers or heavy-tailed / non-Gaussian noise.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Insensitive to outliers (bounded influence of large residuals).
- **+** Huber gives robustness with smooth, fast optimization.
- **−** L1 loss is non-differentiable at $0$ (needs subgradients).
- **−** Less efficient than L2 when the noise really is Gaussian.

## Worked examples
- With a single gross outlier, the L2 fit tilts toward it while the L1/Huber fit
  stays close to the bulk of the data (cf. the sketch in [[wdh4]]).
- **Ex 4:** measuring a length with Laplace noise, the MLE is the **median**
  (robust), not the mean — see [[mle-map-qa]].

## Common exam questions
- *When do you use robust regression?* Outliers / non-Gaussian noise.
- *Why is L1 more robust than L2?* The error is not squared, so large residuals
  do not dominate.
- *Why replace L1 by Huber?* Huber is differentiable, allowing faster/simpler
  optimization, while keeping robustness.

## Related
- [[regression-models]]
- [[probabilistic-view-of-regression]]
- [[subgradient-method]]
- [[gradient-descent]]
- [[least-squares-regression]]

## Sources
- [[wdh4]]
