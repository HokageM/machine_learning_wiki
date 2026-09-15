---
title: "Isomap"
type: topic
tags: [unsupervised-learning, dimensionality-reduction, isomap, manifold-learning, geodesic-distance, embedding, graph]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh11]
exam_relevance: medium
---

# Isomap

## Intuition
We often have data in a **high-dimensional space** $x^i\in\mathbb{R}^d$ that
actually **lives on a lower-dimensional manifold**. Isomap tries to *identify*
that manifold and produce a faithful low-dimensional embedding. Almost all real
data sets have a **low intrinsic dimension**: e.g. a set of images of a rotated
Utah teapot has $x^i\in\mathbb{R}^{3\cdot76\cdot101}$ pixels, but its intrinsic
dimension is only **two** (it can be embedded on a circle). Every image is a
point in pixel space, but not every point in pixel space is a "proper" image —
the valid images lie on a low-dimensional manifold.

## Key idea: geodesic distances
- In a **small local region**, the **Euclidean distance** between data points
  coincides with the **intrinsic distance** on the manifold. So local distances
  are kept unchanged.
- This does **not** hold for **large distances** (the straight line cuts through
  the ambient space, e.g. across the hole of a rolled-up "Swiss roll").
- For large distances, use the **geodesic distance** — distance measured *along
  the manifold*, not the Euclidean chord.

**Computing geodesic distances:**
1. Construct a **$k$-nearest-neighbor graph** over the data points.
2. **Shortest-path distances** in the $k$-NN graph approximate the geodesic
   distances, because the shortest path is forced to *walk along the manifold*
   through local neighborhoods.

## Algorithm
Given a data set $x^1,\dots,x^n$ and a distance function $d(x^i,x^j)$:
1. Construct the **$k$-NN graph** with edge weights equal to the pairwise
   distances.
2. Compute **shortest-path distances** on the $k$-NN graph between all pairs of
   points (approximate geodesic distances).
3. Store these distances in a distance matrix $D$.
4. Run **metric [[multidimensional-scaling|MDS]]** on $D$ — embed the data into a
   low-dimensional space while preserving the geodesic distances.

## Assumptions / when to use
- The data lies (approximately) on a **single connected manifold** with low
  intrinsic dimension.
- Neighborhoods are dense enough that the $k$-NN graph is connected and shortest
  paths track the manifold.
- Use it when linear methods like [[principal-component-analysis|PCA]] fail
  because the manifold is **curved / non-linear**.

## Strengths / weaknesses
- **+** Captures **non-linear** manifold structure that PCA/classic MDS miss;
  reuses the well-understood MDS machinery on geodesic distances.
- **–** Sensitive to the choice of $k$ (too large → "short-circuit" edges jump
  across the manifold; too small → disconnected graph); needs an all-pairs
  shortest-path computation ($O(n^2\log n)$ or worse) and an $O(n^2)$ distance
  matrix; assumes a single well-sampled manifold.

## Common exam questions
- **Why not just use Euclidean distances?** *(They only match the manifold
  locally; for large distances they cut through ambient space — use geodesic
  distances instead.)*
- **How are geodesic distances approximated?** *(Shortest paths in a $k$-NN
  graph.)*
- **What are the steps of Isomap?** *($k$-NN graph → shortest paths → distance
  matrix $D$ → metric MDS.)*
- **Give an example of low intrinsic dimension.** *(Images of a rotating object
  live on a 1-D circle / 2-D manifold despite huge pixel dimension.)*

## Related
- [[multidimensional-scaling]]
- [[principal-component-analysis]]
- [[kernel-pca]]
- [[k-nearest-neighbors]]
- [[clustering]]

## Sources
- [[wdh11]]
