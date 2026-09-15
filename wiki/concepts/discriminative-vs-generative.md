---
title: "Discriminative vs. Generative Models"
type: concept
tags: [discriminative, generative, probabilistic, decision-boundary, data-generation, taxonomy]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh8]
exam_relevance: high
---

# Discriminative vs. Generative Models

## Intuition
Two ways a probabilistic classifier can be built, depending on **which
distribution it models**.

## Definitions
- **Discriminative.** Model the conditional $p(y\mid x)$ directly — only the
  **decision / class boundary**. Different underlying data distributions can give
  rise to the *same* boundary, so discriminative models don't care how $x$ is
  distributed. Examples: [[logistic-regression]], [[support-vector-machine]].
- **Generative.** Model the **joint** $p(x,y)=p(x\mid y)\,p(y)$ — how the data
  itself is distributed per class. From this you can classify via Bayes' rule
  **and generate new data points** by sampling $p(x,y)$. Examples:
  [[naive-bayes]], [[discriminant-analysis|QDA/LDA]].

## Classifying with a generative model
By Bayes' rule,
$$p(y=c\mid x)=\frac{p(x\mid y=c)\,p(y=c)}{p(x)}\propto p(x\mid y=c)\,p(y=c),$$
so predict $\hat y=\arg\max_c p(x\mid y=c)\,p(y=c)$.

## Trade-offs
- **Generative +**: can synthesize new data; models the full distribution; often
  works with less data if the model is right.
- **Generative −**: **many more parameters** to estimate (must model $p(x\mid y)$),
  and wrong distributional assumptions hurt.
- **Discriminative +**: fewer parameters, usually more accurate at the boundary
  when data is plentiful.

## Common exam questions
- *Discriminative vs. generative — define with examples.* Discriminative models
  $p(y\mid x)$ (logistic regression, SVM); generative models $p(x,y)$ (Naive
  Bayes, LDA/QDA) and can generate data.
- *Why can generative models generate data?* They model $p(x\mid y)$, so you can
  sample new $x$ from a class.

## Related
- [[discriminant-analysis]]
- [[naive-bayes]]
- [[logistic-regression]]
- [[probabilistic-view-of-regression]]

## Sources
- [[wdh8]]
