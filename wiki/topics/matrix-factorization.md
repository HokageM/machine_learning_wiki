---
title: "Matrix Factorization"
type: topic
tags: [unsupervised-learning, matrix-factorization, recommender-systems, collaborative-filtering, alternating-least-squares, nmf, svd, latent-features, dimensionality-reduction]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh11]
exam_relevance: high
---

# Matrix Factorization

## Intuition
**Matrix factorization (MF)** approximates a data matrix as the product of two
low-rank **factor matrices** $M\approx UV^\top$. Each row of $U$ and $V$ is a
**latent feature vector** — a compact code that explains the observed entries.
The canonical motivation is **recommender systems**, but the same idea powers
[[topic-modeling|topic modeling]], image feature extraction, and even a
reformulation of [[k-means]].

## Recommender systems (motivation)
Based on a user's previous behavior, recommend items (products, movies, songs).
For **movie recommendation**:
- **Input:** a set of $m$ movies, a set of $n$ users, and a set of **ratings**
  (e.g. $1\to5$), collected in a **sparse rating matrix** $R$ (most entries are
  unknown, shown as $\ast$).
- **Modeling idea:** *similar movies should get similar ratings* and *similar
  users should give similar ratings*. **Goal:** fill in the whole matrix.
- Imagine each movie has a feature vector $u\in\mathbb{R}^k$ (content of comedy,
  action, ...) and each user a feature vector $v\in\mathbb{R}^k$ (affinity for
  comedy, action, ...). Then the predicted rating is
  $$m_{ij}=u_i^\top v_j=\sum_{\ell=1}^{k}u_{i\ell}v_{j\ell},$$
  and the full predicted matrix is $M=UV^\top$ with $U\in\mathbb{R}^{m\times k}$,
  $V\in\mathbb{R}^{n\times k}$.

## The factorization problem
We do **not** have $U$ and $V$; we only have the sparse $R$. Find factor matrices
so predictions match the **observed** ratings:
$$\min_{U\in\mathbb{R}^{m\times k},\,V\in\mathbb{R}^{n\times k}}
\sum_{(i,j)\in R}\bigl(r_{ij}-u_i^\top v_j\bigr)^2
=\min_{U,V}\lVert R-UV^\top\rVert_{2,R}^2,$$
where $\lVert A\rVert_{2,R}^2=\sum_{(i,j)\in R}a_{ij}^2$ sums **only over observed
entries**. This is **non-convex** but a smooth optimization problem; standard
**[[gradient-descent]]** finds a local minimum. It is **NP-hard** in general but
works great in practice.

## Alternating Least Squares (ALS)
A **block-coordinate descent** approach to $\min_{U,V}\lVert R-UV^\top\rVert_2^2$:
1. **Fix $U$**, solve for $V$.
2. **Fix $V$**, solve for $U$.
3. **Repeat.**

Fixing $U$ and solving for $V$ decomposes into $n$ independent **least-squares
problems** (one per user), and vice versa — each subproblem is convex and has a
closed form. This is the **Alternating Least Squares (ALS)** algorithm.

**Interpretability:** the learned latent features often make sense — e.g. one
vector direction encodes *lowbrow → serious comedies*, another *mainstream →
independent movies*. MF can frequently assign real meaning to the artificial
features.

## Variants
- **Regularized MF:** add a penalty to avoid overfitting sparse data:
  $\min_{U,V}\lVert R-UV^\top\rVert_2^2+\lambda\bigl(\lVert U\rVert_{\text{Fro}}^2+\lVert V\rVert_{\text{Fro}}^2\bigr)$
  (see [[regularization]]).
- **Non-negative MF (NMF):** $\min_{U,V}\lVert R-UV^\top\rVert^2$ s.t. $U,V\ge0$;
  non-convex and NP-hard, but non-negativity yields **parts-based**,
  interpretable factors.
- **Dense / full MF via SVD:** if the matrix is fully observed,
  $\min_{U,V}\lVert R-UV^\top\rVert_{\text{Fro}}^2$ has an **optimal** solution
  from the **singular value decomposition** (Eckart–Young); non-convex but solved
  efficiently.

## Applications
- A **very universal** method to attach feature vectors to objects given an input
  matrix.
- **[[topic-modeling|Topic modeling]]** / word embedding / document
  classification (word–document matrix).
- **Voice separation**, **image embedding** and identifying latent features in
  images.
- **[[k-means]] as MF:** $\min\lVert X^\top-UZ\rVert_{\text{Fro}}^2$ s.t.
  $Z\in\mathbb{N}^{k\times n},\ \sum_i z_{ij}=1$ (hard cluster assignment).
  **Lloyd's algorithm** is exactly block-coordinate descent on this objective.
  Relaxing to $Z\ge0$ (with $\sum_i z_{ij}=1$) gives **soft clustering**.

## Strengths / weaknesses
- **+** Universal, uncovers **latent features**, can **impute** missing data,
  fast and needs little data; can rephrase many problems (recommendation, topics,
  clustering) as MF.
- **–** Non-convex / NP-hard objective (local minima); must choose the latent
  dimension $k$; sparse observations can overfit without regularization.

## Common exam questions
- **What does $M=UV^\top$ mean in a recommender system?** *(Row of $U$ = movie
  latent vector, row of $V$ = user latent vector; $u_i^\top v_j$ = predicted
  rating.)*
- **Why sum the loss only over observed entries?** *(The rating matrix is sparse;
  unknown entries are what we want to predict, not fit.)*
- **What is ALS?** *(Block-coordinate descent: alternately fix one factor and
  solve a least-squares problem for the other.)*
- **NMF vs. plain MF?** *(Non-negativity constraint $U,V\ge0$ → interpretable,
  parts-based factors.)*
- **When can MF be solved optimally?** *(Fully observed matrix → SVD.)*
- **How is k-means a matrix factorization?** *(Constrain $Z$ to one-hot columns;
  Lloyd's algorithm = block-coordinate descent.)*

## Related
- [[topic-modeling]]
- [[k-means]]
- [[principal-component-analysis]]
- [[gradient-descent]]
- [[regularization]]
- [[least-squares-regression]]

## Sources
- [[wdh11]]
