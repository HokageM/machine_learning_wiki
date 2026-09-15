---
title: "Exam Q&A: Smooth-max & training a classifier (Ex 5)"
type: exam
tags: [exam, smooth-max, log-sum-exp, svm, logistic-regression, cross-validation]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh5]
exam_relevance: high
---

# Exam Q&A: Smooth-max & training a classifier (Ex 5)

Worked solutions to exercise set **Ex 5** from [[wdh5]]. Topic pages:
[[smooth-max]], [[logistic-regression]], [[support-vector-machine]],
[[hinge-loss]], [[cross-validation]].

## Ex 5.1 — The smooth-max softens the maximum

**Problem.** For two smooth functions $f_1(x),f_2(x)$, the pointwise maximum
$f(x)=\max(f_1(x),f_2(x))$ might not be smooth (e.g. $|x|=\max(-x,x)$ is not
smooth at $x=0$). The **smooth-max** softens it:
$$\operatorname{smoothmax}(f_1,f_2)=\frac1\mu\log\!\big(\exp(\mu f_1)+\exp(\mu f_2)\big),\qquad \mu>0,$$
where $\mu$ controls how much the $\max$ is softened. Prove the two-sided bound.

**Claim.**
$$\underbrace{\max(a,b)}_{A}\ \le\ \operatorname{smoothmax}(a,b)\ \le\ \underbrace{\max(a,b)+\tfrac1\mu\log 2}_{B}.$$

**Part A (lower bound).** $\exp$ is increasing, and by the triangle-type
inequality $\exp(\mu\max(a,b))\le\exp(\mu a)+\exp(\mu b)$. Then
$$\exp(\mu\max(a,b)) \le \exp(\mu a)+\exp(\mu b)
  \;\overset{\log}{\Longrightarrow}\;
  \mu\max(a,b)\le \log\!\big(\exp(\mu a)+\exp(\mu b)\big),$$
and dividing by $\mu>0$,
$$\boxed{\ \max(a,b)\ \le\ \tfrac1\mu\log\!\big(\exp(\mu a)+\exp(\mu b)\big).\ }$$

**Part B (upper bound).** Each term is at most $\exp(\mu\max(a,b))$, so
$\exp(\mu a)+\exp(\mu b)\le 2\exp(\mu\max(a,b))$. Hence
$$\tfrac1\mu\log\!\big(\exp(\mu a)+\exp(\mu b)\big)
  \le \tfrac1\mu\log\!\big(2\,\exp(\mu\max(a,b))\big)
  = \tfrac1\mu\log 2 + \max(a,b).$$
$$\boxed{\ \operatorname{smoothmax}(a,b)\ \le\ \max(a,b)+\tfrac1\mu\log 2.\ }$$
Together, the smooth-max is always within $\tfrac1\mu\log 2$ of the true maximum,
and $\to\max$ as $\mu\to\infty$.

**Relation: logistic regression → SVM.**
- [[logistic-regression]] is a **smooth approximation of a step function**
  (differentiable).
- [[support-vector-machine]] uses the **$\max$** function in its optimization
  (to maximize the margin / the [[hinge-loss|hinge loss]] $\max(0,1-t)$) — **not**
  differentiable.
- The smooth-max takes the idea of *softening a function with the $\log$* and
  applies it to the $\max$ function. **Using the smooth-max with the SVM yields a
  differentiable loss function** — bridging the two classifiers.

## Ex 5.2 — Train a classifier (logistic regression)

**Problem.** Train a classifier using logistic regression.

**Procedure.**
1. Use **k-fold [[cross-validation]]** over the **regularization path** (a range
   of $\lambda$ values) to estimate the validation error for each regularization
   strength and pick the best $\lambda$ (see [[model-selection]]).
2. **Retrain on the whole set** using the selected $\lambda$ to get the final
   classifier.

This is the standard [[model-selection|select-then-refit]] recipe applied to the
[[logistic-regression]] objective
$\min_{w,b}\sum_i \log(1+\exp(-y^i(x^{i\top}w+b))) + \tfrac{\lambda}{2}\lVert w\rVert_2^2$.

```python
from sklearn.linear_model import LogisticRegressionCV
# Cs = inverse regularization strengths (1/lambda), cv = k folds
model = LogisticRegressionCV(Cs=Cs, cv=k).fit(X, y)  # CV picks C, refits on all data
```

## Related
- [[smooth-max]]
- [[logistic-regression]]
- [[support-vector-machine]]
- [[hinge-loss]]
- [[cross-validation]]
- [[model-selection]]

## Sources
- [[wdh5]]
