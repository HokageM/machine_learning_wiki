---
title: K-Fold Cross Validation
type: topic
tags: [model-selection, validation, generalization, resampling]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# K-Fold Cross Validation

> Reuse scarce data by rotating which block serves as validation, then average
> the validation errors.

## Intuition
A single fixed validation split wastes data and gives a noisy error estimate,
especially when data is scarce. K-fold cross validation instead lets **every**
data point serve as validation exactly once, giving a more reliable estimate of
the generalization error without needing more data.

## Formal definition / math
Used when having **little data**. Procedure:
1. Split the training data into **$k$ blocks** (folds).
2. Pick the first block as validation data, the remaining $k-1$ blocks as
   training data.
3. Train the model on the training blocks.
4. Compute training and **validation error**.
5. Repeat, letting **each** of the $k$ blocks be the validation block once.
6. **Average** the $k$ validation errors over all $k$ runs → this average is the
   **k-fold cross-validation error**.

$$\text{CV}_k = \frac{1}{k}\sum_{j=1}^{k} E_{\text{val}}^{(j)}.$$

## Algorithm / procedure
- For $j = 1, \dots, k$: hold out block $j$, train on the rest, record
  $E_{\text{val}}^{(j)}$.
- Report the mean (and optionally spread) of the $k$ validation errors.
- Use this as the validation-error estimate inside [[model-selection]] (for each
  complexity) and along the [[regularization|regularization path]] (for each
  $\lambda$).

## Assumptions & when to use
- Especially useful with **small data sets**, where a single hold-out split would
  be too small / noisy.
- $k = n$ gives leave-one-out CV (most folds, most computation).

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Uses all data for both training and validation (each point validates
  once).
- **+** Lower-variance estimate of generalization error than a single split.
- **−** Costs $k$ model fits per configuration (expensive for large $k$ or big
  models).

## Worked examples
- Choosing polynomial degree with $k = 5$: for each degree, run 5-fold CV, average
  the 5 validation errors, and compare across degrees ([[model-selection]]).

## Common exam questions
- *When is k-fold cross validation used?* When data is scarce, to get a reliable
  generalization-error estimate.
- *Describe the procedure.* Split into $k$ blocks; each block is validation once;
  average the $k$ validation errors.

## Related
- [[model-selection]]
- [[overfitting-underfitting]]
- [[regularization]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh3]]
