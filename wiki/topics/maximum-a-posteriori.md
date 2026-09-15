---
title: Maximum A Posteriori (MAP)
type: topic
tags: [probability, map, bayes, prior, regularized-risk]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: high
---

# Maximum A Posteriori (MAP)

> Find the most probable parameter *given the data and a prior*. MLE plus prior
> knowledge — the probabilistic counterpart of regularization.

## Intuition
The [[maximum-likelihood-estimation|maximum likelihood]] principle can be **too
strict** with respect to the observations (it trusts the data completely). If we
have **prior knowledge** about the parameter, we should use it. Instead of
maximising $p(\text{observation}\mid\theta)$ we maximise
$p(\theta\mid\text{observation})$: *"find the most probable parameter, given our
observations."* This is **maximum a posteriori (MAP)** estimation, treating
$\theta$ as a random variable.

## Formal definition / math
**Bayes' law** (follows from $p(A\mid B) = \tfrac{p(A,B)}{p(B)}$):
$$p(A\mid B) = \frac{p(B\mid A)\,p(A)}{p(B)}
  \;\Longrightarrow\;
  p(\theta\mid \text{obs}) = \frac{p(\text{obs}\mid\theta)\,p(\theta)}{p(\text{obs})}.$$
Since the evidence $p(\text{obs})$ does not depend on $\theta$:
$$\theta^* = \arg\max_\theta p(\theta\mid\text{obs})
  = \arg\max_\theta\; p(\text{obs}\mid\theta)\,p(\theta).$$
- $p(\text{obs}\mid\theta)$ = the **likelihood** (as in MLE).
- $p(\theta)$ = the **prior**: prior knowledge about the distribution of $\theta$,
  a.k.a. our [[inductive-bias|inductive bias]]. E.g. $\theta \sim \text{Beta}(\alpha,\beta)$.

## Algorithm / procedure (coin with Beta prior)
For $\theta \sim \text{Beta}(\alpha,\beta)$ the density is
$\tfrac{1}{B(\alpha,\beta)}\theta^{\alpha-1}(1-\theta)^{\beta-1}$ (the scaling
factor $B(\alpha,\beta)$ depends on $\alpha,\beta$). Maximise
$$\theta^{\#\text{heads}}(1-\theta)^{\#\text{tails}}\cdot
  \frac{1}{B(\alpha,\beta)}\theta^{\alpha-1}(1-\theta)^{\beta-1}
  = \frac{1}{B(\alpha,\beta)}\,\theta^{\#\text{heads}+\alpha-1}(1-\theta)^{\#\text{tails}+\beta-1}.$$
The prior acts like extra "pseudo-observations", pulling $\theta^*$ away from the
raw data estimate.

## Link to machine learning
For regression with a **Gaussian prior** on the weights $w \sim N(0,\tau^2 I)$,
MAP gives
$$\arg\max_w \Big[\prod_i \tfrac{1}{\sqrt{2\pi\sigma^2}}\exp\!\big(-\tfrac12(\tfrac{y^i-x^{i\top}w}{\sigma})^2\big)\Big]\cdot
  \tfrac{1}{(2\pi\tau^2)^{d/2}}\exp\!\big(-\tfrac{1}{2\tau^2}\lVert w\rVert_2^2\big)
  = \arg\min_w \sum_i (y^i - x^{i\top}w)^2 + \lambda\lVert w\rVert_2^2,$$
i.e. **[[regularization|regularized]] least squares** (ridge / RRM), with
$\lambda = \tfrac{\sigma^2}{\tau^2}$ (up to constants). So **MAP ≡
[[risk-minimization|regularized risk minimization]]**, and the **prior
corresponds to the regularizer** — see [[probabilistic-view-of-regression]].

## Assumptions & when to use
- You have (or want to impose) prior knowledge about the parameters; useful with
  little data, where pure MLE overfits.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Incorporates prior knowledge / inductive bias; regularises the estimate.
- **+** Reduces to regularized ERM for standard priors.
- **−** Requires choosing a prior; result depends on it.

## Worked examples
- Coin with a Beta prior nudges $\theta^*$ toward $\tfrac{\alpha-1}{\alpha+\beta-2}$
  rather than the raw frequency.
- Gaussian prior on $w$ → ridge regression.

## Common exam questions
- *Write Bayes' law and the MAP objective.*
  $p(\theta\mid\text{obs}) \propto p(\text{obs}\mid\theta)p(\theta)$;
  $\theta^* = \arg\max_\theta p(\text{obs}\mid\theta)p(\theta)$.
- *To which learning principle does MAP correspond?* Regularized risk
  minimization (the prior ↔ the regularizer).

## Related
- [[maximum-likelihood-estimation]]
- [[probabilistic-view-of-regression]]
- [[risk-minimization]]
- [[regularization]]
- [[inductive-bias]]
- [[mle-map-qa]]

## Sources
- [[wdh4]]
