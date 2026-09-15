---
title: "Laplacian (Add-α) Smoothing"
type: concept
tags: [smoothing, laplace, add-one, naive-bayes, probability-estimation, zero-counts]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: medium
---

# Laplacian (Add-α) Smoothing

## Intuition
When we estimate probabilities from **counts**, any event never seen in training
gets probability $0$. In [[naive-bayes|Naive Bayes]] a single zero factor zeroes
the entire product $p(y)\prod_j p(x_j\mid y)$ — one unseen word makes a whole
document impossible under that class. **Laplacian smoothing** avoids this by
pretending we saw every possible outcome a few extra times.

## Definition
For a categorical variable with $K$ possible outcomes, counts $\text{count}(v)$ and
total $N=\sum_v \text{count}(v)$, the add-$\alpha$ estimate is
$$\hat p(v)=\frac{\text{count}(v)+\alpha}{N+\alpha K},\qquad \alpha>0.$$
- $\alpha=1$ is classic **Laplace ("add-one") smoothing**.
- $0<\alpha<1$ is **Lidstone** smoothing.

The $+\alpha K$ in the denominator keeps the estimates a valid distribution
($\sum_v \hat p(v)=1$).

## In Naive Bayes / text
With vocabulary $V$, word $w$, and class $y$:
$$p(w\mid y)=\frac{\text{count}(w,y)+\alpha}{N_y+\alpha\,|V|},$$
where $N_y$ is the total word count in class $y$. Every word — including those
absent from class $y$'s training text — now has nonzero probability.

## Interpretation
Smoothing is equivalent to a **[[maximum-a-posteriori|MAP]]** estimate with a
symmetric **Dirichlet prior** (a $\text{Beta}(\alpha{+}1,\alpha{+}1)$ prior in the
two-outcome case): it pulls estimates toward the uniform distribution. Larger
$\alpha$ = stronger regularization toward uniform.

## Common exam questions
- *Why add-one smoothing?* To eliminate zero probabilities from unseen
  words/feature values that would otherwise nullify the Naive Bayes product.
- *Write the smoothed conditional.*
  $p(w\mid y)=\dfrac{\text{count}(w,y)+1}{N_y+|V|}$.
- *What is the Bayesian interpretation?* MAP estimate under a Dirichlet/Beta prior.

## Related
- [[naive-bayes]]
- [[maximum-a-posteriori]]
- [[regularization]]
- [[wdh7-qa]]

## Sources
- [[wdh7]]
