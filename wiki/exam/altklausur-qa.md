---
title: "Exam Q&A: Full old exam — 14 tasks (Alt-Klausur)"
type: exam
tags: [exam, old-exam, bias-variance, regularization, k-nearest-neighbors, subgradient-method, convexity, discriminative-vs-generative, sample-complexity, kernel-methods, k-means, principal-component-analysis]
created: 2026-09-15
updated: 2026-09-15
sources: [altklausur]
exam_relevance: high
---

# Exam Q&A: Full old exam — 14 tasks (Alt-Klausur)

Worked solutions to every task of the old exam [[altklausur]] (*"ML KV Hoch"*),
cross-linked to the relevant topic pages. This past paper is the best single
predictor of exam style: a mix of fill-in, multiple choice, convexity/subgradient
checks, sample-complexity counting, and three short proofs (kernel, k-means, PCA).

## Q1 — Bias of "simple" models

**Problem.** In regression, "simple" models tend to have a large ______.

**Solution.** A large **bias**. Simple (low-capacity) models cannot fit complex
signal, so they are biased regardless of the data; but they are also low-variance
(they "don't change much when perturbing the data"). See [[bias-variance-tradeoff]].
$$\boxed{\ \text{large bias}\ }$$

## Q2 — Why regularization

**Problem.** We add a regularization term because ______.

**Solution.** Because it **tends to avoid overfitting** — it constrains the
parameter norm, lowering model complexity/variance. See [[regularization]],
[[overfitting-underfitting]].
$$\boxed{\ \text{it tends to avoid overfitting}\ }$$

## Q3 — When does nearest-neighbor succeed?

**Problem.** We want a nearest-neighbor classifier for $n$ points in
$\mathbb{R}^d$. In which situations do we have a reasonable chance of success?

**Solution.** k-NN needs the neighborhood of a query to actually be "close" in
feature space, which fails when dimension grows too fast (curse of dimensionality).
It works when the sample size dominates the dimension:
$$\boxed{\ n\to\infty \text{ with } d\ll\ln n,\qquad n\to\infty \text{ with } d \text{ fixed.}\ }$$
Both keep $d$ from outracing $n$, so points remain dense. See [[k-nearest-neighbors]],
[[parametric-vs-nonparametric]].

## Q4 — True / false statements

**Problem.** Which statements are correct?

**Solution.** All four are **true**:

1. **Training error is typically smaller than test error.** ✓ The model is fit on
   the training set, so it is optimistic there ([[overfitting-underfitting]],
   [[model-evaluation]]).
2. **The SVM formulation using the hinge loss can be optimized by a subgradient
   method.** ✓ The hinge loss is convex but non-differentiable at the kink, so
   subgradients apply ([[support-vector-machine]], [[hinge-loss]], [[subgradient-method]]).
3. **One iteration of gradient descent for ridge regression costs roughly
   $O(nd)$.** ✓ For $\min_w\frac1n\lVert Xw-y\rVert^2+\frac\lambda2\lVert w\rVert^2$
   the gradient needs one length-$d$ scalar product per data point ([[regularization]],
   [[gradient-descent]]).
4. **Logistic regression can be optimized using gradient descent.** ✓ Its loss
   $\frac1n\sum\log(1+\exp(-y^i(x^{i\top}w+b)))+\frac\lambda n\lVert w\rVert^2$ is
   smooth and convex ([[logistic-regression]]).

$$\boxed{\ \text{all four statements are correct.}\ }$$

## Q5 — Level sets of a quadratic

