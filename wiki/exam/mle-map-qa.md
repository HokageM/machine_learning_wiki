---
title: "Exam Q&A: MLE with Gaussian vs. Laplace noise (Ex 4)"
type: exam
tags: [exam, mle, gaussian, laplace, robust, median, mean]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh4]
exam_relevance: high
---

# Exam Q&A: MLE with Gaussian vs. Laplace noise (Ex 4)

Worked solutions to exercise set **Ex 4** from [[wdh4]]. Topic pages:
[[maximum-likelihood-estimation]], [[maximum-a-posteriori]],
[[robust-regression]], [[probabilistic-view-of-regression]].

**Setup.** We measure a correct (unknown) length $\ell^*$; the measured lengths
are $\ell^1, \dots, \ell^n$ with
$$\ell^i = \ell^* + \varepsilon \quad (\varepsilon = \text{noise}),$$
and the $\ell^i$ are iid.

## Ex 4.1 — Gaussian noise $\varepsilon \sim N(0,1)$
Then $\ell \sim N(\ell^*, 1)$, so
$p(\ell^i\mid\ell^*) = \tfrac{1}{\sqrt{2\pi}}\exp\!\big(-\tfrac12(\ell^i-\ell^*)^2\big)$.
Maximise the (log-)likelihood over $\ell^*$:
$$\arg\max_{\ell^*}\prod_i p(\ell^i\mid\ell^*)
  = \arg\max_{\ell^*}\sum_i \Big(\!-\tfrac12(\ell^i-\ell^*)^2\Big)
  = \arg\min_{\ell^*}\sum_i (\ell^i-\ell^*)^2.$$
Set the derivative to zero:
$$\frac{d}{d\ell^*}\sum_i (\ell^i-\ell^*)^2
  = \sum_i 2(\ell^i-\ell^*)(-1) \overset{!}{=} 0
  \;\Longrightarrow\; \sum_i(\ell^*-\ell^i)=0
  \;\Longrightarrow\; n\,\ell^* = \sum_i \ell^i.$$
$$\boxed{\;\ell^* = \frac{1}{n}\sum_{i=1}^{n}\ell^i \quad(\text{the mean}).\;}$$
Gaussian noise → squared loss → the MLE is the **mean**.

## Ex 4.2 — Laplace noise $\varepsilon \sim \text{Laplace}(0,1)$
The Laplace density is $\text{Laplace}(\mu,b) = \tfrac{1}{2b}\exp\!\big(-\tfrac{|x-\mu|}{b}\big)$;
here $\mu=0,\,b=1$, so $\ell\sim\text{Laplace}(\ell^*,1)$ and
$p(\ell^i\mid\ell^*) = \tfrac12\exp(-|\ell^i-\ell^*|)$.
Maximise the log-likelihood:
$$\arg\max_{\ell^*}\sum_i \big(-|\ell^i-\ell^*|\big)
  = \arg\min_{\ell^*}\sum_i |\ell^i-\ell^*|.$$
Minimising the sum of **absolute** deviations is solved by the **median**:
$$\boxed{\;\ell^* = \text{Median}(\ell),\quad
  \text{Median}(\ell)=\begin{cases}\ell_{[\frac{n+1}{2}]}, & n\text{ odd}\\[2pt]
  \tfrac12\big(\ell_{[\frac n2]}+\ell_{[\frac n2+1]}\big), & n\text{ even},\end{cases}\;}$$
where $\ell$ is sorted, $\ell_1 \le \dots \le \ell_n$. Laplace noise → absolute
(L1) loss → the MLE is the **median**.

## Ex 4.3 — Which estimator is more robust against outliers?
The **Laplacian** (median) estimator is more robust, **because we do not square
the error** — a single large outlier changes the sum of absolute deviations only
linearly, whereas the squared loss (mean) is dominated by it. This is exactly the
motivation for [[robust-regression|robust regression]].

## Ex 4.4 — Solve with scikit-learn
Use cross-validated [[elastic-net|elastic net]]:
```python
from sklearn.linear_model import ElasticNetCV
model = ElasticNetCV(alphas=alphas, l1_ratio=l1_ratios).fit(X, y)
```
`ElasticNetCV` cross-validates over the regularization strength (`alphas`, i.e.
$\lambda$) and the L1/L2 mix (`l1_ratio`, i.e. $\alpha$).

## Related
- [[maximum-likelihood-estimation]]
- [[robust-regression]]
- [[probabilistic-view-of-regression]]
- [[elastic-net]]

## Sources
- [[wdh4]]
