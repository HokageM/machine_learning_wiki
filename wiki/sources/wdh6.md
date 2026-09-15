---
title: "Source: Machine Learning Wdh 6"
type: source
tags: [revision, duality, dual-svm, kernels, kernel-trick, representer-theorem, multiclass]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh6.pdf
---

# Source: Machine Learning Wdh 6

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus one exercise set ("Ex 6"). 12 pages, scanned.

## What it is
Revision sheet 6: how to go **non-linear** with linear methods. It starts with
**primal & dual optimization** (the Lagrangian, weak vs. strong duality), derives
the **dual SVM**, and observes that the dual depends on the data **only through
inner products** $x_i^\top x_j$. That opens the door to the **kernel trick**:
replace $x_i^\top x_j$ by a kernel $k(x_i,x_j)=\phi(x_i)^\top\phi(x_j)$ computed
without ever forming the (possibly infinite-dimensional) feature map $\phi$. The
**Representer Theorem** shows the same trick kernelizes any L2-regularized method
(least squares, ridge, logistic). Closes with a taxonomy
(**linear vs. non-linear**, **parametric vs. non-parametric**),
**multiclass classification** (OvR / OvO / direct), and exercise set "Ex 6"
(the polynomial-kernel feature map; closure of kernels under conic combination).

## Topics covered
- [[lagrange-duality]] — the Lagrangian, primal/dual problems, weak & strong duality.
- [[support-vector-machine]] — extended here with the **dual SVM** derivation.
- [[support-vectors]] — the points with dual weight $\alpha_i>0$.
- [[kernel-methods]] — the kernel trick; kernel examples; kernelizing L2 methods
  via the **Representer Theorem**.
- [[parametric-vs-nonparametric]] — fixed vs. data-growing number of parameters.
- [[multiclass-classification]] — One-vs-Rest, One-vs-One, direct.

## Key formulas / definitions
- Lagrangian for $\min f(w)$ s.t. $g_i(w)\le 0$:
  $\mathcal L(w,\alpha)=f(w)+\sum_i \alpha_i g_i(w)$, $\alpha_i\ge 0$.
- Dual function $q(\alpha)=\min_w \mathcal L(w,\alpha)$;
  **weak duality** $\max_{\alpha\ge0} q(\alpha)\le \min_w f(w)$ always;
  **strong duality** (equality) holds under convexity + Slater.
- **Dual SVM:**
  $\max_{\alpha}\ \sum_i \alpha_i - \tfrac12\sum_{i,j}\alpha_i\alpha_j y_i y_j\, x_i^\top x_j$
  s.t. $\sum_i \alpha_i y_i = 0,\ 0\le\alpha_i\ (\le C\ \text{soft margin})$.
- Recover $w=\sum_i \alpha_i y_i x_i$; **support vectors** = $\{i:\alpha_i>0\}$.
- **Kernel:** $k(x,x')=\phi(x)^\top\phi(x')$; **kernel trick** replaces every
  $x_i^\top x_j$ by $k(x_i,x_j)$; Gram matrix $K_{ij}=k(x_i,x_j)$ is PSD.
- **Representer Theorem:** for $\min_w L(w,X,y)+\lambda\,h(\lVert w\rVert_2)$
  ($h$ non-decreasing), the optimum is $w^*=\sum_i \beta_i \phi(x^i)$ ⇒ kernelizable.
- Kernelized least squares $\min_\beta\lVert K\beta-y\rVert^2$;
  kernelized ridge $\min_\beta\lVert K\beta-y\rVert^2+\lambda\beta^\top K\beta$;
  kernelized logistic $\min_\beta\sum_i\log(1+\exp(-y^i(K_{i:}\beta+b)))+\lambda\beta^\top K\beta$.

## Exercises included (Ex 6)
See [[kernels-qa]] for full worked solutions.
1. **Ex 6.1** — For the polynomial kernel $k(x,y)=(x^\top y+1)^s$, compute the
   explicit feature map $\phi$ (binomial + multinomial expansion).
2. **Ex 6.2** — Show that a conic combination $k_3=\alpha_1 k_1+\alpha_2 k_2$
   ($\alpha_1,\alpha_2>0$) of kernels is again a kernel (PSD Gram matrix).

## Open questions
- Explicit kernel examples beyond polynomial (Gaussian/RBF) are only named, not
  derived in depth here.
- The Representer Theorem is stated with justification but not fully proved.
