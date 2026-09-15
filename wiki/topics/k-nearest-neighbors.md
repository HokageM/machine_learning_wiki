---
title: "k-Nearest Neighbors (KNN)"
type: topic
tags: [knn, classification, regression, non-parametric, instance-based, lazy-learning, distance]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: high
---

# k-Nearest Neighbors (KNN)

## Intuition
To predict for a new point $x$, look at the $k$ training points closest to it (by
some distance metric) and let them "vote". KNN makes **no assumptions about the
functional form** of the data — it simply trusts that nearby points behave
similarly. There is **no training phase**: the model *is* the stored dataset,
which is why KNN is called **instance-based** or **lazy** learning.

## Formal definition
Given training data $\{(x^i,y^i)\}_{i=1}^n$, a distance $d(\cdot,\cdot)$
(e.g. **Euclidean** $d(x,x')=\lVert x-x'\rVert_2$), and a query $x$, let
$N_k(x)$ be the indices of the $k$ nearest training points.

- **Classification** (majority vote):
  $$\hat y=\arg\max_{c}\sum_{i\in N_k(x)}\mathbb{1}[\,y^i=c\,].$$
- **Regression** (average of neighbors' targets):
  $$\hat y=\frac{1}{k}\sum_{i\in N_k(x)} y^i.$$

Distance-weighted variants weight each neighbor by $1/d(x,x^i)$.

## Algorithm / procedure
1. **Train:** store all $(x^i,y^i)$ — nothing else to do.
2. **Predict** for query $x$:
   a. compute $d(x,x^i)$ to every training point,
   b. select the $k$ smallest,
   c. vote (classification) or average (regression).

## Choosing $k$ — bias/variance
- **Small $k$** (e.g. $k=1$): low bias, high variance — decision boundary is
  jagged, sensitive to noise/outliers. See [[bias-variance-tradeoff]].
- **Large $k$**: smoother boundary, higher bias, lower variance; too large and it
  washes out local structure (predicts the global majority/mean).
- $k$ is a hyperparameter tuned by [[cross-validation]].

## Assumptions / when to use
- Assumes a **meaningful distance metric** — features should be on comparable
  scales, so **[[feature-scaling]]** (standardization/normalization) is important.
- Good for low-dimensional data with enough samples; a strong, simple baseline.
- **Curse of dimensionality:** in high dimensions distances concentrate (all
  points become nearly equidistant), so "nearest" loses meaning and KNN degrades.

## Strengths / weaknesses
- **+** Simple, no training, naturally non-linear, handles multiclass directly
  (see [[multiclass-classification]]), few assumptions.
- **−** Slow at prediction ($O(n)$ per query), stores all data, needs good scaling
  and distance metric, suffers curse of dimensionality.

## Relationship to other methods
KNN is the canonical **[[parametric-vs-nonparametric|non-parametric]]**,
instance-based method: the number of "parameters" is the whole dataset and grows
with $n$. Contrast with [[logistic-regression]] / [[least-squares-regression]]
(parametric, fixed weight vector).

## Common exam questions
- *Is KNN parametric or non-parametric?* Non-parametric, instance-based/lazy — it
  stores the data and has no fixed-size parameter vector.
- *What does $k$ trade off?* Bias vs. variance (small $k$ = high variance).
- *Why does feature scaling matter for KNN?* Distances are dominated by
  large-scale features unless standardized.
- *What is the curse of dimensionality for KNN?* Distances concentrate in high
  dimensions, so nearest neighbors are no longer meaningfully "near".

## Related
- [[parametric-vs-nonparametric]]
- [[decision-trees]]
- [[naive-bayes]]
- [[bias-variance-tradeoff]]
- [[feature-scaling]]
- [[cross-validation]]

## Sources
- [[wdh7]]
