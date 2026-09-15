---
title: Model Selection
type: topic
tags: [model-complexity, validation, generalization, hyperparameter]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Model Selection

> Choose the model *complexity* that generalises best — using validation error,
> not training error — then refit on all the data.

## Intuition
Training error always favours the most complex model, so it cannot be used to
choose complexity. Instead we estimate the **generalization error** on held-out
[[overfitting-underfitting|validation data]] and pick the complexity that
minimises it: complex enough to model the true signal, but not so complex that it
adapts to noise. And: *the more data we have, the less bias, the better.*

## Formal definition / math
- Use **training & validation error** to select a good model.
- The model should be **complex enough** to capture the true signal but **not too
  complex** to fit the noise in the training data.
- Plot validation error against model complexity; the minimum marks the best
  complexity (the U-shaped curve of [[overfitting-underfitting]]).

## Algorithm / procedure (full training procedure)
Goal: **first find the best model complexity, then the best parameters.**
1. Compute a *model-complexity vs. error* diagram.
2. Perform **[[cross-validation|k-fold cross validation]]** at each complexity and
   plot the results.
3. Pick the model complexity with **minimal validation error**.
4. **Retrain on all training data** (train + validation) using this complexity to
   obtain the best parameters $w^*$.

The same recipe selects the regularization strength $\lambda$ — see the
[[regularization|regularization path]].

## Assumptions & when to use
- Whenever a model has a complexity hyperparameter: polynomial degree
  ([[polynomial-regression]]), number of [[basis-functions]], or regularization
  $\lambda$ ([[regularization]]).
- With little data, use k-fold cross validation instead of a single validation
  split.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Validation error is an (approximately) unbiased proxy for generalization.
- **+** Refitting on all data after selection uses the data efficiently.
- **−** Requires many model fits (each complexity × each fold).
- **−** A single validation split is noisy on small data → k-fold.

## Worked examples
- Selecting the polynomial degree: fit degrees $d = 1, \dots, 10$, k-fold CV each,
  pick the $d$ with lowest mean validation error, refit on all data.

## Common exam questions
- *Why not select complexity by training error?* It decreases monotonically with
  complexity, so it always picks the most complex (overfitting) model.
- *What are the two stages of the full training procedure?* (1) select best
  complexity via validation; (2) refit on all data for best parameters.

## Related
- [[overfitting-underfitting]]
- [[cross-validation]]
- [[regularization]]
- [[bias-variance-tradeoff]]
- [[polynomial-regression]]
- [[basis-functions]]

## Sources
- [[wdh3]]
