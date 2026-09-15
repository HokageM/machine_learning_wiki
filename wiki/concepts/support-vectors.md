---
title: "Support Vectors"
type: concept
tags: [svm, dual-svm, margin, sparsity]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh6]
exam_relevance: high
---

# Support Vectors

## Intuition
When the [[support-vector-machine]] is solved in its **dual** form, each training
point $x_i$ gets a **dual weight** $\alpha_i\ge 0$. The **support vectors** are
the points with $\alpha_i>0$ — the only points that actually determine the
decision boundary. Everything else could be deleted without changing the solution.

## Definition
From [[lagrange-duality|duality]] applied to the SVM, the optimal weight vector is
$$w=\sum_i \alpha_i y_i x_i,$$
so only points with $\alpha_i>0$ contribute. These are the **support vectors**:
$$\text{SV}=\{\,i:\alpha_i>0\,\}.$$
Geometrically they are the points lying **on the margin** (or, in the
soft-margin case, on or inside it / misclassified). The solution is therefore
typically **sparse** in the $\alpha_i$.

## Consequences
- **Sparsity / efficiency:** predictions
  $\hat y=\operatorname{sign}\!\big(\sum_{i\in\text{SV}}\alpha_i y_i\, k(x_i,x)+b\big)$
  sum over support vectors only.
- **Kernelization:** because the dual (and the prediction) use data only through
  inner products $x_i^\top x$, they extend to [[kernel-methods|kernels]]
  $k(x_i,x)$ directly.
- In the soft-margin SVM the box constraint is $0\le\alpha_i\le C$; points with
  $\alpha_i=C$ sit inside the margin or are misclassified.

## Common exam questions
- *What is a support vector?* A training point with dual weight $\alpha_i>0$; it
  lies on/inside the margin and defines the classifier.
- *Why is the SVM solution sparse?* Most $\alpha_i=0$; only support vectors enter
  $w=\sum_i\alpha_i y_i x_i$ and the prediction.

## Related
- [[support-vector-machine]]
- [[lagrange-duality]]
- [[kernel-methods]]
- [[margin]]

## Sources
- [[wdh6]]