**Problem.** Sketch the level sets ("add a loss function, you already have
$x_1,x_2$"): $x_1^2+4x_2^2$.

**Solution.** Set $x_1^2+4x_2^2=c$. These are **axis-aligned ellipses** centered at
the origin, elongated along $x_1$ (since $x_2$ is penalized $4\times$ more): the
$x_1$-semi-axis is $\sqrt c$, the $x_2$-semi-axis is $\sqrt c/2$. The function is
convex (a PSD quadratic form), with a single global minimum at the origin. See
[[convexity]], [[optimization-for-ml]], [[positive-semidefinite-matrix]].
$$\boxed{\ \text{nested ellipses } x_1^2+4x_2^2=c,\ \text{semi-axes } \sqrt c \text{ and } \tfrac{\sqrt c}{2}.\ }$$

## Q6 — Subgradient at a kink

**Problem.** Which of the scalars $g$ is a subgradient of the piecewise-linear
function of Figure 2 at the point $x=1$?

**Solution.** Read the left segment: it goes from $(0,1)$ to $(1,\tfrac12)$, so its
slope is
$$\frac{\tfrac12-1}{1-0}=-\frac12 .$$
At the corner $x=1$ the subdifferential is the interval between the left slope and
the right slope. $g=-\tfrac12$ is the left slope (a valid subgradient), and $g=0$
lies inside the interval (the right segment is flat), so it is also a subgradient.
$$\boxed{\ g=-\tfrac12 \text{ and } g=0 \text{ are subgradients.}\ }$$
See [[subgradient-method]].

## Q7 — Which functions are convex?

**Problem.** Which are convex: $f(x)=x^2$ on $\mathbb R$; $f(x)=x^3$ on $[-1,1]$;
$f(x)=e^{-x^2/2}$ on $\mathbb R$?

**Solution.** Use the second-derivative test ($f''\ge0$ ⇔ convex).

- $f(x)=x^2$: $f''=2>0$ ⇒ **convex.** ✓
- $f(x)=x^3$: $f''=6x$, negative for $x<0$ ⇒ **not convex** on $[-1,1]$. ✗
- $f(x)=e^{-x^2/2}$: bell curve, concave near $0$ ($f''=(x^2-1)e^{-x^2/2}<0$ for
  $|x|<1$) ⇒ **not convex.** ✗

$$\boxed{\ \text{only } x^2 \text{ is convex.}\ }$$
See [[convexity]].

## Q8 — Discriminative vs. generative models

**Problem.** Discriminative models vs. generative models — explain.

**Solution.**

- A **discriminative model** models the conditional probability of the class given
  a data point: $p(y\mid x)$.
- A **generative model** models the **joint** probability of a class and a data
  point: $p(y,x)$.
- With a generative model you can **generate new data points**, but it has **more
  parameters to train** than a discriminative model.

$$\boxed{\ \text{discriminative: } p(y\mid x);\quad \text{generative: } p(y,x)\ (\text{can sample, more parameters}).\ }$$
See [[discriminative-vs-generative]], [[naive-bayes]], [[discriminant-analysis]].

## Q9 — Sample complexity on $\{0,1\}^d$

**Problem.** Let $X=\{0,1\}^d$ be the input space and $Y=\{0,1\}$ a binary output.
In a **noise-free** setting, how many training points are at least needed to learn
the decision function if

1. the decision boundary is **constant**,
2. the decision function is **linear** $x^\top w+b$,
3. the decision function is **arbitrary**?

**Solution.**

1. **Constant:** the function is a single label everywhere, so **one point**
   determines $f(x)=0$ or $f(x)=1$.
2. **Linear:** $x^\top w+b$ has $d+1$ unknowns ($d$ from $w$, $1$ from $b$); a
   noise-free labeling lets you solve a system of $d+1$ linear equations, so you
   need **$d+1$ points**.
3. **Arbitrary:** no structure to exploit, so you must observe the label of
   **every** input — all **$2^d$ points**.

$$\boxed{\ 1)\ 1\ \text{point};\qquad 2)\ d+1\ \text{points};\qquad 3)\ 2^d\ \text{points}.\ }$$
See [[binary-classification]], [[inductive-bias]], [[no-free-lunch-theorem]].

## Q10 — Learning curves for two data-set sizes

**Problem.** Two data sets $S_1$ (4000 samples) and $S_2$ (8000 samples) are drawn
iid from the same distribution. Each is split into train (80%) / test (20%). You
train/test over a family of increasing complexity. Draw the four curves
(train/test error of $S_1$ / $S_2$) vs. model complexity.

**Solution.** All four are U-shaped-or-monotone in the usual way; the size effect
orders them:

- **Training error** rises with data size: the **4k train error < 8k train error**
  (a smaller set is easier to fit / adapt to) — both curves start low and grow with
  complexity but stay **below** the true (irreducible-noise) error.
- **Test error** falls with data size: the **8k test error < 4k test error** (more
  training data ⇒ better generalization) — both are U-shaped and lie **above** the
  true error.
- As complexity grows, every train curve keeps decreasing while every test curve
  turns up (overfitting); all curves are bounded below by the **noise floor / true
  error**.

$$\boxed{\ \text{train: }E_{4k}<E_{8k}<\text{noise}<E_{8k}^{\text{test}}<E_{4k}^{\text{test}}.\ }$$
See [[overfitting-underfitting]], [[model-selection]], [[bias-variance-tradeoff]].

## Q11 — Subgradient update rule for the MAE loss

**Problem.** One-dimensional regression, data $(x^i,y^i)_{i=1..n}$, $x^i\in\mathbb R$.
Minimize $L(X,y,w)=\frac1n\sum_{i=1}^n|x^iw-y^i|$. Write down the subgradient-method
update rule.

