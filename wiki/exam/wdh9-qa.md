---
title: "Exam Q&A: k-means & PCA — by hand, centroid proof, image compression (Ex 9)"
type: exam
tags: [exam, clustering, k-means, pca, image-compression, proof]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh9]
exam_relevance: high
---

# Exam Q&A: k-means & PCA — by hand, centroid proof, image compression (Ex 9)

Worked solutions to exercise set **Ex 9** from [[wdh9]]. Topic pages:
[[clustering]], [[k-means]], [[principal-component-analysis]].

## Ex 9.1 — k-means by hand ($k=2$ and $k=3$)

**Problem.** Given a small set of 2D points, run [[k-means|Lloyd's algorithm]] to
convergence, once with $k=2$ and once with $k=3$.

**Method (both cases).** Repeat until assignments stop changing:
1. **Assign** each point to the nearest current centroid,
   $c(x)=\arg\min_j\lVert x-\mu_j\rVert_2^2$ (squared Euclidean distance — compute
   $\lVert x-\mu_j\rVert^2$ to each centroid and pick the smallest).
2. **Update** each centroid to the **mean** of its assigned points,
   $\mu_j=\frac{1}{|C_j|}\sum_{x\in C_j}x$.

Two full assign→update iterations are typically enough for these toy datasets before
the assignment is stable.
$$\boxed{\ \text{Converged clusters} = \text{the assignment that no longer changes; larger }k\text{ gives smaller distortion }J.\ }$$

**Note.** The final clustering depends on the **initial centroids**; a different
initialization can give a different local optimum, which is why [[k-means|k-means++]]
or multiple restarts are used.

## Ex 9.2 — The optimal centroid is the cluster mean

**Problem.** Show that, for a fixed assignment, the centroid $\mu_j$ minimizing the
distortion of cluster $C_j$ is the **mean** of its points.

**Proof.** Fix cluster $C_j$ with $m=|C_j|$ points. Its contribution to the
distortion, using $\lVert v\rVert_2^2=v^\top v$, is
$$J_j(\mu)=\sum_{x\in C_j}\lVert x-\mu\rVert_2^2
        =\sum_{x\in C_j}(x-\mu)^\top(x-\mu).$$
Take the gradient with respect to $\mu$ (see [[matrix-calculus]]) and set it to $0$:
$$\nabla_\mu J_j=\sum_{x\in C_j}-2\,(x-\mu)=0
\;\Longrightarrow\;\sum_{x\in C_j}x=m\,\mu.$$
Therefore
$$\boxed{\ \mu_j=\frac{1}{|C_j|}\sum_{x\in C_j}x\ }$$
which is the cluster mean. It is a **minimum** because $J_j$ is a convex quadratic in
$\mu$ (Hessian $2mI\succ0$; see [[convexity]]). This justifies the update step of
Lloyd's algorithm.

## Ex 9.3 — Image compression with k-means

**Problem.** Use clustering to compress an image.

**Idea.** Treat each **pixel as a point in color space** (e.g. its $(R,G,B)$ vector).
Run [[k-means]] with $k$ clusters over all pixels to find $k$ representative colors
(the centroids — the "most important colors"). **Replace each pixel by its nearest
centroid color.**
$$\boxed{\ \text{Store only }k\text{ palette colors + one cluster index per pixel} \Rightarrow \text{fewer distinct colors, smaller image.}\ }$$
Larger $k$ ⇒ better fidelity but less compression; this is **vector quantization**.

## Ex 9.4 — Image compression with PCA

**Problem.** Use PCA to compress an image.

**Idea.** Here compression reduces the **number of dimensions** rather than colors.
Represent the image as a data matrix, run [[principal-component-analysis|PCA]], keep
only the **top $k$ principal components** (which capture most of the variance), and
store the low-dimensional projection plus the components.
$$\boxed{\ \text{Keep top-}k\text{ components (most variance)} \Rightarrow \text{approximate reconstruction with far fewer numbers.}\ }$$
The **variance-explained** ratio $\frac{\sum_{i\le k}\lambda_i}{\sum_i\lambda_i}$
quantifies the fidelity/compression trade-off. Contrast with Ex 9.3: **k-means
reduces the number of distinct colors; PCA reduces the number of dimensions.**

## Related
- [[k-means]]
- [[principal-component-analysis]]
- [[clustering]]
- [[matrix-calculus]]
- [[convexity]]

## Sources
- [[wdh9]]
