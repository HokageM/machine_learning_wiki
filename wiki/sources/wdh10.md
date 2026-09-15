---
title: "Source: Machine Learning Wdh 10"
type: source
tags: [revision, unsupervised-learning, kernel-pca, mds, dimensionality-reduction, embedding, eigenvalue-decomposition]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh10.pdf
---

# Source: Machine Learning Wdh 10

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module. 10 pages, scanned. Extends [[principal-component-analysis|PCA]]
to **non-linear** and **distance-based** dimensionality reduction: **Kernel PCA**
and **Multidimensional Scaling (MDS)**, plus an exercise set (**Ex 10**).

## What it is
Revision sheet 10 continues **unsupervised learning / dimensionality reduction**.
Two methods:
1. **Kernel PCA** — a [[kernel-methods|kernelized]] version of PCA for non-linear
   principal components. Built on the tight link between the **covariance matrix**
   $C=X^\top X$ ($d\times d$) and the **kernel/Gram matrix** $K=XX^\top$ ($n\times n$):
   their non-zero eigenvalues coincide, and eigenvectors of one map to eigenvectors
   of the other. This lets PCA projections be computed **using only $K$** (kernel
   trick), never needing the feature vectors explicitly.
2. **Multidimensional Scaling (MDS)** — given only a **distance matrix** $D$
   (pairwise distances between points), recover a low-dimensional Euclidean
   embedding whose pairwise distances match $D$. Variants: **classic** (match
   scalar products via the Gram matrix, solved by eigen-decomposition), **metric**
   (minimize a stress function on distances), and **non-metric** (preserve only the
   *ordering* of distances).

## Topics covered
- [[kernel-pca]] — non-linear PCA via the kernel matrix; C↔K eigenvector duality; centered kernel PCA algorithm.
- [[multidimensional-scaling]] — recover an embedding from a distance matrix; classic/metric/non-metric MDS.

## Key formulas / definitions
- **Covariance vs. kernel matrix:** $C=X^\top X\in\mathbb{R}^{d\times d}$,
  $K=XX^\top\in\mathbb{R}^{n\times n}$; if $Ka=\lambda a$ then $v=X^\top a$ satisfies
  $Cv=\lambda v$ (normalize by $1/\sqrt\lambda$); non-zero spectra of $C$ and $K$ agree.
- **KPCA projection (no explicit $X$):** $\pi_v(X)=K\tfrac{1}{\sqrt\lambda}a$.
- **Centered kernel matrix:** $\tilde K=K-\mathbf{1}K-K\mathbf{1}+\mathbf{1}K\mathbf{1}$;
  eigen-decompose $\tilde K=A\Lambda A^\top$; embedding $Y=\tilde K V_\ell$.
- **Euclidean distance matrix:** $D$ with $d_{ij}=\lVert x_i-x_j\rVert$; valid distance
  matrix ⇔ symmetric, non-negative, triangle inequality, zero diagonal.
- **Classic MDS Gram trick:** $x_i^\top x_j=\tfrac12(d_{1i}^2+d_{1j}^2-d_{ij}^2)$
  (origin $=x_1$); build $S$, eigen-decompose $S=V\Lambda V^\top$, set
  $X=V_d\sqrt{\Lambda_d}$.
- **Metric MDS stress:** $\text{stress}=\sum_{ij}(\lVert x_i-x_j\rVert-d_{ij})^2$
  (non-convex). **Non-metric MDS:** $\sum_{ij}(f(\lVert x_i-x_j\rVert)-d_{ij})^2$ for
  a monotonic $f$.

## Exercises included
- **Ex 10.1** — relation between PCA and MDS (both eigenvalue decompositions; same
  result when $D$ is Euclidean and data is centered).
- **Ex 10.2** — proof that $\arg\max_{\lVert x\rVert=1} x^\top A x$ (symmetric $A$)
  is the eigenvector of the largest eigenvalue.
- **Ex 10.3** — sketch/compare how MDS vs. PCA embed given data.

Worked solutions: [[wdh10-qa]].

## Open questions
- Landmark/large-scale MDS approximations are not covered.
- Only the Gaussian kernel is mentioned as a KPCA example.
