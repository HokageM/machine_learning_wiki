---
title: "Exam Q&A: PCA↔MDS relation, Rayleigh-quotient maximization proof (Ex 10)"
type: exam
tags: [exam, pca, mds, kernel-pca, eigenvectors, rayleigh-quotient, proof]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh10]
exam_relevance: high
---

# Exam Q&A: PCA↔MDS relation, Rayleigh-quotient maximization proof (Ex 10)

Worked solutions to exercise set **Ex 10** from [[wdh10]]. Topic pages:
[[principal-component-analysis]], [[multidimensional-scaling]], [[kernel-pca]].

## Ex 10.1 — Relation between PCA and MDS

**Problem.** How are [[principal-component-analysis|PCA]] and classic
[[multidimensional-scaling|MDS]] related?

**Answer.** **Both are solved by an eigenvalue decomposition**, but of different
matrices:
- **Classic MDS** eigen-decomposes the **Gram (scalar-product) matrix**
  $S=V\Lambda V^\top$ (built from the distance matrix $D$).
- **PCA** eigen-decomposes the **covariance matrix**
  $\text{Cov}(X)=V\Lambda V^\top$.

These are the small/large ($n\times n$ vs. $d\times d$) duals of each other — the
same C↔K spectral relationship used in [[kernel-pca|Kernel PCA]].
$$\boxed{\ \text{PCA and classic MDS give the \emph{same} embedding when the distance matrix is Euclidean and the data is centered.}\ }$$
Intuitively: if the distances really come from centered Euclidean points, recovering
coordinates from distances (MDS) and projecting coordinates onto max-variance axes
(PCA) land on the same low-dimensional configuration.

## Ex 10.2 — Maximizing $x^\top A x$ gives the top eigenvector

**Problem.** Let $A\in\mathbb{R}^{d\times d}$ be **symmetric**. Show that the
solution of
$$\max_{x\in\mathbb{R}^d}\ x^\top A x\quad\text{s.t.}\quad\lVert x\rVert_2=1$$
is the **eigenvector of the largest eigenvalue** of $A$. *(This is exactly the PCA
objective: the first principal component maximizes projected variance.)*

**Proof.** Since $A$ is symmetric, it has real eigenvalues and an **orthonormal
eigenbasis** $v_1,\dots,v_d$ ($A v_i=\lambda_i v_i$, $v_i^\top v_j=\delta_{ij}$),
ordered $\lambda_1\ge\dots\ge\lambda_d$. Write any $x$ in this basis,
$x=\sum_{i=1}^d c_i v_i$. The unit-norm constraint becomes
$$\lVert x\rVert_2^2=x^\top x=\Bigl(\sum_i c_i v_i\Bigr)^{\!\top}\Bigl(\sum_j c_j v_j\Bigr)=\sum_{i=1}^d c_i^2=1.$$
Now expand the objective using $Av_j=\lambda_j v_j$ and orthonormality:
$$x^\top A x=\Bigl(\sum_i c_i v_i\Bigr)^{\!\top}A\Bigl(\sum_j c_j v_j\Bigr)
=\sum_{i,j}c_i c_j\,\lambda_j\,v_i^\top v_j=\sum_{i=1}^d c_i^2\lambda_i.$$
So we must maximize $\sum_i c_i^2\lambda_i$ subject to $\sum_i c_i^2=1$: a convex
combination of the eigenvalues. It is maximized by putting **all weight on the
largest** eigenvalue — $c_1^2=1$ (i.e. $c_1=1$, rest $0$), giving value
$\lambda_1$. Hence
$$\boxed{\ x^\star=v_1,\qquad \max_{\lVert x\rVert=1}x^\top A x=\lambda_1,\ }$$
the eigenvector of the largest eigenvalue. This justifies why PCA's top principal
component is the leading eigenvector of the covariance matrix.

## Ex 10.3 — Sketch: MDS vs. PCA on given data

**Problem.** Sketch how **MDS** and **PCA** embed the given point sets.

**Answer.** Both project to a lower dimension, but along the axes their respective
eigen-decompositions select. For **centered, roughly Euclidean** data they produce
**visually equivalent** 2D layouts (same relative positions up to rotation/reflection,
consistent with Ex 10.1). Differences appear when the distance matrix is **non-Euclidean**:
MDS tries to honor the given pairwise distances (possibly distorting), whereas PCA
always takes linear max-variance directions of the coordinates.
$$\boxed{\ \text{Euclidean, centered data} \Rightarrow \text{MDS and PCA sketches coincide (up to rotation/reflection).}\ }$$

## Related
- [[principal-component-analysis]]
- [[multidimensional-scaling]]
- [[kernel-pca]]
- [[positive-semidefinite-matrix]]
- [[matrix-calculus]]

## Sources
- [[wdh10]]
