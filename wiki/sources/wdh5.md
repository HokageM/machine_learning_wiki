---
title: "Source: Machine Learning Wdh 5"
type: source
tags: [revision, classification, logistic-regression, svm, hinge-loss, margin]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh5.pdf
---

# Source: Machine Learning Wdh 5

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus one exercise ("Ex 5"). 7 pages, scanned.

## What it is
Revision sheet 5: the jump from regression to **binary classification** and the
two canonical **linear classifiers**. It sets up the classification problem
(linear separator, sign prediction, 0-1 loss and why ERM on it is NP-hard),
then derives **logistic regression** as a smooth convex surrogate (and shows it
is the MLE for the logistic model), and **support vector machines** from the
large-margin principle (hard margin → soft margin with slack, which turns out to
be regularized risk minimization with the hinge loss). Closes with exercise set
"Ex 5" (the smooth-max / log-sum-exp trick and how it links logistic regression
to SVM, plus training a classifier with cross-validation).

## Topics covered
- [[binary-classification]] — inputs $\mathcal X=\mathbb R^d$, labels
  $\mathcal Y=\{-1,+1\}$, linear separator, sign prediction, 0-1 loss.
- [[logistic-regression]] — smooth convex surrogate loss; derived from the MLE
  of the logistic model; trained with an L2 regularizer.
- [[support-vector-machine]] — large-margin classifier; hard margin and soft
  margin (slack), which is RRM with the hinge loss.
- [[margin]] — the large-margin principle and the signed distance to a hyperplane.
- [[hinge-loss]] — hinge and squared-hinge surrogate losses for classification.
- [[smooth-max]] — the log-sum-exp softening of $\max$ (from Ex 5).

## Key formulas / definitions
- Hyperplane: $H=\{x\in\mathbb R^d \mid x^\top w + b = 0\}$; prediction
  $\hat y = \operatorname{sign}(x^\top w + b)$.
- 0-1 loss: $\ell(y,\hat y)=0$ if $y=\hat y$, else $1$; ERM on it is NP-hard
  (the loss has a jump).
- Logistic function: $f(t)=\tfrac{1}{1+\exp(-t)}$; model
  $p(y\mid x)=\tfrac{1}{1+\exp(-y(x^\top w+b))}$.
- Logistic (regularized) training:
  $\min_{w,b}\ \sum_i \log\!\big(1+\exp(-y^i(x^{i\top}w+b))\big) + \tfrac{\lambda}{2}\lVert w\rVert_2^2$.
- Signed distance: $\operatorname{dist}(x,H)=\dfrac{x^\top w+b}{\lVert w\rVert_2}$.
- Hard-margin SVM: $\min_{w,b}\ \tfrac12\lVert w\rVert_2^2$ s.t.
  $y^i(x^{i\top}w+b)\ge 1\ \forall i$.
- Soft-margin SVM: $\min_{w,b,\xi}\ \tfrac12\lVert w\rVert_2^2 + \tfrac{C}{n}\sum_i \xi_i$
  s.t. $y^i(x^{i\top}w+b)\ge 1-\xi_i,\ \xi_i\ge 0$.
- Hinge form (RRM): $\min_{w,b}\ \tfrac12\lVert w\rVert_2^2 + \tfrac{C}{n}\sum_i \max\!\big(0,\,1-y^i(x^{i\top}w+b)\big)$.
- Hinge loss $\max(0,1-t)$, squared hinge $\max(0,1-t)^2$, with $t=y(x^\top w+b)$.
- Smooth-max: $\operatorname{smoothmax}(f_1,f_2)=\tfrac1\mu\log\!\big(\exp(\mu f_1)+\exp(\mu f_2)\big)$,
  with $\max \le \operatorname{smoothmax} \le \max + \tfrac1\mu\log 2$.

## Exercises included (Ex 5)
See [[svm-logreg-qa]] for full worked solutions.
1. Show that the smooth-max softens the (non-smooth) $\max$; prove the two-sided
   bound $\max(a,b)\le\operatorname{smoothmax}(a,b)\le\max(a,b)+\tfrac1\mu\log2$;
   explain the relation logistic regression $\leftrightarrow$ SVM.
2. Train a classifier (logistic regression): use k-fold cross validation over
   the regularization path to pick $\lambda$, then retrain on the whole set.

## Open questions
- The SVM **dual** and kernels (non-linear classification) are only teased
  ("what if not linearly separable?") — not derived here.
- Multi-class classification (softmax / one-vs-rest) is not covered.
