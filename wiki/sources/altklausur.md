---
title: "Source: Machine Learning Alt-Klausur (old exam)"
type: source
tags: [exam, old-exam, revision, bias-variance, regularization, k-nearest-neighbors, subgradient-method, convexity, discriminative-vs-generative, kernel-methods, k-means, principal-component-analysis]
created: 2026-09-15
updated: 2026-09-15
raw: raw/other/MachineLearning_AltKlausur.pdf
---

# Source: Machine Learning Alt-Klausur (old exam)

Handwritten, worked-through **old exam** ("Alt-Klausur", header *"ML KV Hoch"*) for
the UHH Machine Learning module. 7 pages, scanned. Unlike the `Wdh` revision
sheets, this is a full **past exam paper with 14 numbered tasks** spanning the
whole course — from bias/variance and regularization through nearest neighbors,
subgradients, convexity, discriminative vs. generative models, sample-complexity,
learning curves, the subgradient update rule, kernels, k-means and PCA. The
student's answers are written in and highlighted, so every task doubles as a
worked exam example.

## What it is
A single old exam covering the course breadth. The 14 tasks, by topic:

1. **Fill-in** — in regression, "simple" models tend to have **large bias**
   ([[bias-variance-tradeoff]]).
2. **Fill-in** — we add a **regularization** term because it tends to **avoid
   overfitting** ([[regularization]], [[overfitting-underfitting]]).
3. **Multiple choice** — when does a **nearest-neighbor** classifier in
   $\mathbb{R}^d$ with $n$ points have a reasonable chance of success?
   ([[k-nearest-neighbors]], curse of dimensionality).
4. **True/false** — training vs. test error, SVM + subgradient, cost of one ridge
   GD step, logistic regression + GD ([[model-evaluation]], [[support-vector-machine]],
   [[regularization]], [[logistic-regression]]).
5. **Level sets** — sketch the contours of $x_1^2+4x_2^2$ ([[convexity]],
   [[optimization-for-ml]]).
6. **Subgradient at a point** — which scalars are subgradients of a piecewise-linear
   function at $x=1$ ([[subgradient-method]]).
7. **Convexity check** — is $x^2$, $x^3$, $e^{-x^2/2}$ convex? ([[convexity]]).
8. **Short answer** — discriminative vs. generative models ([[discriminative-vs-generative]]).
9. **Sample complexity** — how many noise-free points to learn a constant / linear /
   arbitrary decision function on $\{0,1\}^d$ ([[binary-classification]], [[inductive-bias]]).
10. **Learning curves** — draw train/test error vs. complexity for a 4k vs. 8k
    data set ([[overfitting-underfitting]], [[model-selection]]).
11. **Derivation** — subgradient-method update rule for the MAE loss
    $\frac1n\sum|x^iw-y^i|$ ([[subgradient-method]], [[robust-regression]]).
12. **Proof** — show $k(x^i,x^j)=(x^{i\top}x^j)^2$ is a kernel; derive $\phi$
    ([[kernel-methods]]).
13. **Proof** — the k-means optimal centroid is the cluster mean ([[k-means]]).
14. **Proof** — in 1-D PCA, maximizing variance ≡ minimizing squared projection
    error ([[principal-component-analysis]]).

## Topics covered
- [[bias-variance-tradeoff]] — simple models = high bias (Q1); learning curves (Q10).
- [[regularization]] — added to avoid overfitting (Q2); cost of a ridge GD step (Q4).
- [[k-nearest-neighbors]] — when NN succeeds; curse of dimensionality (Q3).
- [[subgradient-method]] — subgradient at a kink (Q6); MAE update rule (Q11).
- [[convexity]] — level sets (Q5); convexity of $x^2,x^3,e^{-x^2/2}$ (Q7).
- [[discriminative-vs-generative]] — $p(y\mid x)$ vs. $p(x,y)$ (Q8).
- [[binary-classification]] — sample complexity on $\{0,1\}^d$ (Q9).
- [[kernel-methods]] — polynomial kernel $\to$ explicit feature map (Q12).
- [[k-means]] — optimal centroid proof (Q13).
- [[principal-component-analysis]] — variance ≡ reconstruction-error proof (Q14).

## Key formulas / definitions
- **NN success regime (Q3):** $n\to\infty$ with $d\ll\ln n$, or $n\to\infty$ with
  $d$ fixed.
- **Ridge GD step cost (Q4):** one iteration of
  $\min_w \frac1n\lVert Xw-y\rVert^2+\frac{\lambda}{2}\lVert w\rVert_2^2$ is
  $\approx O(nd)$ (a scalar product per data point to form $\nabla$).
- **Subgradient at a kink (Q6):** slope $\tfrac{1/2-1}{1-0}=-\tfrac12$; $g=0$ also
  valid if it lies in the subdifferential interval.
- **Convexity test (Q7):** $x^2$ convex ($f''=2>0$); $x^3$ not convex on
  $[-1,1]$; $e^{-x^2/2}$ not convex.
- **Sample complexity (Q9):** constant boundary $\to 1$ point; linear
  $x^\top w+b\to d+1$ points; arbitrary $\to$ all $2^d$ points.
- **MAE subgradient update (Q11):**
  $w^{t+1}=w^t-\gamma^t\big(\frac1n\sum_i \operatorname{sign}(x^iw^t-y^i)\,x^i\big)$,
  with $\gamma^t>0$, e.g. $\gamma^t=1/\sqrt{t}$.
- **Polynomial kernel map (Q12):** $(x^{i\top}x^j)^2=\phi(x^i)^\top\phi(x^j)$ with
  $\phi(x)=(x_1^2,\dots,x_d^2,\ \sqrt2\,x_px_q\ \text{for } p<q)^\top$.
- **k-means centroid (Q13):** $\mu_j=\frac{1}{|C_j|}\sum_{x^i\in C_j}x^i$ (stationary
  point of the distortion).
- **PCA identity (Q14):** for centered data,
  $(\text{variance of }x^i)^2+(\text{projection error of }x^i)^2=\lVert x^i\rVert^2$,
  so maximizing variance ≡ minimizing reconstruction error.

## Exercises included
All **14 tasks are worked exam questions** — filed with boxed solutions in
[[altklausur-qa]]. This is the wiki's first full past-paper source.

## Open questions
- Q6/Q10 answers are read from hand-drawn sketches; the exact subdifferential
  interval (Q6) and the precise ordering of the four learning curves (Q10) rely on
  the drawn figures.
- The exam has no official solution key; the worked answers are the student's
  (highlighted) responses, cross-checked against the topic pages.
