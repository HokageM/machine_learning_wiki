---
title: "Kernel Methods (the kernel trick)"
type: topic
tags: [kernels, kernel-trick, representer-theorem, non-linear, svm, feature-map]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh6]
exam_relevance: high
---

# Kernel Methods (the kernel trick)

## Intuition
Linear methods are limited to linear decision boundaries. We already know one fix:
map inputs through **[[basis-functions|basis functions]]** $\phi(x)$ into a
higher-dimensional space where a linear model becomes non-linear in the original
input. The problem: $\phi(x)$ may be **huge or infinite-dimensional**, so forming
it is expensive or impossible. **Kernel methods** get the same effect *without
ever computing $\phi$*.

## From the dual to inner products
Solving the [[support-vector-machine]] in its **[[lagrange-duality|dual]]** form
gives an objective and a prediction that use the data **only through inner
products** $x_i^\top x_j$. Replacing $x$ by a feature map $\phi(x)$ turns every
$x_i^\top x_j$ into $\phi(x_i)^\top\phi(x_j)$.

## The kernel trick
Define a **kernel** as the inner product in feature space
$$k(x,x')=\phi(x)^\top\phi(x').$$
The **kernel trick**: if we can compute $k(x,x')$ **directly** (cheaply) then we
never need $\phi$ itself. Every $\phi(x_i)^\top\phi(x_j)$ is replaced by
$k(x_i,x_j)$. The $n\times n$ **Gram matrix** $K_{ij}=k(x_i,x_j)$ collects all
pairwise kernel values and is **positive semidefinite** — this PSD property is
exactly what makes a function a valid kernel (see [[kernels-qa|Ex 6.2]] and
[[positive-semidefinite-matrix]]).

### Kernel examples
- **Linear:** $k(x,x')=x^\top x'$ (recovers the plain linear method).
- **Polynomial:** $k(x,x')=(x^\top x'+1)^s$ — feature map = all monomials up to
  degree $s$ (derived in [[kernels-qa|Ex 6.1]]).
- **Gaussian / RBF:** $k(x,x')=\exp\!\big(-\tfrac{\lVert x-x'\rVert^2}{2\sigma^2}\big)$
  — corresponds to an **infinite-dimensional** $\phi$; a prime example of why the
  trick matters.
- **Closure:** kernels are closed under conic combinations
  $\alpha_1 k_1+\alpha_2 k_2$ ($\alpha_i>0$), products, etc.

## Kernelizing other methods — the Representer Theorem
The trick is not limited to the SVM. Consider any regularized problem
$$\min_w\ L(w,X,y)+\lambda\,R(w),\qquad R(w)=h(\lVert w\rVert_2),\ h\ \text{non-decreasing}.$$
The **Representer Theorem** states the optimum lies in the span of the (mapped)
data:
$$w^*=\sum_{i=1}^n \beta_i\, \phi(x^i).$$
Substituting this back, everything again reduces to inner products
$\phi(x^i)^\top\phi(x^j)=K_{ij}$, so the method is **kernelizable** — we optimize
over $\beta\in\mathbb R^n$ instead of $w$. This works for any L2-type regularizer
but **not** for the 1-norm regularizer ([[lasso|LASSO]]).

### Kernelized examples
- **Kernelized least squares:** $\min_\beta \lVert K\beta - y\rVert_2^2$.
- **Kernelized ridge regression:**
  $\min_\beta \lVert K\beta - y\rVert_2^2 + \lambda\,\beta^\top K\beta$.
- **Kernelized logistic regression:**
  $\min_{\beta,b}\ \sum_i \log\!\big(1+\exp(-y^i(K_{i:}\beta + b))\big) + \lambda\,\beta^\top K\beta$.

## Linear vs. non-linear (summary)
**Any** linear method becomes non-linear via basis functions or, if its
regularizer comes from $\lVert\cdot\rVert_2$, via kernels. The only difference
between the two routes is the **resulting regularizer**. See
[[parametric-vs-nonparametric]] for how kernels (e.g. Gaussian) make a method
non-parametric.

## Common exam questions
- *What is the kernel trick?* Replace inner products $x_i^\top x_j$ by
  $k(x_i,x_j)=\phi(x_i)^\top\phi(x_j)$, computed without forming $\phi$.
- *Why can the SVM be kernelized?* Its dual depends on data only through inner
  products.
- *When can a method be kernelized (Representer Theorem)?* When the regularizer is
  a non-decreasing function of $\lVert w\rVert_2$; then $w^*=\sum_i\beta_i\phi(x^i)$.
- *What makes $k$ a valid kernel?* A symmetric $k$ whose Gram matrix is PSD.

## Related
- [[support-vector-machine]]
- [[lagrange-duality]]
- [[support-vectors]]
- [[basis-functions]]
- [[polynomial-regression]]
- [[logistic-regression]]
- [[regularization]]
- [[parametric-vs-nonparametric]]
- [[positive-semidefinite-matrix]]

## Sources
- [[wdh6]]
