---
title: "Ensemble Learning (Bootstrapping & Bagging)"
type: topic
tags: [ensemble, bootstrapping, bagging, variance-reduction, aggregation, bias-variance]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: high
---

# Ensemble Learning (Bootstrapping & Bagging)

## Intuition
Instead of one model, train **many** and combine them. Averaging the predictions
of several **decorrelated** models cancels out their individual errors, reducing
**variance** without much increase in bias. The classic recipe for high-variance
learners like [[decision-trees|decision trees]] is **bagging**.

## Bootstrapping
A **bootstrap sample** is drawn from a dataset of size $n$ by **sampling $n$
points with replacement**. Each bootstrap sample:
- has the same size $n$,
- contains duplicates and omits some originals (on average $\approx 63.2\%$ of the
  unique points appear; the left-out $\approx 36.8\%$ are **out-of-bag (OOB)**
  points, usable for validation).

It is a general resampling idea (also used to estimate variability of statistics).

## Bagging (Bootstrap AGGregating)
1. Draw $B$ bootstrap samples from the training set.
2. Train one model $f_b$ on each sample.
3. **Aggregate** predictions:
   - **regression:** average $\hat f(x)=\frac1B\sum_b f_b(x)$;
   - **classification:** **majority vote**.

Because the base models are trained on different resamples, their errors are
partially independent, so averaging **reduces variance** roughly by the degree of
decorrelation. Bagging helps most for **low-bias, high-variance** learners (deep
trees); it does little for stable, high-bias models.

## Why it works (bias–variance)
Averaging $B$ i.i.d. predictions with variance $\sigma^2$ gives variance
$\sigma^2/B$; if they are only correlated with coefficient $\rho$, the variance is
$\rho\sigma^2+\frac{1-\rho}{B}\sigma^2$. So **reducing correlation $\rho$** between
models is key — the motivation for [[random-forest|random forests]]. Bias is
roughly unchanged. See [[bias-variance-tradeoff]].

## Common exam questions
- *What is bootstrapping?* Sampling $n$ points with replacement from an
  $n$-point dataset.
- *What does bagging reduce and how?* Variance, by averaging/voting over models
  trained on different bootstrap samples.
- *Does bagging reduce bias?* Not really — mainly variance.

## Related
- [[random-forest]]
- [[decision-trees]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh7]]
