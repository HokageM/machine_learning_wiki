---
title: "Random Forest"
type: topic
tags: [random-forest, ensemble, bagging, decision-trees, feature-subsampling, decorrelation]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: high
---

# Random Forest

## Intuition
A **random forest** is [[ensemble-learning|bagging]] of
[[decision-trees|decision trees]] with one extra twist: at **each split**, only a
**random subset of features** is considered. Plain bagged trees are still
correlated because a few strong features dominate the top splits of every tree.
Restricting the candidate features **decorrelates** the trees, and less correlated
trees average to lower variance — the key insight from
[[bias-variance-tradeoff|bias–variance]].

## Procedure
For $b=1,\dots,B$:
1. Draw a **bootstrap sample** of the training data.
2. Grow a decision tree, but at each node choose the best split among a
   **random subset of $m$ features** (typical defaults: $m\approx\sqrt{d}$ for
   classification, $m\approx d/3$ for regression).
3. Grow trees deep (little/no pruning) — low bias, high variance individually.

**Predict** by aggregating over the $B$ trees: **majority vote** (classification)
or **average** (regression).

## Why the feature subsampling matters
Bagging alone reduces variance only as far as the trees are independent. The
feature randomization reduces the pairwise correlation $\rho$ between trees; since
the ensemble variance $\approx\rho\sigma^2+\frac{1-\rho}{B}\sigma^2$, lowering
$\rho$ lowers the floor that adding more trees can reach.

## Strengths / weaknesses
- **+** Strong, robust off-the-shelf accuracy; little tuning; handles
  non-linearities/interactions; no scaling; gives **feature importance** and
  **out-of-bag** error estimates for free.
- **−** Less interpretable than a single tree; larger memory/compute; can still
  overfit very noisy data.

## Common exam questions
- *How does a random forest differ from plain bagged trees?* It also samples a
  **random subset of features at each split**, decorrelating the trees.
- *Why subsample features?* To reduce correlation between trees so averaging cuts
  variance further.
- *What is out-of-bag error?* Validation error estimated on the ~37% of points not
  in each tree's bootstrap sample.

## Related
- [[ensemble-learning]]
- [[decision-trees]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh7]]
