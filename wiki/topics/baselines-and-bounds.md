---
title: "Baselines, Bounds & Significance Testing"
type: topic
tags: [baselines, upper-bounds, significance-testing, permutation-test, p-value, evaluation, system-comparison]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh8]
exam_relevance: medium
---

# Baselines, Bounds & Significance Testing

## Intuition
A score in isolation is meaningless — *what does $F_1=0.9$ mean? Compared to what?*
Evaluation needs **reference points**: **baselines** (a floor you must beat),
**upper bounds** (a ceiling you cannot realistically pass), and **significance
tests** (is my system's edge over another real, or noise?).

## Baselines (lower references)
- **Most-frequent / majority-class baseline:** predict the most common class for
  everything. It has **no model complexity** ("naive") yet can score
  surprisingly high on imbalanced data — your system must beat it. Also reveals
  which classes are hard.
- **Random baseline:** pick a random class (balanced case) or a random score
  within the target range (regression). Depends on the class distribution; you
  should beat it too.
- **Informed baselines:** other systems people already tried. Comparing against
  them shifts the framing from *baseline* ("could others do this without thinking
  about it?") to a genuine **system comparison** ("did I make a new
  contribution?"). Use the **same scoring, same test data, same environment** as
  much as possible.

## Upper bounds (ceilings)
You will not reach 100%. An upper bound tells you what can realistically be
expected. Sources of an imperfect ceiling: **noisy data**, **data sparseness**,
and **fuzzy/ill-defined tasks**. A common **heuristic upper bound** is **human
performance** — let humans do the task and compare.

## Significance testing
Measures how likely it is that two sets of results **come from the same
distribution**. You try to **reject the null hypothesis $H_0$** ("the two systems'
outputs were produced by the same process"). The probability that $H_0$ is true is
the **p-value**; a result is "significant" if $p$ is below a field-dependent
threshold (commonly $p<0.05$).

### Permutation test (worked procedure)
Compares system $A$ against baseline $B$ on a test set $T=\{x_1,\dots,x_n\}$
**without distributional assumptions**:
1. Compute the scores $s(A)$ and $s(B)$ (e.g. accuracy) on $T$.
2. **Question:** is $s(A)$ significantly larger than $s(B)$?
3. Build many **pseudo-systems** $AB^*$: for each $x\in T$, randomly take either
   $A(x)$ or $B(x)$, and score the mix.
4. **Count** how often the shuffled score $s(AB^*)$ is at least as extreme as the
   observed gap (i.e. $s(B)>s(AB^*)$ or $s(A)<s(AB^*)$).

$$\texttt{scnt}=0;\quad \textbf{for } i=1..n:\ \ AB_i=\{\,\text{random}(A,B)(x)\ \text{for } x\in T\,\};$$
$$\textbf{if } s(B)>s(AB_i)\ \text{or}\ s(A)<s(AB_i):\ \texttt{scnt}\mathrel{+}=1;\qquad p=\frac{\texttt{scnt}}{i}.$$
Reject $H_0$ (declare $A$ significantly better) if $p<0.05$. A model can still
**lose** with a good score if that score isn't the right way to judge the task.

## Comparing models
- **Quantitatively:** compare scores under the *same* scoring / test data /
  environment.
- **Qualitatively:** compare *capabilities* — which system does better on
  particular subsets or sample types.

## Common exam questions
- *What is a majority-class baseline and why use it?* Predict the most frequent
  class; a naive floor that models must beat, esp. under imbalance.
- *What does a permutation test do?* Estimates a p-value for "$A$ better than $B$"
  by randomly swapping $A/B$ outputs and counting how often the gap is matched by
  chance.
- *Why report an upper bound?* 100% is unreachable due to noise/sparseness/fuzzy
  tasks; human performance gives a realistic ceiling.

## Related
- [[model-evaluation]]
- [[confusion-matrix]]
- [[multiclass-classification]]

## Sources
- [[wdh8]]
