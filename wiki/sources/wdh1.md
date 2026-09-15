---
title: "Source: Machine Learning Wdh 1"
type: source
tags: [revision, foundations, least-squares-regression]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_Wdh1.pdf
---

# Source: Machine Learning Wdh 1

Handwritten English revision notes ("Wdh" = *Wiederholung*, revision) for the
UHH Machine Learning module, plus an exercise set ("Ex 1"). 6 pages, scanned.

## What it is
Revision sheet 1: foundations of ML and Least Squares Regression, followed by
four exercises with worked solutions.

## Topics covered
- Introduction to ML and motivating examples (recommender systems, handwritten
  digit recognition, spam classification, gene expression analysis).
- What machine learning is; learning as prediction on unseen data.
- [[deductive-vs-inductive-inference]] — ML automates inductive inference.
- [[no-free-lunch-theorem]].
- [[inductive-bias]] — assumptions that make learning possible (2^101 example).
- General supervised-learning setup (input/output space, training data, model
  class F).
- [[least-squares-regression]] — model class, loss, 1D closed-form solution,
  multidimensional case / normal equations, and computational complexity.

## Key formulas / definitions
- Prediction: $\hat{y} = wx + b$; loss $\ell(y,\hat{y}) = \tfrac12 (y-\hat{y})^2$.
- 1D solution: $w = \frac{\sum_i (y^i-\bar y)x^i}{\sum_i (x^i-\bar x)x^i}$, $b = \bar y - w\bar x$.
- Normal equations: $(X^\top X)\,w = X^\top y$.
- Complexity: $O(nd^2 + nd + d^3)$.

## Exercises included (Ex 1)
See [[least-squares-regression-qa]] for full worked solutions.
1. Interpretation of weights $w$ and offset $b$.
2. Derivation of the gradient $\nabla L = X^\top (Xw - y)$.
3. Proof that the LSR normal equations always have a solution.
4. Implementing LSR in Python.

## Open questions
- Regularization (ridge/lasso) is not covered here — expected in a later Wdh.
- Statistical/probabilistic view of least squares not yet introduced.
