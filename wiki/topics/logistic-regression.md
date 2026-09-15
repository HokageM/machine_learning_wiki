---
title: "Logistic Regression"
type: topic
tags: [classification, logistic-regression, logistic-loss, mle, sigmoid]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5]
exam_relevance: high
---

# Logistic Regression

## Intuition
Logistic regression is a **linear classifier** (despite the name "regression").
It replaces the non-smooth 0-1 loss of [[binary-classification]] with a **smooth,
convex** surrogate — the *logistic loss* — so the problem can be solved with
[[gradient-descent]]. It is one of the simplest and most widely used
classification methods.

## Formal definition
Prediction is still by sign of the linear score:
$$\hat y = \operatorname{sign}(x^\top w + b).$$
Training minimizes the **logistic loss**, usually with an L2 regularizer:
$$\min_{w,b}\ \sum_{i=1}^n \log\!\Big(1+\exp\!\big(-y^i(x^{i\top}w+b)\big)\Big)
   + \frac{\lambda}{2}\lVert w\rVert_2^2.$$
The loss on a single margin $t=y(x^\top w+b)$ is $\log(1+\exp(-t))$: smooth,
convex, penalizes points on the correct side but close to the boundary, and
grows **asymptotically linearly** for badly misclassified points.

## Derivation from the MLE
Logistic regression is the [[maximum-likelihood-estimation|MLE]] when the label
probability is modelled with the **logistic (sigmoid) function**
$f(t)=\tfrac{1}{1+\exp(-t)}$:
$$p(y=1\mid x)=\frac{1}{1+\exp(-(x^\top w+b))},\qquad
  p(y=-1\mid x)=1-p(y=1\mid x)=\frac{1}{1+\exp(x^\top w+b)}.$$
Both cases combine (using $y\in\{-1,+1\}$) into
$$p(y\mid x)=\frac{1}{1+\exp(-y(x^\top w+b))}.$$
Assuming the observations are iid, the MLE is
$$\arg\max_{w,b}\ \prod_i p(y^i\mid x^i)
  \;\overset{\log}{=}\;\arg\min_{w,b}\ \sum_i \log\!\big(1+\exp(-y^i(x^{i\top}w+b))\big),$$
using $\log\tfrac1x=-\log x$. **Conclusion:** logistic regression *is* the MLE
when the logistic function models the label probabilities — a concrete instance
of the [[probabilistic-view-of-regression|probabilistic view]] (MLE ≡ ERM; the
regularizer corresponds to a MAP prior, [[maximum-a-posteriori|MAP ≡ RRM]]).

## Strengths & weaknesses
- **Strengths:** smooth & convex ⇒ solvable by [[gradient-descent]]; outputs
  calibrated class probabilities $p(y\mid x)$; simple and widely used.
- **Weaknesses:** only a linear decision boundary (unless features are mapped);
  can overfit on separable data ⇒ used with a [[regularization|regularizer]].

## Relation to SVM
Logistic regression is a **smooth approximation of a step function**
(differentiable everywhere); the [[support-vector-machine]] instead uses the
non-differentiable $\max$ ([[hinge-loss]]) in its objective. The
[[smooth-max]] trick connects the two — see [[svm-logreg-qa]] (Ex 5).

## Common exam questions
- *Derive the logistic loss from the MLE.* See the derivation above.
- *Why is logistic regression preferred over 0-1 ERM?* Smooth & convex surrogate
  ⇒ tractable (vs. NP-hard).
- *Which other losses exist?* [[hinge-loss|Hinge]] and squared-hinge loss.

## Related
- [[binary-classification]]
- [[support-vector-machine]]
- [[hinge-loss]]
- [[maximum-likelihood-estimation]]
- [[probabilistic-view-of-regression]]
- [[regularization]]
- [[gradient-descent]]
- [[kernel-methods]]
- [[multiclass-classification]]

## Sources
- [[wdh5]]
