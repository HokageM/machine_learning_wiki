---
title: "Source: Machine Learning Wdh 11"
type: source
tags: [revision, unsupervised-learning, isomap, manifold-learning, matrix-factorization, recommender-systems, topic-modeling, nmf, dimensionality-reduction]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh11.pdf
---

# Source: Machine Learning Wdh 11

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module. 8 pages, scanned. Covers **Isomap** (non-linear
manifold learning) and **Matrix Factorization** as a unifying framework for
**recommender systems**, **topic modeling**, and beyond. Theory only — no
exercise set.

## What it is
Revision sheet 11 has two themes:

1. **Isomap** — a non-linear dimensionality-reduction method for data that lives
   on a low-dimensional **manifold** embedded in a high-dimensional space. It
   replaces Euclidean distances by **geodesic distances** (approximated by
   shortest paths in a $k$-nearest-neighbor graph) and then runs
   [[multidimensional-scaling|metric MDS]] on those distances.
2. **Matrix Factorization (MF)** — approximate a data matrix as a product of two
   low-rank factor matrices $M\approx UV^\top$. Introduced via **recommender
   systems** (fill in a sparse rating matrix), then generalized to **topic
   modeling** on documents (with **NMF**/TF-IDF), image features, and a
   reformulation of [[k-means]]. Solved by gradient descent or **alternating
   least squares (ALS)**.

## Topics covered
- [[isomap]] — manifold learning; geodesic distances via $k$-NN graph shortest paths + metric MDS.
- [[matrix-factorization]] — $M\approx UV^\top$; recommender systems, ALS, regularized/non-negative MF, SVD, link to k-means.
- [[topic-modeling]] — document-term matrix, TF-IDF, NMF and KL-divergence objective to assign topics to documents and words.

## Key formulas / definitions
- **Geodesic distance (Isomap):** for large distances use distances *along the
  manifold*, approximated by shortest paths in the $k$-NN graph (edge weights =
  pairwise distances); local Euclidean distances are kept unchanged. Then embed
  with metric MDS.
- **Rating prediction:** $m_{ij}=u_i^\top v_j$, so the full predicted matrix is
  $M=UV^\top$ with $U\in\mathbb{R}^{m\times k}$, $V\in\mathbb{R}^{n\times k}$.
- **MF objective (recommender):**
  $\min_{U,V}\sum_{(i,j)\in R}(r_{ij}-u_i^\top v_j)^2=\min_{U,V}\lVert R-UV^\top\rVert_{2,R}^2$,
  where the norm sums only over **observed** entries.
- **Regularized MF:** add $\lambda(\lVert U\rVert_{\text{Fro}}^2+\lVert V\rVert_{\text{Fro}}^2)$.
- **Non-negative MF (NMF):** $\min_{U,V}\lVert R-UV^\top\rVert^2$ s.t. $U,V\ge 0$.
- **Full (dense) MF:** $\min_{U,V}\lVert R-UV^\top\rVert_{\text{Fro}}^2$ has an
  optimal solution via **SVD**.
- **TF-IDF:** $\text{TF}=w_{ij}/(\text{length of doc }i)$,
  $\text{IDF}=\log\frac{m}{\#\text{docs containing word }j}$ (smoothed:
  $\log\frac{m}{1+\#\text{docs}}$), score $=\text{TF}\cdot\text{IDF}$.
- **KL objective for topic modeling:** $\min_{U,V\ge0}\mathrm{KL}(W\,\Vert\,UV^\top)$
  with $\mathrm{KL}(p\Vert q)=\sum_i p_i\log(p_i/q_i)-p_i+q_i$.
- **k-means as MF:** $\min\lVert X^\top-UZ\rVert_{\text{Fro}}^2$ s.t.
  $Z\in\mathbb{N}^{k\times n}$, $\sum_i z_{ij}=1$ (hard assignment); relaxing
  $Z\ge0$ gives **soft clustering**.

## Exercises included
None — theory only (no Ex 11).

## Open questions
- Optimization details of ALS (closed-form per-factor least-squares step) are only
  sketched.
- Specific multiplicative-update rules for NMF are not derived.
