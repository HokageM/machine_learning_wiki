---
title: "Exam Q&A: Polynomial kernel & kernel closure (Ex 6)"
type: exam
tags: [exam, kernels, polynomial-kernel, feature-map, psd, multinomial]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh6]
exam_relevance: high
---

# Exam Q&A: Polynomial kernel & kernel closure (Ex 6)

Worked solutions to exercise set **Ex 6** from [[wdh6]]. Topic pages:
[[kernel-methods]], [[positive-semidefinite-matrix]], [[support-vector-machine]].

## Ex 6.1 — Feature map of the polynomial kernel

**Problem.** For the **polynomial kernel** of degree $s$,
$$k(x,y)=(x^\top y+1)^s,\qquad x,y\in\mathbb R^n,$$
find an explicit feature map $\phi$ with $k(x,y)=\phi(x)^\top\phi(y)$.

**Step 1 — binomial theorem.** With $a=x^\top y$ and $b=1$,
$$(x^\top y+1)^s=\sum_{k=0}^{s}\binom{s}{k}(x^\top y)^k.$$

**Step 2 — expand $(x^\top y)^k$ with the multinomial theorem.** Write
$x^\top y=\sum_{j=1}^n x_j y_j$. Using multi-indices $\alpha=(\alpha_1,\dots,\alpha_n)$
with $|\alpha|=\sum_j\alpha_j=k$,
$$(x^\top y)^k=\Big(\sum_{j} x_j y_j\Big)^k
  =\sum_{|\alpha|=k}\binom{k}{\alpha}\prod_{j=1}^n (x_j y_j)^{\alpha_j}
  =\sum_{|\alpha|=k}\binom{k}{\alpha}\Big(\prod_j x_j^{\alpha_j}\Big)\Big(\prod_j y_j^{\alpha_j}\Big),$$
where $\binom{k}{\alpha}=\dfrac{k!}{\alpha_1!\cdots\alpha_n!}$ is the multinomial
coefficient.

**Step 3 — read off $\phi$.** Combining both sums, $k(x,y)$ is a sum of products
$\big(c_\alpha x^\alpha\big)\big(c_\alpha y^\alpha\big)$ with
$x^\alpha=\prod_j x_j^{\alpha_j}$. So the feature map has **one coordinate per
multi-index $\alpha$ with $|\alpha|\le s$**:
$$\boxed{\ \phi(x)=\left(\ \sqrt{\binom{s}{|\alpha|}\binom{|\alpha|}{\alpha}}\;\prod_{j=1}^n x_j^{\alpha_j}\ \right)_{\,|\alpha|\le s}.\ }$$
The features are all **monomials of degree $\le s$**, each scaled by the square
root of its (binomial × multinomial) coefficient.

**Worked case $s=2$, $x\in\mathbb R^n$.** Here
$$k(x,y)=(x^\top y)^2+2\,(x^\top y)+1.$$
Matching terms gives
$$\phi(x)=\big(\underbrace{x_1^2,\dots,x_n^2}_{\text{degree 2}},\ \underbrace{\sqrt2\,x_ix_j\ (i<j)}_{\text{cross terms}},\ \underbrace{\sqrt2\,x_1,\dots,\sqrt2\,x_n}_{\text{degree 1}},\ \underbrace{1}_{\text{degree 0}}\big).$$
One checks $\phi(x)^\top\phi(y)=\sum_i x_i^2y_i^2+2\sum_{i<j}x_ix_jy_iy_j+2\sum_i x_iy_i+1=(x^\top y+1)^2$. ✓

**Takeaway.** The degree-$s$ polynomial kernel corresponds to a feature space of
**all monomials up to degree $s$** — dimension $\binom{n+s}{s}$, which blows up
fast. The [[kernel-methods|kernel trick]] lets us use it while only ever computing
the scalar $(x^\top y+1)^s$.

## Ex 6.2 — Conic combinations of kernels are kernels

**Problem.** Let $k_1,k_2$ be valid kernels and $\alpha_1,\alpha_2>0$. Show that
$$k_3(x,x')=\alpha_1 k_1(x,x')+\alpha_2 k_2(x,x')$$
is again a valid kernel.

**Criterion.** A symmetric function $k$ is a valid kernel **iff** every Gram
matrix $K=(k(x_i,x_j))_{ij}$ is **[[positive-semidefinite-matrix|positive
semidefinite]]** (Mercer): $z^\top K z\ge 0$ for all $z$.

**Proof.** Fix any points $x_1,\dots,x_m$ and form the Gram matrices $K_1,K_2,K_3$
of $k_1,k_2,k_3$. By assumption $K_1\succeq 0$ and $K_2\succeq 0$. Since
$k_3=\alpha_1k_1+\alpha_2k_2$ entrywise, $K_3=\alpha_1K_1+\alpha_2K_2$. For any
$z\in\mathbb R^m$,
$$z^\top K_3 z=\alpha_1\,\underbrace{z^\top K_1 z}_{\ge 0}+\alpha_2\,\underbrace{z^\top K_2 z}_{\ge 0}\ \ge\ 0,$$
because $\alpha_1,\alpha_2>0$. Symmetry of $K_3$ is inherited from $K_1,K_2$.
Hence $K_3\succeq 0$ for all choices of points, so
$$\boxed{\ k_3=\alpha_1k_1+\alpha_2k_2\ \text{is a valid kernel}.\ }$$

**Remark.** This is the **conic-combination closure** used to build kernels
compositionally (also holds for products and other operations); it justifies the
"closure" bullet in [[kernel-methods]].

## Related
- [[kernel-methods]]
- [[positive-semidefinite-matrix]]
- [[support-vector-machine]]
- [[basis-functions]]

## Sources
- [[wdh6]]
