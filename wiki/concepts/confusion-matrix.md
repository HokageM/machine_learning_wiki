---
title: "Confusion Matrix"
type: concept
tags: [confusion-matrix, tp, fp, tn, fn, evaluation, classification]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh8]
exam_relevance: high
---

# Confusion Matrix

## Intuition
A table that breaks a classifier's predictions down by **what was predicted** vs.
**what was actually true**. It is the raw material from which almost every
classification metric (precision, recall, F-score, accuracy, specificity) is
computed — see [[model-evaluation]].

## Definition (binary)
With positive/negative classes:

| | Predicted Positive ($P^*$) | Predicted Negative ($N^*$) | Sum |
|---|---|---|---|
| **Actually Positive** | True Positive (TP) | False Negative (FN) | $P$ |
| **Actually Negative** | False Positive (FP) | True Negative (TN) | $N$ |

- **TP** — positive correctly predicted positive.
- **FP** — negative wrongly predicted positive (*type I error*).
- **FN** — positive wrongly predicted negative (*type II error*).
- **TN** — negative correctly predicted negative.

## Derived metrics
$$\text{Precision}=\frac{TP}{TP+FP},\quad
\text{Recall (TPR)}=\frac{TP}{TP+FN},\quad
\text{Specificity (TNR)}=\frac{TN}{TN+FP},$$
$$\text{Accuracy}=\frac{TP+TN}{TP+TN+FP+FN},\quad
\text{Balanced Acc}=\frac{TPR+TNR}{2}.$$

## Multiclass
Generalizes to a $C\times C$ matrix (row = true class, column = predicted).
Per-class TP/FP/FN/TN are read off and then **[[model-evaluation|micro- or
macro-averaged]]**.

## Common exam questions
- *What are FP and FN?* FP = negative predicted positive (type I); FN = positive
  predicted negative (type II).
- *Which metrics come from the confusion matrix?* Precision, recall, specificity,
  accuracy, balanced accuracy, F-score.

## Related
- [[model-evaluation]]
- [[binary-classification]]
- [[baselines-and-bounds]]

## Sources
- [[wdh8]]
