---
title: Maximum Likelihood Estimation (MLE)
type: topic
tags: [probability, mle, likelihood, estimation, empirical-risk]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: high
---

# Maximum Likelihood Estimation (MLE)

> Pick the parameter that makes the observed data most likely.

## Intuition
**Maximum likelihood principle.** Suppose a coin shows heads with probability
$p(\text{heads}) = \theta$ and tails with $p(\text{tails}) = 1-\theta$. We throw
it 10 times and see 3 heads, 7 tails. *What is most likely the parameter
$\theta$?* MLE answers: the $\theta$ under which our observation is most probable.

## Formal definition / math
**Assumption:** all throws are independent and from the same coin → the data
points $y^1, \dots, y^n$ are **independent and identically distributed (iid)**.
Then the probability of any outcome factorises:
$$p(y^1, \dots, y^n \mid \theta) = \prod_i p(y^i \mid \theta).$$
For the coin, $p(\text{3 heads}, \text{7 tails} \mid \theta) = \theta^3 (1-\theta)^7$.

**Maximum Likelihood Estimator (MLE):** find the parameter that makes the
observation most likely:
$$\theta^* = \arg\max_\theta \prod_i p(y^i\mid\theta)
  = \arg\max_\theta\, \theta^3(1-\theta)^7.$$

**Log-likelihood trick.** $\log$ is monotone, so it does not change the argmax but
turns the product into a sum:
$$\theta^* = \arg\max_\theta \log p(\theta)
  = \arg\max_\theta\; 3\log\theta + 7\log(1-\theta).$$

## Algorithm / procedure (coin example)
Differentiate the log-likelihood and set to zero:
$$\frac{d}{d\theta}\big(3\log\theta + 7\log(1-\theta)\big)
  = \frac{3}{\theta} - \frac{7}{1-\theta} \overset{!}{=} 0
  \;\Longrightarrow\; 3(1-\theta) - 7\theta = 0
  \;\Longrightarrow\; \theta^* = \tfrac{3}{10} = 0.3.$$
A mathematically sound way to capture the best parameter that matches our
intuition ($0.3$).

**Caveat (overfitting the data):** if heads $=0$, tails $=2$, MLE gives
$\theta^* = 0$ — it takes the data at face value with no prior. This motivates
[[maximum-a-posteriori|MAP]].

## Link to machine learning
For regression with **Gaussian noise** $y^i = x^{i\top}w + \varepsilon$,
$\varepsilon \sim N(0,\sigma^2)$, maximising the likelihood
$$\arg\max_w \prod_i \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\Big(-\tfrac12\big(\tfrac{y^i - x^{i\top}w}{\sigma}\big)^2\Big)
  = \arg\min_w \sum_i (y^i - x^{i\top}w)^2$$
is exactly **[[risk-minimization|empirical risk minimization]] with the squared
loss** ([[least-squares-regression]]). So **MLE ≡ ERM**, and the **noise
distribution corresponds to the loss function** (Gaussian → L2, Laplace → L1) —
see [[probabilistic-view-of-regression]].

## Assumptions & when to use
- Data iid from a parametric model; no prior information about the parameter.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Principled, mathematically grounded parameter estimate.
- **+** Reduces to familiar ERM losses for standard noise models.
- **−** Can be "too strict" / overfit with little data (no prior) → use MAP.

## Worked examples
- Coin: 3 heads / 7 tails → $\theta^* = 0.3$.
- **Ex 4:** length measurement with $\varepsilon \sim N(0,1)$ → $\ell^* =$ mean;
  with $\varepsilon \sim \text{Laplace}(0,1)$ → $\ell^* =$ median. See
  [[mle-map-qa]].

## Common exam questions
- *State the MLE and the log-likelihood trick.* $\theta^* = \arg\max_\theta \prod_i p(y^i\mid\theta)$; take $\log$ (monotone) → sum.
- *To which learning principle does MLE correspond?* Empirical risk minimization.
- *Coin 3H/7T MLE?* $\theta^* = 3/10$.

## Related
- [[maximum-a-posteriori]]
- [[probabilistic-view-of-regression]]
- [[risk-minimization]]
- [[least-squares-regression]]
- [[robust-regression]]
- [[mle-map-qa]]

## Sources
- [[wdh4]]
