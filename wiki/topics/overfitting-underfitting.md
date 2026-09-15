---
title: Overfitting and Underfitting
type: topic
tags: [model-complexity, generalization, train-test-split, overfitting]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Overfitting and Underfitting

> Two failure modes of model complexity: too simple to capture the signal
> (underfitting) or so complex it fits the noise (overfitting).

## Intuition
Consider fitting a regression curve:
- A **linear function** is *not adapted to the true signal* → **underfitting**
  (high [[bias-variance-tradeoff|bias]]).
- An **8th-degree polynomial** is *adapted to the signal but also to the noise* →
  **overfitting** (high variance).
- A model of the right complexity captures the true signal without chasing noise.

## Formal definition / math
The **prediction (generalization) error vs. model complexity** diagram:
- **Training error** keeps *decreasing* as complexity grows (the model fits the
  training data ever more closely).
- **Test error** *decreases then increases* — it is minimised at an intermediate
  complexity. The gap between training and test error is the sign of
  overfitting.

$$\text{underfitting} \;\longleftarrow\; \text{model complexity} \;\longrightarrow\; \text{overfitting}$$

## Data split
Split the available data into three disjoint parts:

| Split | Used for |
|---|---|
| **Training data** | Fitting model parameters $w$. |
| **Validation data** | Estimating generalization error / choosing complexity. |
| **Test data** | Final, unbiased performance estimate — used **once**. |

Rules:
- **Never touch the test data for training.**
- Use the **validation data** to predict the generalization error and to select
  the model (see [[model-selection]]).
- When data is scarce, replace a fixed validation split by
  [[cross-validation|k-fold cross validation]].

## Assumptions & when to use
- Applies to any model with a tunable complexity: polynomial degree
  ([[polynomial-regression]]), number of [[basis-functions]], regularization
  strength $\lambda$ ([[regularization]]).

## Strengths / weaknesses (Vor- und Nachteile)
- Underfitting: **−** misses real structure; too much bias.
- Overfitting: **−** great training error but poor generalization; too much
  variance.
- The remedy is choosing complexity by validation, and/or
  [[regularization|regularizing]].

## Worked examples
- Linear vs. 8th-degree polynomial fit on noisy data: the line underfits, the
  high-degree polynomial overfits (wiggles through every point).

## Common exam questions
- *How do training and test error behave as complexity grows?* Training error
  decreases monotonically; test error is U-shaped (minimum at the right
  complexity).
- *Why must the test set never be used for training or selection?* Otherwise the
  performance estimate is optimistically biased (data leakage).

## Related
- [[model-selection]]
- [[cross-validation]]
- [[bias-variance-tradeoff]]
- [[regularization]]
- [[polynomial-regression]]
- [[basis-functions]]

## Sources
- [[wdh3]]
