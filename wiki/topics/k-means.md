---
title: "k-Means Clustering"
type: topic
tags: [unsupervised-learning, clustering, k-means, lloyd, k-means++, elbow-method]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh9]
exam_relevance: high
---

# k-Means Clustering

## Intuition
**k-means** partitions $n$ unlabeled points into **$k$ clusters**, each summarized
by a **centroid** (prototype). It alternates between (a) assigning every point to
its **nearest centroid** and (b) moving each centroid to the **mean** of the points
assigned to it. Repeating these two steps steadily tightens the clusters until
nothing changes. It is the prototypical [[clustering]] algorithm.

## Objective (distortion)
k-means minimizes the **distortion** / within-cluster sum of squared distances:
$$J(\{C_j\},\{\mu_j\})=\sum_{j=1}^{k}\sum_{x\in C_j}\lVert x-\mu_j\rVert_2^2,$$
where $C_j$ is the set of points assigned to cluster $j$ and $\mu_j$ its centroid.
Both the **assignments** and the **centroids** are optimized. $J$ is guaranteed to
**decrease (or stay equal) at every step**, so the algorithm converges — but only to
a **local** minimum, since $J$ is non-convex in the joint variables.

## Algorithm (Lloyd's algorithm)
1. **Initialize** $k$ centroids $\mu_1,\dots,\mu_k$ (e.g. random points, or
   [[#k-means++|k-means++]]).
2. **Assignment step** — assign each point to its nearest centroid:
   $$c(x)=\arg\min_{j}\lVert x-\mu_j\rVert_2^2.$$
3. **Update step** — recompute each centroid as the mean of its cluster:
   $$\mu_j=\frac{1}{|C_j|}\sum_{x\in C_j}x.$$
   (This mean is provably the distortion-minimizing centroid — see
   [[wdh9-qa|Ex 9.2]].)
4. **Repeat** steps 2–3 until assignments no longer change (convergence).

## Initialization sensitivity
Because $J$ is non-convex, the final clustering **depends on the initial centroids**;
a bad initialization can converge to a poor local optimum. Two standard remedies:
- **Multiple restarts** — run several random initializations and keep the one with
  the lowest distortion $J$.
- <a id="k-means++"></a>**k-means++** — choose initial centroids one at a time,
  each with probability proportional to its **squared distance** to the nearest
  already-chosen centroid. This spreads seeds out and typically gives much better,
  more reliable clusterings.

## Choosing k (elbow method)
$k$ is a hyperparameter. Plot the distortion $J$ against $k$: it always decreases as
$k$ grows (more centroids fit tighter), but the **marginal gain flattens**. The
**"elbow"** — the $k$ where the curve bends and further increases give little
improvement — is a good practical choice. (Extreme case: $k=n$ gives $J=0$ but is
useless.)

## Assumptions / when to use
- Works best for **roughly spherical, similarly-sized** clusters (uses Euclidean
  distance).
- **Scale features first** ([[feature-scaling]]) — otherwise large-range features
  dominate the distance.
- Struggles with elongated, non-convex, or very different-density clusters.

## Strengths / weaknesses
- **+** Simple, fast, scales well; easy to interpret (each cluster = a prototype).
- **–** Must pick $k$; only a local optimum (init-sensitive); assumes spherical
  clusters; sensitive to outliers (mean-based).

## Common exam questions
- **State Lloyd's algorithm** and its two alternating steps. *(Assign to nearest
  centroid; move centroid to cluster mean.)*
- **Why does k-means converge?** *(Each step never increases the distortion $J$,
  which is bounded below.)*
- **Does it find the global optimum?** *(No — only a local minimum; use k-means++
  or multiple restarts.)*
- **How do you choose $k$?** *(Elbow method on the distortion curve.)*
- Run k-means **by hand** for a small dataset — see [[wdh9-qa|Ex 9.1]].

## Related
- [[clustering]]
- [[principal-component-analysis]]
- [[feature-scaling]]
- [[gradient-descent]]
- [[convexity]]

## Sources
- [[wdh9]]
