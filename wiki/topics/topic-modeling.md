---
title: "Topic Modeling"
type: topic
tags: [unsupervised-learning, topic-modeling, nmf, tf-idf, matrix-factorization, nlp, document-term-matrix, kl-divergence]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh11]
exam_relevance: medium
---

# Topic Modeling

## Intuition
Given a set of $m$ **documents** $D$ containing $n$ **words/terms** $T$, we want
to **assign topics to documents** (and to words). Topic modeling is a direct
application of **[[matrix-factorization|matrix factorization]]** to a
document–term matrix.

## Setup: document–term matrix
Count the words in each document (**bag of words**) to form a **document–term
matrix** $W$, where $w_{ij}$ = how often term $j$ appears in document $i$.
- Let $U\in\mathbb{R}^{m\times q}$ be feature vectors for the **documents** and
  $V\in\mathbb{R}^{n\times q}$ feature vectors for the **terms** ($q$ = number of
  topics).
- Feature vectors should correspond to the **amount of each topic**.

## NMF objective
Since the amount of a topic **cannot be negative**, we solve a **non-negative
matrix factorization**:
$$\min_{U\in\mathbb{R}^{m\times q},\,V\in\mathbb{R}^{n\times q}}
\lVert W-UV^\top\rVert_{\text{Fro}}^2\quad\text{s.t. } U,V\ge0.$$
Any optimizer that handles **bound constraints** works — e.g. **projected
gradient descent**, or **block-coordinate descent** solving non-negative
least-squares subproblems. NP-hard, but effective in practice.

Alternatively, minimize the **Kullback–Leibler divergence** instead of the
squared norm:
$$\min_{U,V\ge0}\ \mathrm{KL}(W\,\Vert\,UV^\top),\qquad
\mathrm{KL}(p\Vert q)=\sum_i p_i\log\tfrac{p_i}{q_i}-p_i+q_i,$$
a measure comparing two probability distributions.

## TF-IDF weighting
Frequent words ("and", "or") appear in almost every document while others appear
almost never, so raw counts are usually **transformed** before factorization —
very frequent and very rare words are discarded/down-weighted. **TF-IDF**:
- **Raw count:** $w_{ij}$ = how often word $j$ appears in document $i$.
- **Term frequency:** $\text{TF}=\dfrac{w_{ij}}{\text{length of document }i}$.
- **Inverse document frequency:**
  $\text{IDF}=\log\dfrac{m}{\#\text{documents containing word }j}$, or **smoothed**
  $\text{IDF}=\log\dfrac{m}{1+\#\text{documents containing word }j}$.
- **TF-IDF score:** $\text{TF-IDF}=\text{TF}\cdot\text{IDF}$.

Store the TF-IDF values in $W$, then perform NMF (or the KL variant).

## Results
- Similar words get **similar feature vectors**; you can then assign **topics to
  words** and **topics to documents**.
- Captures **synonyms** (e.g. *bank $\$$ / bank* senses) and even analogy-style
  structure (*queen + man − woman ≈ king*), like word embeddings.

## Strengths / weaknesses
- **+** Very powerful, extracts a lot of information from a corpus, easy and fast
  to compute, needs little data (**MF summary** for term–document matrices).
- **–** Bag-of-words ignores word order; requires choosing the number of topics
  $q$; non-convex NMF (local minima); raw counts need TF-IDF preprocessing.

## Common exam questions
- **What is the document–term matrix?** *($w_{ij}$ = count of term $j$ in document
  $i$; bag of words.)*
- **Why NMF (non-negativity) for topics?** *(A topic amount can't be negative;
  gives interpretable, parts-based factors.)*
- **Define TF, IDF, TF-IDF.** *(TF = count / doc length; IDF = $\log(m/\#\text{docs
  with word})$; TF-IDF = TF · IDF.)*
- **Why use TF-IDF instead of raw counts?** *(Down-weight ubiquitous words,
  discard very rare ones.)*
- **KL-divergence alternative?** *(Minimize $\mathrm{KL}(W\Vert UV^\top)$ under
  $U,V\ge0$ instead of Frobenius error.)*

## Related
- [[matrix-factorization]]
- [[k-means]]
- [[principal-component-analysis]]
- [[naive-bayes]]

## Sources
- [[wdh11]]
