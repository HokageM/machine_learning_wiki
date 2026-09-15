---
title: Foundations of Machine Learning
type: topic
tags: [foundations, supervised-learning, inductive-bias]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh1]
exam_relevance: high
---

# Foundations of Machine Learning

> Machine learning develops algorithms and statistical methods that let computers
> learn specific tasks from examples, so they can make predictions on new,
> previously unseen data.

## Intuition
ML algorithms recognise **patterns and relationships** in examples in order to
extract rules for a specific task. Learning means the model generalises: it
performs well on data it has not seen during training.

Motivating examples: recommender systems, handwritten digit recognition, spam
vs. no-spam classification, gene expression analysis. ([[wdh1]])

## Formal definition / math (supervised setup)
- Input space $\mathcal{X}$, output space $\mathcal{Y}$.
- Training data $(x^i, y^i)_{i=1..n} \subseteq \mathcal{X} \times \mathcal{Y}$.
- **Goal:** learn a function $f : \mathcal{X} \to \mathcal{Y}$ from a chosen
  **model class** $\mathcal{F}$ based on the given examples.
- $\mathcal{F}$ must be selected well for the problem.

## Why learning is possible
ML automates **inductive inference** (see
[[deductive-vs-inductive-inference]]): reasoning from specific examples to a
general conclusion. This only works under assumptions — the
[[inductive-bias]] — and no single algorithm is best for every problem, per the
[[no-free-lunch-theorem]].

Core assumptions that make learning possible:
- the output has something to do with the input;
- similar inputs lead to similar outputs;
- there is a "simple" relationship between input and output.

Without these assumptions we cannot learn anything.

## Assumptions & when to use
Choose the model class and inductive bias to match the characteristics and
requirements of the problem at hand. Learning without inductive bias cannot
work (see the $2^{101}$ example in [[inductive-bias]]).

## Worked examples
See [[least-squares-regression]] for the first concrete model class and its
exercises.

## Common exam questions
- Contrast deductive and inductive inference; where does ML sit?
- State the No Free Lunch theorem and its practical implication.
- What assumptions must hold for learning to be possible?

## Related
- [[deductive-vs-inductive-inference]]
- [[inductive-bias]]
- [[no-free-lunch-theorem]]
- [[least-squares-regression]]

## Sources
- [[wdh1]]
