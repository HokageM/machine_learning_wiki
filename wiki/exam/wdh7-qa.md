---
title: "Exam Q&A: Naive Bayes text, prior knowledge, vectorization (Ex 7)"
type: exam
tags: [exam, naive-bayes, text-classification, ngram, laplace-smoothing, tf-idf, one-hot]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh7]
exam_relevance: high
---

# Exam Q&A: Naive Bayes text, prior knowledge, vectorization (Ex 7)

Worked solutions to exercise set **Ex 7** from [[wdh7]]. Topic pages:
[[naive-bayes]], [[laplacian-smoothing]], [[decision-trees]].

## Ex 7.1 — Naive Bayes sentiment classification

**Problem.** From a small corpus of $5$ positive and $5$ negative reviews, build a
Naive Bayes sentiment classifier with **Laplace smoothing** and classify the review
*"nd great movie"*. Counts: vocabulary size $|V|=14$; positive class total
$N_{\text{pos}}=13$ words, negative $N_{\text{neg}}=14$ words.

**Priors.** Equal class counts ⇒
$$p(\text{pos})=p(\text{neg})=\tfrac{5}{10}=\tfrac12.$$

**Smoothed word likelihoods (unigram / bag-of-words).**
$$p(w\mid\text{pos})=\frac{\text{count}(w,\text{pos})+1}{N_{\text{pos}}+|V|}=\frac{\text{count}(w,\text{pos})+1}{13+14},\qquad
p(w\mid\text{neg})=\frac{\text{count}(w,\text{neg})+1}{14+14}.$$

**Score the review** $r=(\text{nd},\text{great},\text{movie})$ under the naive
independence assumption:
$$p(\text{pos}\mid r)\propto p(\text{pos})\!\!\prod_{w\in r}\!p(w\mid\text{pos})\approx 0.0006,\qquad
p(\text{neg}\mid r)\propto p(\text{neg})\!\!\prod_{w\in r}\!p(w\mid\text{neg})\approx 0.0004.$$
Since $0.0006>0.0004$:
$$\boxed{\ \hat y=\text{positive}.\ }$$

**Comment.** Intuitively the review is negative, but the **unigram** model ignores
word order/context, so it is fooled by the individually "positive-looking" word
*great*. This motivates $n$-grams.

### Bigram version
Use word **pairs** with sentence markers `#`. Counts: $25$ unique bigrams,
$18$ positive bigrams, $19$ negative bigrams; smoothing denominator uses the number
of distinct bigrams. The review's bigrams $\{\,\#\text{nd},\ \text{nd great},\ \text{great movie},\ \text{movie}\#\,\}$ score higher for the negative class:
$$\boxed{\ \hat y_{\text{bigram}}=\text{negative}.\ }$$
**Trade-off.** Bigrams capture local context (better here) but the feature space
explodes, data becomes sparse, and any unseen exact ordering has zero (pre-smoothing)
count — so higher $n$ needs much more data and overfits easily. See
[[laplacian-smoothing]].

## Ex 7.2 — Injecting prior / expert knowledge into a classifier

**Problem.** A domain expert knows a rule (e.g. in medicine: a particular
*combination* of conditions — rare in the data — strongly indicates a disease). How
do we get this into a learned classifier?

**Approaches.**
- **Feature engineering:** add a **binary indicator feature** ($1$ if the expert
  condition/combination holds, else $0$) so the model can key on it directly.
- **Bayesian priors:** encode the belief as a **prior** on parameters/class
  probabilities (e.g. a [[naive-bayes|Naive Bayes]] prior or a
  [[maximum-a-posteriori|MAP]] prior), nudging the model even with little data.
- **Decision trees:** hard-code a **manual split** (e.g. force the root to test the
  expert condition), then learn the rest.

**Challenges.** Faithfully **translating expert knowledge** into features/priors is
hard; the expert may be **biased or wrong**, so over-weighting the rule can cause
**overfitting to expert bias** and hurt generalization.
$$\boxed{\ \text{Options: engineered indicator feature, Bayesian/MAP prior, or a forced tree split.}\ }$$

## Ex 7.3 — Text vectorization with TF-IDF

**Problem.** Turn raw text into a numeric vector for a classifier.

**Idea.** **TF-IDF** (term frequency × inverse document frequency) weights each word
by how often it appears in a document (**TF**) but **down-weights words common
across all documents** (**IDF**), so the surviving high-weight terms are those that
are **maximally distinctive per category**.

**Example.** With feature words $[\text{blue},\text{bright},\text{shy},\text{sun}]$ a
document might vectorize to
$$\boxed{\ \phi(\text{doc})=[\,0.7,\ 0,\ 0.7,\ 0\,].\ }$$
Common, non-distinctive words get near-zero weight; rare, category-specific words
dominate the representation.

## Ex 7.4 — One-hot encoding

**Problem.** Represent a **categorical** feature with no numeric ordering (e.g.
fruit/vegetable type) for a model that expects numbers.

**Why not integer labels?** Encoding Apple$=1$, Cluck$=2$, Broccoli$=3$ falsely
implies an **order/magnitude** (Broccoli $>$ Apple), which most models would misuse.

**One-hot encoding** gives each category its own indicator dimension:
$$\boxed{\ \text{Apple}\!\to\![1,0,0],\quad \text{Cluck}\!\to\![0,1,0],\quad \text{Broccoli}\!\to\![0,0,1].\ }$$
No spurious ordering; the cost is one extra dimension per category (high
cardinality ⇒ many sparse columns).

## Related
- [[naive-bayes]]
- [[laplacian-smoothing]]
- [[decision-trees]]
- [[maximum-a-posteriori]]
- [[feature-scaling]]

## Sources
- [[wdh7]]
