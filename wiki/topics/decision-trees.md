---
title: "Decision Trees"
type: topic
tags: [decision-trees, classification, regression, impurity, gini, entropy, recursive-partitioning, non-parametric]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: high
---

# Decision Trees

## Intuition
A decision tree splits the feature space into **axis-aligned rectangular regions**
by asking a sequence of yes/no questions about single features ("is $x_j\le t$?").
Each internal node is a test, each branch an outcome, each **leaf** a prediction.
Reading a prediction is just walking from the root to a leaf — highly
**interpretable**.

## Formal / procedure
Trees are built by **recursive binary partitioning** (greedy, top-down):
1. At a node with data $S$, search over features $j$ and thresholds $t$ for the
   split $(j,t)$ that most reduces an **impurity** measure.
2. Split $S$ into $S_{\text{left}}=\{x_j\le t\}$ and $S_{\text{right}}=\{x_j> t\}$.
3. Recurse on each child until a **stopping criterion** (max depth, min samples,
   pure node, no impurity gain).

**Split quality = impurity reduction (information gain):**
$$\Delta=I(S)-\frac{|S_L|}{|S|}I(S_L)-\frac{|S_R|}{|S|}I(S_R).$$

### Impurity / splitting criteria
- **Classification** (let $p_c$ = class-$c$ fraction in the node):
  - **Gini impurity:** $I_G=\sum_c p_c(1-p_c)=1-\sum_c p_c^2$.
  - **Entropy:** $I_H=-\sum_c p_c\log_2 p_c$ (gain = mutual information).
- **Regression** (leaf predicts the mean $\bar y$ of its points):
  - **Variance / SSE:** $I=\sum_{i\in S}(y^i-\bar y)^2$.

### Leaf prediction
- **Classification:** majority class in the leaf (or class probabilities).
- **Regression:** mean target of the leaf's training points.

## Assumptions / when to use
- No distributional assumptions; handles mixed feature types, non-linear
  boundaries, and feature interactions automatically. No
  **[[feature-scaling]]** needed (splits are scale-invariant per feature).
- **[[parametric-vs-nonparametric|Non-parametric]]** — tree size grows with data.

## Strengths / weaknesses
- **+** Interpretable, fast prediction, no scaling, handles non-linearities and
  interactions, works for classification **and** regression.
- **−** **High variance** — small data changes can change the tree a lot; prone to
  **[[overfitting-underfitting|overfitting]]** if grown deep. Greedy splits are not
  globally optimal; axis-aligned only. Mitigations: **pruning**, depth/leaf limits,
  and especially **[[ensemble-learning|ensembles]]** ([[random-forest]]).

## Common exam questions
- *Name splitting criteria for classification vs. regression trees.*
  Classification: Gini / entropy (information gain). Regression: variance / SSE
  reduction.
- *Why do trees overfit and how to fix it?* They can grow until leaves are pure
  (high variance); fix with pruning, depth limits, or bagging/random forests.
- *Do decision trees need feature scaling?* No — each split thresholds one feature.

## Related
- [[ensemble-learning]]
- [[random-forest]]
- [[k-nearest-neighbors]]
- [[overfitting-underfitting]]
- [[bias-variance-tradeoff]]
- [[parametric-vs-nonparametric]]

## Sources
- [[wdh7]]
