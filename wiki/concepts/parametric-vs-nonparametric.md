---
title: "Parametric vs. Non-parametric Methods"
type: concept
tags: [parametric, non-parametric, model-complexity, kernels, taxonomy]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh6]
exam_relevance: medium
---

# Parametric vs. Non-parametric Methods

## Intuition
A useful way to classify learning methods is by **how the number of parameters
relates to the amount of data**.

## Definitions
- **Parametric.** A **fixed** number $d$ of parameters, chosen in advance and
  independent of the number of training points $n$. Example: **linear models**
  (weight vector $w\in\mathbb R^d$). Fast to store and predict; capacity is capped
  by $d$.
- **Non-parametric.** The number of parameters **grows with the data** (or is
  effectively infinite). Example: the [[support-vector-machine|SVM]] with a
  **Gaussian kernel** — the model is expressed through the training points
  themselves (via [[support-vectors]] / $w=\sum_i\beta_i\phi(x^i)$ with an
  infinite-dimensional $\phi$). More flexible; cost grows with $n$.

## Connection to kernels
The [[kernel-methods|kernel trick]] is what makes many non-parametric methods
practical: an infinite-dimensional feature map $\phi$ (e.g. the Gaussian kernel)
never has to be formed; the model is represented through the $n$ data points and
the Gram matrix $K$.

## Common exam questions
- *Parametric vs. non-parametric — define and give an example.* Parametric = fixed
  #params (linear model); non-parametric = #params grows with data (SVM with
  Gaussian kernel).
- *Is a kernel SVM parametric?* With a finite feature map yes; with the Gaussian
  kernel it is non-parametric (infinite-dimensional $\phi$).

## Related
- [[kernel-methods]]
- [[support-vector-machine]]
- [[model-selection]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh6]]
