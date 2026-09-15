---
title: "Source: Machine Learning Wdh 8"
type: source
tags: [revision, evaluation, metrics, confusion-matrix, f-score, significance-testing, generative-models, qda, lda]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh8.pdf
---

# Source: Machine Learning Wdh 8

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module. 8 pages, scanned. **No exercise set** — pure theory
on **evaluation** and **generative models**.

## What it is
Revision sheet 8 has two halves. First, **how to evaluate models**: regression
metrics (MSE/MAE/RMSE), the **confusion matrix** and everything derived from it
(precision, recall, specificity, accuracy, balanced accuracy, **F-score**),
micro- vs. macro-averaging for multiclass, and how to give scores meaning via
**baselines**, **upper bounds**, and **significance testing** (permutation test,
p-values). Second, **generative modeling**: the **discriminative vs. generative**
distinction, and **Quadratic / Linear Discriminant Analysis (QDA/LDA)** — Gaussian
class-conditionals fit by MLE, Bayes-rule classification, and quadratic vs. linear
decision boundaries.

## Topics covered
- [[model-evaluation]] — regression metrics; precision/recall/F-score; micro/macro.
- [[confusion-matrix]] — TP/FP/FN/TN and the metrics read off it.
- [[baselines-and-bounds]] — majority/random baselines, upper bounds, permutation-test significance.
- [[discriminative-vs-generative]] — $p(y\mid x)$ vs. $p(x,y)$; data generation.
- [[discriminant-analysis]] — QDA and LDA (Gaussian generative classifiers).

## Key formulas / definitions
- **Regression:** $\text{MSE}=\frac1n\sum(y^i-\hat y^i)^2$;
  $\text{MAE}=\frac1n\sum|y^i-\hat y^i|$; $\text{RMSE}=\sqrt{\text{MSE}}$.
- **Precision** $=\frac{TP}{TP+FP}$; **Recall** $=\frac{TP}{TP+FN}$;
  **Specificity** $=\frac{TN}{TN+FP}$;
  **Accuracy** $=\frac{TP+TN}{TP+TN+FP+FN}$;
  **Balanced Acc** $=\frac{TPR+TNR}{2}$.
- **F-score:** $F_1=2\frac{PR}{P+R}$; $F_\beta=(1+\beta^2)\frac{PR}{\beta^2P+R}$.
- **Micro precision** $=\frac{\sum_c TP_c}{\sum_c TP_c+\sum_c FP_c}$;
  **macro precision** $=\frac1C\sum_c\frac{TP_c}{TP_c+FP_c}$.
- **Permutation test:** build pseudo-systems $AB^*$ by random $A/B$ choice per
  point; $p=\texttt{scnt}/i$; significant if $p<0.05$.
- **QDA/LDA MLE:** $\mu=\frac1n\sum x^i$, $\Sigma=\frac1n\sum(x^i-\mu)(x^i-\mu)^\top$;
  predict $\arg\max_c p(x\mid y=c)p(y=c)$; QDA boundary quadratic, LDA linear
  (shared $\Sigma$).

## Exercises included
None — this sheet is theory only.

## Open questions
- ROC/AUC curves are not covered here (only point metrics).
- The exact log-likelihood derivation of $\mu,\Sigma$ is only sketched.
