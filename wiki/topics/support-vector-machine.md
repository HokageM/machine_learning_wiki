---
title: "Support Vector Machine (SVM)"
type: topic
tags: [classification, svm, margin, hinge-loss, soft-margin, hard-margin, slack, dual, kernels]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5, wdh6]
exam_relevance: high
---

# Support Vector Machine (SVM)

## Intuition
A **binary classification** method that, among all separating hyperplanes,
picks the one with the **largest [[margin]]** (widest gap to the nearest points).
Why prefer a large margin?
1. Points contain noise; a large margin means that **wiggling the points still
   keeps them correctly classified** — the classifier is robust.
2. A large margin corresponds to a **small complexity** of the classifier
   (better generalization; cf. [[bias-variance-tradeoff]]).

## Hard-margin SVM (separable case)
Assume the data can be separated by a hyperplane
$H=\{x\mid x^\top w+b=0\}$. The **signed distance** of a point to $H$ is
$$\operatorname{dist}(x,H)=\frac{x^\top w+b}{\lVert w\rVert_2}.$$
Requiring every point to be on the correct side by at least a margin $d$:
$$y^i=+1:\ \frac{x^{i\top}w+b}{\lVert w\rVert_2}\ge d,\qquad
  y^i=-1:\ \frac{x^{i\top}w+b}{\lVert w\rVert_2}\le -d
  \;\;\Longleftrightarrow\;\;
  y^i\frac{x^{i\top}w+b}{\lVert w\rVert_2}\ge d\ \ \forall i.$$
We **maximize the margin** $d$ subject to these constraints. Because $w,b$ can be
scaled by any $\alpha>0$ without changing $H$, we fix the scale by choosing
$\lVert w\rVert_2 = 1/d$, giving $y^i(x^{i\top}w+b)\ge 1$. Then
$\max d = \max \tfrac{1}{\lVert w\rVert_2}$ becomes:
$$\boxed{\ \min_{w,b}\ \tfrac12\lVert w\rVert_2^2 \quad\text{s.t.}\quad
   y^i(x^{i\top}w+b)\ge 1\ \ \forall i.\ }$$
This is a **convex optimization problem** and can be solved efficiently. But it
assumes the data is **linearly separable**, which is too strict in practice.

## Soft-margin SVM (the usual SVM)
Allow each point an error (slack) $\xi_i\ge 0$ by relaxing the constraint to
$y^i(x^{i\top}w+b)\ge 1-\xi_i$, and penalize the total slack:
$$\min_{w,b,\xi}\ \tfrac12\lVert w\rVert_2^2 + \frac{C}{n}\sum_{i=1}^n \xi_i
   \quad\text{s.t.}\quad y^i(x^{i\top}w+b)\ge 1-\xi_i,\ \ \xi_i\ge 0.$$
This is **soft-margin SVM** (or just *SVM*) — a constrained convex problem,
still solved efficiently, that no longer requires separability.

## Equivalence to regularized risk minimization
The two constraints $\xi_i\ge 0$ and $\xi_i\ge 1-y^i(x^{i\top}w+b)$ combine into
$\xi_i \ge \max(0,\,1-y^i(x^{i\top}w+b))$, and at the optimum this is tight.
Substituting turns the constrained problem into the **unconstrained**
$$\min_{w,b}\ \underbrace{\tfrac12\lVert w\rVert_2^2}_{\text{regularizer}}
   + \underbrace{\frac{C}{n}\sum_{i=1}^n \max\!\big(0,\,1-y^i(x^{i\top}w+b)\big)}_{\text{empirical risk (hinge loss)}}.$$
So **SVM = [[risk-minimization|regularized risk minimization]] with the
[[hinge-loss|hinge loss]]** $\max(0,1-t)$. The constant $C$ is the **trade-off
parameter** between the regularization term and the loss.

## The dual SVM
Applying [[lagrange-duality|Lagrange duality]] to the soft-margin problem gives
the **dual SVM**, a quadratic program in the multipliers $\alpha_i$:
$$\max_{\alpha}\ \sum_i \alpha_i - \tfrac12\sum_{i,j}\alpha_i\alpha_j\, y_i y_j\, x_i^\top x_j
   \quad\text{s.t.}\quad \sum_i \alpha_i y_i = 0,\ \ 0\le\alpha_i\le C.$$
(The hard-margin case is the same without the upper bound $C$.) The optimal weight
is recovered as $w=\sum_i \alpha_i y_i x_i$, and the **[[support-vectors]]** are the
points with $\alpha_i>0$ — the only ones that define the classifier.

**Key observation:** the dual depends on the data **only through the inner
products** $x_i^\top x_j$. This is exactly what enables the **kernel trick**.

## Non-linear SVM via kernels
Map inputs through a feature map $\phi(x)$ and replace every $x_i^\top x_j$ by a
**[[kernel-methods|kernel]]** $k(x_i,x_j)=\phi(x_i)^\top\phi(x_j)$, computed
without ever forming $\phi$. The prediction becomes
$\hat y=\operatorname{sign}\!\big(\sum_{i\in\text{SV}}\alpha_i y_i\,k(x_i,x)+b\big)$.
With e.g. a Gaussian kernel this yields a flexible **non-linear** (and
non-parametric — see [[parametric-vs-nonparametric]]) classifier. This answers the
open question below.

## Summary
- Soft-margin (and hard-margin) SVMs are **linear classifiers**.
- Constrained, **convex** optimization problems, solvable efficiently.
- Follow from the **large-margin principle** — and can equivalently be derived
  from **regularized risk minimization**.
- Large margin ⇒ small classifier complexity.
- *What if the data is not linearly separable?* → go to the **dual** and apply
  **[[kernel-methods|kernels]]** (see the dual/kernel sections above).

## Common exam questions
- *Derive the hard-margin SVM from the margin.* Signed distance ⇒ constraint
  ⇒ fix scale $\lVert w\rVert=1/d$ ⇒ $\min\tfrac12\lVert w\rVert^2$.
- *Show soft-margin SVM equals RRM with the hinge loss.* Eliminate the slack via
  $\xi_i=\max(0,1-y^i(x^{i\top}w+b))$.
- *What does $C$ control?* The trade-off between margin (regularizer) and
  training error (loss).

## Related
- [[binary-classification]]
- [[logistic-regression]]
- [[margin]]
- [[hinge-loss]]
- [[risk-minimization]]
- [[regularization]]
- [[convexity]]
- [[lagrange-duality]]
- [[support-vectors]]
- [[kernel-methods]]
- [[parametric-vs-nonparametric]]

## Sources
- [[wdh5]]
- [[wdh6]]
