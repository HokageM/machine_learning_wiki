---
title: "Principal Component Analysis (PCA)"
type: topic
tags: [unsupervised-learning, dimensionality-reduction, pca, covariance, eigenvectors, variance]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh9]
exam_relevance: high
---

# Principal Component Analysis (PCA)

## Intuition
**PCA** is a linear **dimensionality-reduction** technique. It finds a new set of
orthogonal axes — the **principal components** — ordered so that the **first captures
the most variance** in the data, the second the most of the remaining variance, and
so on. Keeping only the top few components lets you represent high-dimensional data
in a low-dimensional space while **losing as little variance (information) as
possible**. It is an [[clustering|unsupervised]] method: no labels are used.

## Procedure
Given $n$ points $x^1,\dots,x^n\in\mathbb{R}^d$:
1. **Center** the data (subtract the mean): $\tilde x^i=x^i-\bar x$, with
   $\bar x=\frac1n\sum_i x^i$. (Optionally **standardize** each feature —
   [[feature-scaling]] — so no feature dominates by scale.)
2. **Covariance matrix:**
   $$\Sigma=\frac1n\sum_{i=1}^{n}\tilde x^i(\tilde x^i)^\top\in\mathbb{R}^{d\times d}.$$
   $\Sigma$ is symmetric [[positive-semidefinite-matrix|positive semidefinite]].
3. **Eigen-decomposition:** solve $\Sigma v=\lambda v$. The eigenvectors
   $v_1,\dots,v_d$ (the **principal components**) are orthogonal; their eigenvalues
   $\lambda_1\ge\lambda_2\ge\dots\ge0$ give the **variance along each direction**.
4. **Project** onto the top $k$ eigenvectors $V_k=[v_1,\dots,v_k]$:
   $$z=V_k^\top\tilde x\in\mathbb{R}^k.$$
   The $z$ are the low-dimensional coordinates; $\tilde x\approx V_k z$ reconstructs
   an approximation back in the original space.

## Variance explained
The fraction of total variance retained by the top $k$ components is
$$\frac{\sum_{i=1}^{k}\lambda_i}{\sum_{i=1}^{d}\lambda_i}.$$
Choose $k$ to keep a target fraction (e.g. 90–95%). Plotting cumulative variance
against $k$ gives a "scree"/elbow-style guide, analogous to the [[k-means|elbow
method]].

## When does PCA make sense?
- Data that is **Gaussian-like / linearly correlated**, where variance is a good
  proxy for information and the important structure lies in a **linear subspace**.
- Features are **correlated** (redundant), so a lower-dimensional linear combination
  captures most of the signal.
- Less suitable when structure is **nonlinear** (a curved manifold) — variance-based
  linear axes then miss it.

## Applications
- **Dimensionality reduction** — fewer features → faster models, less
  [[overfitting-underfitting|overfitting]], less storage.
- **Data visualization** — project to 2D/3D to eyeball structure.
- **Noise filtering** — drop low-variance components (often noise).
- **Feature extraction / compression** — e.g. [[wdh9-qa|image compression]]
  (Ex 9.4).

## Strengths / weaknesses
- **+** Simple, unsupervised, decorrelates features, principled variance-based
  ranking of directions.
- **–** Linear only; components can be hard to interpret; scale-sensitive (needs
  centering / standardization); maximum-variance directions are not always the most
  **discriminative** ones (contrast with supervised [[discriminant-analysis|LDA]]).

## Common exam questions
- **List the steps of PCA.** *(Center → covariance → eigen-decompose → project onto
  top-$k$ eigenvectors.)*
- **What do the eigenvalues represent?** *(Variance captured along each principal
  component.)*
- **How do you choose the number of components?** *(Cumulative variance explained /
  scree elbow.)*
- **PCA vs. LDA?** *(PCA is unsupervised, maximizes variance; LDA is supervised,
  maximizes class separation — see [[discriminant-analysis]].)*
- **When does PCA fail?** *(Nonlinear structure; when variance ≠ relevance.)*

## Related
- [[clustering]]
- [[k-means]]
- [[positive-semidefinite-matrix]]
- [[feature-scaling]]
- [[discriminant-analysis]]
- [[matrix-calculus]]

## Sources
- [[wdh9]]
