---
title: "Exam Q&A: Regularization (Ridge closed form)"
type: exam
tags: [exam, regularization, ridge, gradient, derivation]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh3]
exam_relevance: high
---

# Exam Q&A: Regularization (Ridge closed form)

Worked solution to the exercise from [[wdh3]] (p. 7). Topic pages:
[[regularization]], [[risk-minimization]], [[least-squares-regression]],
[[matrix-calculus]].

## Ex — Closed-form solution of regularized (ridge) least-squares regression
**Task.** Derive the minimiser of the regularized risk
$$\min_w\; \frac{1}{2n}\lVert Xw - y\rVert_2^2 + \frac{\lambda}{2}\lVert w\rVert_2^2.$$

**Solution.** Split the objective into $L(w) = L_2(w) + L_1(w)$ and differentiate
each part (rules from [[matrix-calculus]]):

- Data term $L_2(w) = \tfrac{1}{2n}\lVert Xw - y\rVert_2^2$:
$$\nabla L_2(w) = \frac{1}{n} X^\top (Xw - y).$$
- Penalty term $L_1(w) = \tfrac{\lambda}{2}\lVert w\rVert_2^2$:
$$\nabla L_1(w) = \lambda w.$$

Add them and set the gradient to zero:
$$\nabla L(w) = \frac{1}{n} X^\top (Xw - y) + \lambda w
  = \Big(\frac{1}{n} X^\top X + \lambda I\Big) w - \frac{1}{n} X^\top y
  \overset{!}{=} 0.$$

Rearrange:
$$\Big(\frac{1}{n} X^\top X + \lambda I\Big) w = \frac{1}{n} X^\top y.$$

Multiply both sides by $n$:
$$\big(X^\top X + \lambda n I\big)\, w = X^\top y.$$

Since $X^\top X \succeq 0$ and $\lambda n I \succ 0$ for $\lambda > 0$, the matrix
$X^\top X + \lambda n I$ is positive definite, hence invertible. Therefore
$$\boxed{\,w = \big(X^\top X + \lambda n I\big)^{-1} X^\top y.\,}$$

**Remarks.**
- Compared with the unregularized [[least-squares-regression|normal equations]]
  $(X^\top X)w = X^\top y$, the extra $\lambda n I$ shifts all eigenvalues up by
  $\lambda n$, guaranteeing invertibility even when $X^\top X$ is singular.
- Larger $\lambda$ shrinks $w$ toward $0$ (more [[bias-variance-tradeoff|bias]],
  less variance); $\lambda \to 0$ recovers ordinary LSR.
- $\lambda$ is chosen by the [[regularization|regularization path]] +
  [[cross-validation|k-fold cross validation]].

## Related
- [[regularization]]
- [[risk-minimization]]
- [[least-squares-regression]]
- [[matrix-calculus]]
- [[bias-variance-tradeoff]]

## Sources
- [[wdh3]]
