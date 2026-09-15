---
title: "Source: Machine Learning Wdh 9"
type: source
tags: [revision, unsupervised-learning, clustering, k-means, pca, dimensionality-reduction, image-compression]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh9.pdf
---

# Source: Machine Learning Wdh 9

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module. 13 pages, scanned. Covers **unsupervised learning**:
**clustering / k-means** and **PCA**, plus an exercise set (**Ex 9**).

## What it is
Revision sheet 9 leaves supervised learning and turns to **unsupervised learning**,
where data has **no labels**. Two workhorse methods: (1) **k-means clustering** —
partition points into $k$ groups via [[k-means|Lloyd's algorithm]] (assign to
nearest centroid, recompute centroids as cluster means, repeat), minimizing the
**distortion** (within-cluster squared distance); with initialization sensitivity,
**k-means++**, and the **elbow method** for choosing $k$. (2) **Principal Component
Analysis (PCA)** — a linear [[principal-component-analysis|dimensionality reduction]]
that centers the data, computes the covariance matrix, takes its top eigenvectors
(directions of maximum variance), and projects onto them. Closes with worked
applications including **image compression** (k-means on pixel colors; PCA on
dimensions).

## Topics covered
- [[clustering]] — unsupervised grouping of unlabeled data; problem setup.
- [[k-means]] — Lloyd's algorithm, distortion objective, k-means++, elbow method.
- [[principal-component-analysis]] — centering, covariance, eigen-decomposition, projection, variance explained.

## Key formulas / definitions
- **k-means distortion (objective):**
  $J=\sum_{j=1}^{k}\sum_{x\in C_j}\lVert x-\mu_j\rVert_2^2$.
- **Assignment step:** $c(x)=\arg\min_j\lVert x-\mu_j\rVert_2^2$.
- **Update step (optimal centroid):** $\mu_j=\dfrac{1}{|C_j|}\sum_{x\in C_j}x$
  (cluster mean — see [[wdh9-qa|Ex 9.2]] for the proof).
- **PCA:** center $\tilde x^i=x^i-\bar x$; covariance
  $\Sigma=\frac1n\sum_i\tilde x^i(\tilde x^i)^\top$; eigen-decompose
  $\Sigma v=\lambda v$; project $z=V_k^\top\tilde x$ onto the top-$k$ eigenvectors.
- **Variance explained** by top $k$ components:
  $\dfrac{\sum_{i=1}^{k}\lambda_i}{\sum_{i}\lambda_i}$.

## Exercises included
- **Ex 9.1** — k-means by hand for $k=2$ and $k=3$ (assign/update to convergence).
- **Ex 9.2** — proof that the optimal centroid is the cluster mean.
- **Ex 9.3** — image compression via k-means on pixel colors.
- **Ex 9.4** — image compression via PCA on dimensions.

Worked solutions: [[wdh9-qa]].

## Open questions
- Only linear PCA is covered (no kernel PCA / nonlinear manifolds).
- Other clustering families (hierarchical, DBSCAN, GMM/soft clustering) are not
  discussed here.
