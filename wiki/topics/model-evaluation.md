---
title: "Model Evaluation & Metrics"
type: topic
tags: [evaluation, metrics, mse, mae, rmse, confusion-matrix, precision, recall, f-score, accuracy, micro-macro]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh8]
exam_relevance: high
---

# Model Evaluation & Metrics

## Intuition
A single loss number ("loss = 0.4") is hard to interpret on its own. Evaluation
is about choosing metrics that answer *your* question — how big are the errors,
which class are we better at, how does the model behave under class imbalance —
and comparing against sensible references. **No metric is universally "best"**;
know your objective (are outliers frequent/important? how does error magnitude
affect your system? what do others report?).

## Regression metrics
For predictions $\hat y^i$ vs. targets $y^i$ over $n$ points:
- **MSE (mean squared error)** — the loss of [[least-squares-regression]]:
  $$\text{MSE}=\frac1n\sum_{i=1}^n(y^i-\hat y^i)^2.$$
  Large errors dominate (squared) → sensitive to outliers.
- **MAE (mean absolute error):**
  $$\text{MAE}=\frac1n\sum_{i=1}^n|y^i-\hat y^i|.$$
  More **robust** to outliers than MSE (see [[robust-regression]]).
- **RMSE (root mean squared error):** $\text{RMSE}=\sqrt{\text{MSE}}$ — back in the
  units of $y$, so more interpretable.

**Careful with means:** also look at max/min error, standard deviation, and
training loss — two models can share a mean error yet behave very differently.

## Classification: the confusion matrix
The **[[confusion-matrix]]** cross-tabulates predictions vs. truth (binary case):

| | Predicted **+** | Predicted **−** |
|---|---|---|
| **Actually +** | TP | FN |
| **Actually −** | FP | TN |

From it:
- **Precision** $=\dfrac{TP}{TP+FP}$ — of predicted positives, how many are right.
- **Recall / TPR / sensitivity** $=\dfrac{TP}{TP+FN}$ — of actual positives, how many found.
- **Specificity / TNR** $=\dfrac{TN}{TN+FP}$ — of actual negatives, how many found.
- **Accuracy** $=\dfrac{TP+TN}{TP+TN+FP+FN}$.

**Class imbalance:** accuracy is misleading when one class dominates. Use
**balanced accuracy** $=\dfrac{TPR+TNR}{2}$ (equals ordinary accuracy for balanced
classes).

## F-score
A single number combining precision and recall via their **harmonic mean** (which
punishes ignoring the small positive class, unlike accuracy which is swamped by
true negatives):
$$F_1=2\cdot\frac{\text{precision}\cdot\text{recall}}{\text{precision}+\text{recall}},\qquad
F_\beta=(1+\beta^2)\,\frac{\text{precision}\cdot\text{recall}}{\beta^2\,\text{precision}+\text{recall}}.$$
$\beta<1$ weights **precision** more; $\beta>1$ weights **recall** more.

## Multiclass: micro vs. macro averaging
For [[multiclass-classification]] with classes $c=1,\dots,C$:
- **Micro-averaged:** pool all $TP_c/FP_c/FN_c/TN_c$, then compute the metric once:
  $$\text{Precision}_{\text{micro}}=\frac{\sum_c TP_c}{\sum_c TP_c+\sum_c FP_c}.$$
  Dominated by frequent classes (each *sample* weighted equally).
- **Macro-averaged:** compute per class, then average — each *class* weighted
  equally (good when small classes matter):
  $$\text{Precision}_{\text{macro}}=\frac1C\sum_{c=1}^C\frac{TP_c}{TP_c+FP_c}.$$

## Common exam questions
- *MSE vs. MAE vs. RMSE?* MSE squares errors (outlier-sensitive); MAE is robust;
  RMSE = √MSE, interpretable in $y$'s units.
- *Why not accuracy on imbalanced data?* A majority-class predictor scores high;
  use balanced accuracy / F-score / precision-recall.
- *Define precision and recall.* Precision $=TP/(TP+FP)$, recall $=TP/(TP+FN)$.
- *Micro vs. macro F1?* Micro weights samples equally (favours frequent classes);
  macro weights classes equally.

## Related
- [[confusion-matrix]]
- [[baselines-and-bounds]]
- [[binary-classification]]
- [[multiclass-classification]]
- [[least-squares-regression]]
- [[robust-regression]]

## Sources
- [[wdh8]]
