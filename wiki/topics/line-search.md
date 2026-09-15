---
title: Line Search
type: topic
tags: [optimization, gradient-descent, step-length, line-search]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh2]
exam_relevance: medium
---

# Line Search

> Strategies for choosing the step length $\gamma_t$ (learning rate) in
> [[gradient-descent]] by searching along the descent direction.

## Intuition
Once we have a descent direction $\Delta x$ (e.g. $-\nabla f$), we still must
decide *how far* to move. A line search answers "how big a step?" by looking at
the function restricted to the ray starting at the current point along $\Delta x$.

## Formal definition / math

### Exact line search
Given a point $x$ and a direction $\Delta x$, look for the step length $t$ that
minimises the function along the ray $\{x + t\,\Delta x : t \ge 0\}$:
$$t = \arg\min_{s \ge 0} f(x + s\,\Delta x).$$
Optimal but usually too expensive; "cannot do better" only in special cases.

### Backtracking line search
Start with a full step and shrink it until a sufficient-decrease condition holds.

**Input:** $x$, direction $\Delta x$, parameters $\alpha \in (0, 0.5)$, $\beta \in (0,1)$.
```
t = 1
while f(x + t·Δx) > f(x) + α·t·∇f(x)ᵀΔx:
    t = β·t
end while
```
The right-hand side is the tangent scaled down by $\alpha$; the loop backtracks
(multiplies $t$ by $\beta < 1$) until the step gives an approximate but sufficient
decrease. Cheaper than exact line search and works well in practice.

## Assumptions & when to use
- Used inside [[gradient-descent]] to set $\gamma_t$ adaptively instead of a fixed
  learning rate.
- Requires evaluating $f$ (and its gradient) at trial points.
- **Line search fails / cannot be used** when the objective is not differentiable
  or is not a descent method — see [[subgradient-method]], where a fixed schedule
  like $\gamma_t = 1/\sqrt{t}$ is used instead.

## Strengths / weaknesses (Vor- und Nachteile)
- **+** Adapts the step to the local geometry; more robust than a fixed rate.
- **+** Backtracking is cheap and simple.
- **−** Exact line search is expensive.
- **−** Not applicable to non-descent methods (subgradient).

## Common exam questions
- Write the exact line search objective.
- Give the backtracking line search algorithm and explain $\alpha, \beta$.
- Why can line search not be used with the subgradient method?

## Related
- [[gradient-descent]]
- [[subgradient-method]]
- [[optimization-for-ml]]

## Sources
- [[wdh2]]
