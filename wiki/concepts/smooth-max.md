---
title: "Smooth-Max (Log-Sum-Exp)"
type: concept
tags: [smooth-max, log-sum-exp, softmax, max, smoothing, svm, logistic-regression]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5]
exam_relevance: medium
---

# Smooth-Max (Log-Sum-Exp)

## Motivation
Given two smooth functions $f_1(x)$ and $f_2(x)$, their pointwise maximum
$f(x)=\max(f_1(x),f_2(x))$ need **not** be smooth — e.g. $|x|=\max(-x,x)$ is not
differentiable at $x=0$. The **smooth-max** replaces $\max$ by a differentiable
approximation:
$$\operatorname{smoothmax}(f_1,f_2)=\frac{1}{\mu}\log\!\big(\exp(\mu f_1)+\exp(\mu f_2)\big),\qquad \mu>0,$$
where $\mu$ controls **how much** the $\max$ is softened (larger $\mu$ ⇒ closer
to the true $\max$). This is the *log-sum-exp* trick.

## Two-sided bound
$$\max(a,b)\ \le\ \operatorname{smoothmax}(a,b)\ \le\ \max(a,b)+\tfrac1\mu\log 2.$$
- **Lower bound (A):** $\exp$ is increasing and, by the triangle-type inequality,
  $\exp(\mu\max(a,b))\le \exp(\mu a)+\exp(\mu b)$. Taking $\log$ and dividing by
  $\mu$ gives $\max(a,b)\le \tfrac1\mu\log(\exp(\mu a)+\exp(\mu b))$.
- **Upper bound (B):** $\exp(\mu a)+\exp(\mu b)\le 2\exp(\mu\max(a,b))$, so
  $\tfrac1\mu\log(\cdots)\le \tfrac1\mu\log\!\big(2\exp(\mu\max(a,b))\big)
   = \tfrac1\mu\log 2 + \max(a,b)$.

So the smooth-max is always within $\tfrac1\mu\log 2$ of the true maximum.

## Why it matters here
It links the two classifiers of [[wdh5]]:
- [[logistic-regression]] is a **smooth approximation of a step function**
  (differentiable).
- [[support-vector-machine]] uses the **$\max$** in its objective (the
  [[hinge-loss|hinge loss]] $\max(0,1-t)$) — **not** differentiable.
- Applying the smooth-max idea (softening a function with the $\log$) to the
  $\max$ in the SVM objective yields a **differentiable** loss.

## Related
- [[hinge-loss]]
- [[logistic-regression]]
- [[support-vector-machine]]
- [[svm-logreg-qa]]

## Sources
- [[wdh5]]
