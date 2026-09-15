---
title: Deductive vs. Inductive Inference
type: concept
tags: [foundations, reasoning]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh1]
exam_relevance: medium
---

# Deductive vs. Inductive Inference

> Two modes of reasoning; machine learning automates the inductive one.

## Deductive inference
The process of reasoning from **general principles (premises) to a specific
conclusion**.
- No way of dealing with uncertainty regarding the premises.
- If the premises are true, the conclusion is (necessarily) true.

## Inductive inference
The process of reasoning from **specific examples or observations to a general
conclusion or hypothesis**.
- **Probabilistic**: the conclusion is based on a limited set of observations,
  so it can be wrong.

## Relation to ML
**Machine learning tries to automate the process of inductive inference.** This
is only possible under assumptions — the [[inductive-bias]] — and is constrained
by the [[no-free-lunch-theorem]].

## Related
- [[foundations-of-ml]]
- [[inductive-bias]]
- [[no-free-lunch-theorem]]

## Sources
- [[wdh1]]