**Solution.** Differentiate the absolute value with a subgradient
($\partial|z|=\operatorname{sign}(z)$):
$$\nabla L(X,y,w)=\frac1n\sum_{i=1}^n\frac{\partial}{\partial w}\,|x^iw-y^i|
=\frac1n\sum_{i=1}^n\operatorname{sign}(x^iw-y^i)\,x^i .$$
Subgradient descent step with step size $\gamma^t$:
$$\boxed{\ w^{t+1}=w^{t}-\gamma^{t}\left(\frac1n\sum_{i=1}^n\operatorname{sign}(x^iw^t-y^i)\,x^i\right),\quad \gamma^t>0,\ \gamma^t=\tfrac{1}{\sqrt t}.\ }$$
The vanishing step $\gamma^t=1/\sqrt t$ is the standard choice that guarantees
convergence of the subgradient method. See [[subgradient-method]], [[robust-regression]].

## Q12 — Show $(x^{i\top}x^j)^2$ is a kernel; derive $\phi$

**Problem.** For feature vectors $x^i\in\mathbb R^d$, show that
$k(x^i,x^j)=(x^{i\top}x^j)^2$ is a kernel and derive its basis function $\phi(x)$.

**Solution.** Expand the square of the scalar product:
$$k(x^i,x^j)=\Big(\sum_{p=1}^d x^i_p x^j_p\Big)^2
=\sum_{p=1}^d\sum_{q=1}^d x^i_p x^j_p\, x^i_q x^j_q
=\sum_{p=1}^d (x^i_p)^2 (x^j_p)^2+\sum_{p<q} 2\,x^i_p x^i_q\, x^j_p x^j_q .$$
This is a scalar product $\phi(x^i)^\top\phi(x^j)$ with the explicit feature map
$$\boxed{\ \phi(x)=\big(x_1^2,\ \dots,\ x_d^2,\ \sqrt2\,x_p x_q\ \text{for all } p<q\big)^\top .\ }$$
Since $k$ can be written as $\phi(x^i)^\top\phi(x^j)$, its Gram matrix is PSD, so
$k$ is a valid kernel. See [[kernel-methods]], [[positive-semidefinite-matrix]].

## Q13 — k-means optimal centroid is the cluster mean

**Problem.** k-means objective: $\min_{\mu_j}\sum_{x^i\in C_j}\lVert x^i-\mu_j\rVert^2$.
Prove that the minimizer is $\mu_j=\frac{1}{|C_j|}\sum_{x^i\in C_j}x^i$.

**Solution.** Set the derivative w.r.t. $\mu_j$ to zero. Expand each term:
$$\frac{\partial}{\partial\mu_j}\sum_{x^i\in C_j}\lVert x^i-\mu_j\rVert^2
=\frac{\partial}{\partial\mu_j}\sum_{x^i\in C_j}\big(x^{i\top}x^i-2\mu_j^\top x^i+\mu_j^\top\mu_j\big)
=\sum_{x^i\in C_j}\big(2\mu_j-2x^i\big).$$
Setting this to $0$:
$$\sum_{x^i\in C_j}(2\mu_j-2x^i)=2\mu_j|C_j|-2\sum_{x^i\in C_j}x^i\overset{!}{=}0
\;\Longleftrightarrow\; \mu_j|C_j|=\sum_{x^i\in C_j}x^i .$$
Hence
$$\boxed{\ \mu_j=\frac{1}{|C_j|}\sum_{x^i\in C_j}x^i\ }$$
the cluster mean. (The objective is convex in $\mu_j$, so this stationary point is
the global minimum.) See [[k-means]], [[matrix-calculus]].

## Q14 — PCA: max variance ≡ min projection error

**Problem.** Show that in PCA, when projecting onto a one-dimensional affine
subspace, maximizing the variance is equivalent to minimizing the squared
projection error.

**Solution.**

**Centering.** Assume the data is centered, $\sum_{i=1}^n x^i=0$; otherwise center
it via $x^i_{\text{new}}=x^i-\frac1n\sum_{j=1}^n x^j$. We seek a unit projector
$v\in\mathbb R^d$, $\lVert v\rVert_2=1$, that maximizes the projected variance /
minimizes the reconstruction error.

**Pythagoras per data point.** For each $x^i$, decompose it into its projection
onto $v$ and the orthogonal residual. The two are perpendicular, so
$$\underbrace{(\text{variance of }x^i)^2}_{\text{along }v}
+\underbrace{(\text{projection error of }x^i)^2}_{\perp v}=\lVert x^i\rVert^2 .$$
Since $\lVert x^i\rVert^2$ is **fixed** (independent of $v$), increasing the
projected component necessarily decreases the orthogonal (reconstruction) component:
$$\boxed{\ \max_v \text{variance}\;\Longleftrightarrow\;\min_v \text{reconstruction error}.\ }$$
This holds for every data point, hence for the sum over all of them. See
[[principal-component-analysis]], [[kernel-pca]].
