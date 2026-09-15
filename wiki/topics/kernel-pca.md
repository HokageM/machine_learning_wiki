---
title: "Kernel PCA"
type: topic
tags: [unsupervised-learning, dimensionality-reduction, kernel-pca, kernel-trick, eigenvectors, non-linear]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh10]
exam_relevance: high
---

# Kernel PCA

## Intuition
Ordinary [[principal-component-analysis|PCA]] can only find **linear** principal
directions. **Kernel PCA (KPCA)** applies the [[kernel-methods|kernel trick]] to
run PCA in a high-dimensional **feature space** $\phi(x)$, so the principal
components are **non-linear** in the original data — capturing curved structure
that linear PCA misses. The key is that everything can be expressed through the
**kernel matrix** $K$ (inner products), so $\phi$ never has to be computed
explicitly.

## Covariance matrix vs. kernel matrix
Stack $n$ centered points as rows of $X\in\mathbb{R}^{n\times d}$. Two matrices:
- **Covariance matrix** $C=X^\top X\in\mathbb{R}^{d\times d}$ — scalar products of
  coordinates ($C_{k\ell}=\sum_i x^i_k x^i_\ell$).
- **Kernel / Gram matrix** $K=XX^\top\in\mathbb{R}^{n\times n}$ — scalar products of
  points ($K_{ij}=x^{i\top}x^j$).

**Spectral duality.** For $\lambda\neq0$:
- If $Ka=\lambda a$ (eigenvector of $K$), then $v=X^\top a$ is an eigenvector of $C$
  with the **same** eigenvalue $\lambda$: $Cv=\lambda v$. To get a unit vector,
  normalize by $1/\sqrt\lambda$ (since $\lVert v\rVert=\sqrt\lambda$ when
  $\lVert a\rVert=1$).
- Conversely, if $Cv=\lambda v$ then $a=Xv$ is an eigenvector of $K$ with eigenvalue
  $\lambda$.

$C$ is $d\times d$ (so $d$ eigenvalues) and $K$ is $n\times n$ (so $n$ eigenvalues);
they agree on all **non-zero** eigenvalues — the extra ones are zero. This is what
makes KPCA computable purely from $K$.

## Projections without $X$
The whole point: we only need **projections** onto principal components, not the
components themselves. The projection of the data onto eigenvector $v=\frac{1}{\sqrt\lambda}X^\top a$ is
$$\pi_v(X)=Xv=K\,\tfrac{1}{\sqrt\lambda}\,a,$$
which depends on $X$ only through the kernel matrix $K$. Do this for the $\ell$
largest eigenvectors $a$ of $K$ ⇒ the low-dimensional embedding, **without ever
touching $X$ explicitly**. Replacing $K$ by a non-linear kernel (e.g. Gaussian)
gives non-linear PCA.

## Algorithm (Kernel PCA)
**Input:** kernel matrix $K$, target dimension $\ell$.
1. **Center in feature space** — compute the centered kernel matrix
   $$\tilde K=K-\mathbf{1}K-K\mathbf{1}+\mathbf{1}K\mathbf{1},$$
   where $\mathbf{1}$ is the $n\times n$ matrix with all entries $1/n$.
2. **Eigen-decompose** $\tilde K=A\Lambda A^\top$; let $A_{:,k}$ be the $k$-th
   eigenvector and $\lambda_k$ its eigenvalue.
3. **Build** $V_\ell$ whose columns are $A_{:,k}/\sqrt{\lambda_k}$, $k=1,\dots,\ell$.
4. **Low-dimensional representation:** $Y=\tilde K\,V_\ell\in\mathbb{R}^{n\times\ell}$.

**Output:** $Y$, the $\ell$-dimensional embedding. *(Example kernel: Gaussian /
RBF.)*

## Strengths / weaknesses
- **+** Captures **non-linear** structure; needs only the kernel matrix; inherits
  the flexibility of [[kernel-methods]].
- **–** $K$ is $n\times n$ — scales with the number of points (expensive for large
  $n$); the mapping back to input space (pre-image) is not straightforward; must
  choose a kernel and its parameters.

## Common exam questions
- **Why can PCA be run through the kernel matrix?** *(Non-zero eigenvalues of
  $C=X^\top X$ and $K=XX^\top$ coincide; eigenvectors map $v=X^\top a$.)*
- **Why don't we need $X$ explicitly?** *(Projections $\pi_v(X)=K\frac{1}{\sqrt\lambda}a$
  depend only on $K$.)*
- **What does the centering formula do?** *(Centers the data in feature space where
  $\phi(x)$ is unknown.)*
- **Kernel PCA vs. PCA?** *(KPCA = PCA in feature space ⇒ non-linear components.)*

## Related
- [[principal-component-analysis]]
- [[kernel-methods]]
- [[multidimensional-scaling]]
- [[positive-semidefinite-matrix]]
- [[matrix-calculus]]

## Sources
- [[wdh10]]
