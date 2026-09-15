---
title: "Multiclass Classification"
type: topic
tags: [classification, multiclass, one-vs-rest, one-vs-one, reduction]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh6]
exam_relevance: medium
---

# Multiclass Classification

## Intuition
[[binary-classification|Binary classifiers]] output one of two labels. Many
problems have $k>2$ classes, $y\in\{1,\dots,k\}$. Multiclass classification either
**reduces** the problem to several binary problems, or handles all classes
**directly**.

## Strategies
### One-vs-Rest (OvR / one-vs-all)
Train **$k$ binary classifiers**, the $c$-th separating class $c$ from all others.
Predict the class whose classifier is most confident:
$\hat y=\arg\max_c f_c(x)$. Cheap ($k$ models) but the binary problems are
imbalanced.

### One-vs-One (OvO)
Train a binary classifier for **every pair** of classes — $\binom{k}{2}$ models.
Predict by **majority vote** across all pairwise classifiers. More models, but
each is trained on a smaller, balanced subset.

### Direct
Use a method that is **inherently multiclass** (e.g. a softmax / multinomial
logistic model, or a multiclass SVM), optimizing a single objective over all $k$
classes at once — no reduction to binary needed.

## Comparison
| Strategy | #classifiers | Notes |
|---|---|---|
| One-vs-Rest | $k$ | cheap; class imbalance per binary problem |
| One-vs-One | $\binom{k}{2}$ | many models; each small & balanced; vote |
| Direct | 1 | single objective; inherently multiclass |

## Common exam questions
- *Name three ways to do multiclass classification.* One-vs-Rest, One-vs-One,
  direct (inherently multiclass).
- *How many classifiers does OvR / OvO need?* $k$ vs. $\binom{k}{2}$.

## Related
- [[binary-classification]]
- [[logistic-regression]]
- [[support-vector-machine]]

## Sources
- [[wdh6]]
