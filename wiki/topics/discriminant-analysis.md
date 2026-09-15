---
title: "Discriminant Analysis (QDA & LDA)"
type: topic
tags: [qda, lda, generative, gaussian, covariance, decision-boundary, mle, discriminant-analysis]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh8]
exam_relevance: high
---

# Discriminant Analysis (QDA & LDA)

## Intuition
A **[[discriminative-vs-generative|generative]]** classifier: assume the feature
vectors of each class are drawn from a **Gaussian distribution**, fit one Gaussian
per class, then classify a new point by which class's Gaussian (weighted by its
prior) makes the point most likely. **QDA** allows each class its own covariance
(curved boundary); **LDA** shares one covariance (straight boundary).

## Model
For classes $c\in\{-1,+1\}$ assume
$$p(x\mid y=c)\sim\mathcal N(\mu_c,\Sigma_c),\qquad
p(x)=\frac{1}{\sqrt{(2\pi)^d|\Sigma|}}\exp\!\Big(-\tfrac12(x-\mu)^\top\Sigma^{-1}(x-\mu)\Big),$$
with $\mu$ the center and $\Sigma\succ 0$ the covariance matrix.

## Parameter estimation (MLE)
Given $n$ points of a class, maximize the Gaussian log-likelihood
$\arg\max_{\mu,\Sigma}\prod_i p(x^i\mid\mu,\Sigma)$. Setting derivatives to zero
(the log-likelihood is concave in $\mu$) gives the intuitive estimates:
$$\boxed{\ \mu=\frac1n\sum_i x^i,\qquad \Sigma=\frac1n\sum_i (x^i-\mu)(x^i-\mu)^\top.\ }$$
Do this **per class** → $\mu_c,\Sigma_c$. The class prior is
$p(y=c)=\dfrac{n_c}{N}$ (fraction of data in class $c$). This connects to
[[maximum-likelihood-estimation]].

## Classification & decision boundary
By Bayes' rule $p(y=c\mid x)\propto p(x\mid y=c)\,p(y=c)$, so predict
$$\hat y=\arg\max_c\ p(x\mid y=c)\,p(y=c).$$
Setting $p(y=-1\mid x)=p(y=+1\mid x)$ and taking logs, the Gaussian exponents give
a boundary of the form
$$x^\top A x + v^\top x + t = 0,$$
a **quadratic curve** in general → **QDA** (Quadratic Discriminant Analysis).

## LDA — the linear special case
**LDA** assumes a **shared covariance** $\Sigma=\Sigma_{-1}=\Sigma_{+1}$. Then the
quadratic term $x^\top A x$ cancels between the classes and the **decision boundary
becomes linear**. $\mu_{-1},\mu_{+1},\Sigma$ are estimated as before.

## Parameter counts (generative cost)
- **QDA:** $2\cdot\dfrac{d(d+1)}{2}+2d$ (a full covariance per class + means).
- **LDA:** $\dfrac{d(d+1)}{2}+2d$ (one shared covariance + means).
- **Discriminative** model (e.g. logistic regression): only $d+1$ parameters.

⇒ Generative models estimate **many more parameters** — the price for being able
to model $p(x\mid y)$ and **generate new data**.

## Strengths / weaknesses
- **+** Generative (can sample data), probabilistic, closed-form MLE fits, LDA is
  a strong simple linear baseline.
- **−** Assumes Gaussian class-conditionals; QDA's per-class covariances need lots
  of data ($O(d^2)$ params each) and can overfit in high dimensions.

## Common exam questions
- *QDA vs. LDA?* QDA: per-class covariance → quadratic boundary; LDA: shared
  covariance → linear boundary.
- *How are the Gaussian parameters estimated?* By MLE: $\mu=\frac1n\sum x^i$,
  $\Sigma=\frac1n\sum(x^i-\mu)(x^i-\mu)^\top$, per class.
- *Why do generative models need more parameters?* They model the full
  class-conditional $p(x\mid y)$ (covariances), not just the boundary.

## Related
- [[discriminative-vs-generative]]
- [[naive-bayes]]
- [[maximum-likelihood-estimation]]
- [[logistic-regression]]
- [[positive-semidefinite-matrix]]

## Sources
- [[wdh8]]
