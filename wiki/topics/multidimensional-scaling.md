---
title: "Multidimensional Scaling (MDS)"
type: topic
tags: [unsupervised-learning, dimensionality-reduction, mds, embedding, distance-matrix, eigenvalue-decomposition]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh10]
exam_relevance: high
---

# Multidimensional Scaling (MDS)

## Intuition
**MDS** answers the inverse problem: given only a **distance matrix**
$D\in\mathbb{R}^{n\times n}$ with pairwise distances $d_{ij}=\lVert x_i-x_j\rVert$,
can we **recover** points $x^1,\dots,x^n\in\mathbb{R}^d$ whose pairwise distances
match $D$? More generally, given abstract objects and a **similarity/distance
measure** between them, find an embedding $\phi:\mathcal{X}\to\mathbb{R}^d$ with
$\lVert\phi(x^i)-\phi(x^j)\rVert\approx d_{ij}$.

## Why embed?
- **Visualization** — map objects to 2D/3D to see structure.
- **Reveal low-dimensional structure** in the data.
- **Enable Euclidean algorithms** — many methods are only defined for Euclidean
  vectors; MDS produces such a representation from mere distances.

## Euclidean distance matrices
$D$ is a valid **distance matrix** iff it is **symmetric**, **non-negative**, obeys
the **triangle inequality**, and has **zero diagonal**. If $D$ actually comes from
points in $\mathbb{R}^d$ it is a **Euclidean Distance Matrix** and can be embedded
exactly; for general distance matrices an exact embedding may be impossible without
**distorting** the data.

## Classic MDS
Minimizes error w.r.t. **pairwise scalar products** (the Gram matrix
$S=(x_i^\top x_j)$). The trick expresses $S$ from $D$ alone: since
$d_{ij}^2=\lVert x_i-x_j\rVert^2=x_i^\top x_i+x_j^\top x_j-2x_i^\top x_j$, fixing the
origin at a point (e.g. $x_1$) gives
$$x_i^\top x_j=\tfrac12\left(d_{1i}^2+d_{1j}^2-d_{ij}^2\right).$$
Then find points minimizing the strain
$\min_{X\in\mathbb{R}^{n\times d}}\lVert S-XX^\top\rVert_{\text{Fro}}^2$.

**Algorithm.**
1. Compute $S$ with $s_{ij}=\tfrac12(d_{1i}^2+d_{1j}^2-d_{ij}^2)$.
2. Eigen-decompose $S=V\Lambda V^\top$.
3. Take $V_d$ = first $d$ columns (largest eigenvalues) and $\Lambda_d$ the
   corresponding $d\times d$ diagonal block.
4. Embedding $X=V_d\sqrt{\Lambda_d}$; row $i$ of $X$ = coordinates of point $i$.

If $D$ came from $\mathbb{R}^d$, $S$ has rank $d$ ($n-d$ zero eigenvalues) so the
spectrum tells you which $d$ to pick; otherwise pick $d$ from the largest
eigenvalues. **Connection to PCA:** classic MDS and [[principal-component-analysis|PCA]]
give the **same** embedding when the distances are Euclidean and the data is
centered (see [[wdh10-qa|Ex 10.1]]).

## Metric MDS
Minimizes error directly on the **distances** via a **stress** function:
$$\text{stress}(X)=\sum_{ij}\bigl(\lVert x_i-x_j\rVert-d_{ij}\bigr)^2.$$
This is **non-convex** (many local minima); solved with standard non-convex
optimizers to recover $x^1,\dots,x^n$. Two error sources: (i) $D$ may not be
Euclidean (no perfect embedding exists) and (ii) the optimizer may return a local
minimum. Use metric MDS only when data is roughly Euclidean, and treat results with
care.

## Non-metric MDS
Given only an **ordering** of distances (whether $d_{ij}<d_{k\ell}$), not their
values. Find an embedding preserving that ordering by minimizing
$$\sum_{ij}\bigl(f(\lVert x_i-x_j\rVert)-d_{ij}\bigr)^2$$
over a **monotonic** function $f$ and the points, alternating between (1) computing
the embedding and (2) fitting $f$. Highly non-convex.

## Strengths / weaknesses
- **+** Works from **distances/similarities only** (no coordinates needed); classic
  MDS has a closed-form eigen-solution; great for visualization.
- **–** Metric/non-metric variants are non-convex (local minima); non-Euclidean $D$
  cannot be embedded without distortion; $O(n^2)$ distance matrix.

## Common exam questions
- **When is $D$ a valid distance matrix?** *(Symmetric, non-negative, triangle
  inequality, zero diagonal.)*
- **Classic MDS: how do you get scalar products from distances?**
  *($x_i^\top x_j=\tfrac12(d_{1i}^2+d_{1j}^2-d_{ij}^2)$; then eigen-decompose.)*
- **Classic vs. metric vs. non-metric MDS?** *(Scalar-product error / distance
  stress / order-preserving.)*
- **Relation to PCA?** *(Same result for centered Euclidean data — see
  [[wdh10-qa|Ex 10.1]].)*

## Related
- [[principal-component-analysis]]
- [[kernel-pca]]
- [[positive-semidefinite-matrix]]
- [[matrix-calculus]]
- [[clustering]]

## Sources
- [[wdh10]]
