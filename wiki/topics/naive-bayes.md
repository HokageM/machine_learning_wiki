---
title: "Naive Bayes"
type: topic
tags: [naive-bayes, classification, generative, probabilistic, conditional-independence, text-classification]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: high
---

# Naive Bayes

## Intuition
A **generative, probabilistic classifier**: model how likely each class is to
have generated the observed features, then pick the most likely class. The
"**naive**" part is a strong simplifying assumption — that all features are
**conditionally independent given the class**. This is rarely true, yet Naive
Bayes works remarkably well, especially for **text classification**
(spam/sentiment) where features are word counts.

## Formal definition
By **Bayes' rule**, for class $y$ and feature vector $x=(x_1,\dots,x_d)$,
$$p(y\mid x)=\frac{p(y)\,p(x\mid y)}{p(x)}\propto p(y)\,p(x\mid y).$$
The **naive conditional-independence assumption** factorizes the likelihood:
$$p(x\mid y)=\prod_{j=1}^d p(x_j\mid y).$$
Hence the classifier predicts
$$\boxed{\ \hat y=\arg\max_{y}\ p(y)\prod_{j=1}^d p(x_j\mid y).\ }$$
$p(y)$ is the **class prior** (fraction of training examples in class $y$); the
$p(x_j\mid y)$ are the **class-conditional** feature distributions.

## Algorithm / procedure
1. Estimate priors $p(y)=\dfrac{\#\{i:y^i=y\}}{n}$.
2. Estimate class-conditionals $p(x_j\mid y)$ from training data (counts for
   categorical/text features; a fitted Gaussian for continuous features →
   "Gaussian Naive Bayes").
3. Predict via the $\arg\max$ above. In practice sum **log-probabilities**
   $\log p(y)+\sum_j\log p(x_j\mid y)$ to avoid numerical underflow.

## Laplacian smoothing
A single unseen feature value makes $p(x_j\mid y)=0$ and zeroes the whole product.
**[[laplacian-smoothing|Laplace / add-$\alpha$ smoothing]]** fixes this. For a
word $w$ in the bag-of-words (unigram) model with vocabulary $V$:
$$p(w\mid y)=\frac{\text{count}(w,y)+\alpha}{N_y+\alpha\,|V|},\qquad \alpha>0\ (\alpha=1\ \text{is Laplace}).$$

## Assumptions / when to use
- Features **conditionally independent given the class** (the "naive" assumption).
- Excellent, fast baseline for **text** (sentiment, spam), high-dimensional sparse
  count features; needs little data and trains in one pass.
- Because it ignores feature interactions, a **unigram** bag-of-words model loses
  word order/context (see Ex 7.1); **bigrams** recover some context at the cost of
  sparsity and more data. See [[wdh7-qa]].

## Strengths / weaknesses
- **+** Fast, simple, scalable, works with little data, naturally multiclass,
  probabilistic outputs.
- **−** Independence assumption is usually false → miscalibrated probabilities;
  correlated features double-count evidence; needs smoothing for unseen values.

## Connection
Naive Bayes is a **generative** model estimated by (smoothed) counts — a discrete
cousin of [[maximum-likelihood-estimation|MLE]] with a
[[probabilistic-view-of-regression|probabilistic viewpoint]]. Contrast with the
**discriminative** [[logistic-regression]], which models $p(y\mid x)$ directly.

## Common exam questions
- *State the Naive Bayes prediction rule and the assumption it relies on.*
  $\hat y=\arg\max_y p(y)\prod_j p(x_j\mid y)$; features conditionally independent
  given $y$.
- *Why do we need Laplace smoothing?* To avoid zero probabilities from unseen
  feature/word values wiping out the product.
- *Generative vs. discriminative?* NB models $p(x\mid y)p(y)$ (generative);
  logistic regression models $p(y\mid x)$ (discriminative).

## Related
- [[laplacian-smoothing]]
- [[logistic-regression]]
- [[maximum-likelihood-estimation]]
- [[binary-classification]]
- [[multiclass-classification]]
- [[wdh7-qa]]

## Sources
- [[wdh7]]
