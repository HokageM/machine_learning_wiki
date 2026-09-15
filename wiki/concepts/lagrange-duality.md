---
title: "Lagrange Duality (primal & dual)"
type: concept
tags: [optimization, duality, lagrangian, weak-duality, strong-duality, svm]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh6]
exam_relevance: high
---

# Lagrange Duality (primal & dual)

## Intuition
Many ML training problems are **constrained** optimizations. **Duality** rewrites
such a problem into a related one (the *dual*) that is often easier, exposes
structure (for the SVM: dependence on data **only through inner products**), and
gives a certificate of optimality. The tool that connects the two is the
**Lagrangian**, which folds the constraints into the objective with multipliers.

## The Lagrangian
Consider the **primal** problem
$$\min_w f(w)\quad\text{s.t.}\quad g_i(w)\le 0,\ i=1,\dots,m.$$
Introduce a multiplier $\alpha_i\ge 0$ for each constraint and form the
**Lagrangian**
$$\mathcal L(w,\alpha)=f(w)+\sum_{i=1}^m \alpha_i\, g_i(w).$$

## Dual function and dual problem
The **dual function** minimizes the Lagrangian over $w$:
$$q(\alpha)=\min_w \mathcal L(w,\alpha).$$
It is always **concave** in $\alpha$ (a pointwise min of affine functions). The
**dual problem** maximizes it over the feasible multipliers:
$$\max_{\alpha\ge 0}\ q(\alpha).$$

## Weak vs. strong duality
- **Weak duality (always holds).** For any feasible $w$ and any $\alpha\ge 0$,
  $q(\alpha)\le f(w)$, hence
  $$\max_{\alpha\ge 0} q(\alpha)\ \le\ \min_w f(w).$$
  The gap between the two is the **duality gap**.
- **Strong duality (equality).** Under suitable conditions — most importantly
  **convexity** of $f$ and the $g_i$ plus a constraint qualification (e.g.
  **Slater's condition**: a strictly feasible point exists) — the gap is zero:
  $$\max_{\alpha\ge 0} q(\alpha)\ =\ \min_w f(w).$$
  Then solving the dual solves the primal. The SVM satisfies these conditions.

## Why it matters for ML
Applying duality to the [[support-vector-machine]] gives the **dual SVM**, whose
objective involves the data **only as inner products** $x_i^\top x_j$. Replacing
those inner products by a [[kernel-methods|kernel]] yields non-linear SVMs — the
**kernel trick**. Points with a non-zero dual multiplier are the
[[support-vectors]].

## Common exam questions
- *State weak and strong duality.* Weak: dual $\le$ primal, always. Strong:
  equality under convexity + a constraint qualification (Slater).
- *Write the Lagrangian for $\min f$ s.t. $g_i\le0$.*
  $\mathcal L=f+\sum_i\alpha_i g_i$, $\alpha_i\ge0$.
- *Why is the dual useful for the SVM?* It depends on data only through
  $x_i^\top x_j$ ⇒ kernelizable.

## Related
- [[support-vector-machine]]
- [[support-vectors]]
- [[kernel-methods]]
- [[convexity]]
- [[optimization-for-ml]]

## Sources
- [[wdh6]]
