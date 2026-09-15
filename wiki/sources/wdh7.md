---
title: "Source: Machine Learning Wdh 7"
type: source
tags: [revision, knn, naive-bayes, decision-trees, ensemble, bagging, random-forest, text-classification]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh7.pdf
---

# Source: Machine Learning Wdh 7

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus one exercise set ("Ex 7"). 13 pages, scanned.

## What it is
Revision sheet 7: a tour of **classical non-linear / non-parametric classifiers**
and **tree ensembles**. It covers **k-nearest neighbors** (classification &
regression, lazy/instance-based), **Naive Bayes** (Bayes' rule + conditional
independence + Laplace smoothing), **decision trees** (recursive partitioning with
Gini/entropy/variance impurity), and **ensemble learning** — **bootstrapping**,
**bagging**, and **random forests**. The exercise set applies Naive Bayes to text
sentiment (unigram vs. bigram), incorporating prior/expert knowledge into
classifiers, text vectorization (TF-IDF), and one-hot encoding.

## Topics covered
- [[k-nearest-neighbors]] — vote/average over the $k$ closest points; non-parametric, lazy.
- [[naive-bayes]] — $\arg\max_y p(y)\prod_j p(x_j\mid y)$; conditional independence.
- [[laplacian-smoothing]] — add-$\alpha$ smoothing to avoid zero probabilities.
- [[decision-trees]] — recursive splits; Gini/entropy (classification), variance (regression).
- [[ensemble-learning]] — bootstrapping and bagging (variance reduction).
- [[random-forest]] — bagged trees + random feature subsets per split.

## Key formulas / definitions
- **KNN classification:** $\hat y=\arg\max_c\sum_{i\in N_k(x)}\mathbb 1[y^i=c]$;
  **regression:** $\hat y=\frac1k\sum_{i\in N_k(x)} y^i$.
- **Naive Bayes:** $\hat y=\arg\max_y p(y)\prod_j p(x_j\mid y)$.
- **Laplace smoothing:** $p(w\mid y)=\dfrac{\text{count}(w,y)+1}{N_y+|V|}$.
- **Impurity:** Gini $1-\sum_c p_c^2$; entropy $-\sum_c p_c\log_2 p_c$;
  regression variance/SSE $\sum_i(y^i-\bar y)^2$.
- **Bootstrap:** sample $n$ points with replacement ($\approx63\%$ unique).
- **Bagging:** average/vote over models trained on bootstrap samples (↓ variance).
- **Random forest:** bagging + random feature subset ($m\approx\sqrt d$) per split.

## Exercises included (Ex 7)
See [[wdh7-qa]] for full worked solutions.
1. **Ex 7.1** — Naive Bayes text sentiment: unigram model with Laplace smoothing;
   classify a review; then a **bigram** version; discuss context loss & sparsity.
2. **Ex 7.2** — Incorporating **prior/expert knowledge** into a classifier (feature
   engineering, Bayesian priors, manual tree splits) and its challenges.
3. **Ex 7.3** — **Text vectorization** with **TF-IDF** (distinctive words per class).
4. **Ex 7.4** — **One-hot encoding** of a categorical feature.

## Open questions
- Trees/forests: exact stopping/pruning rules and OOB error only sketched.
- Distance metrics beyond Euclidean for KNN not explored here.
