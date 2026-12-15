# Log — ML Wiki (UHH Machine Learning)

Append-only, chronological record of activity. Each entry starts with a
greppable prefix. Quick check: `grep "^## \[" wiki/log.md | tail -5`.

## [2026-09-15] setup | Wiki initialized
- pages touched: CLAUDE.md, index.md, log.md, README.md
- notes: Created three-layer structure (raw/, wiki/, schema). Domain: UHH ML
  module, focus on Klausurvorbereitung. Sources: lecture notes and exercises.

## [2026-09-15] ingest | Machine Learning Wdh 1
- pages touched: [[wdh1]], [[foundations-of-ml]], [[least-squares-regression]],
  [[inductive-bias]], [[no-free-lunch-theorem]],
  [[deductive-vs-inductive-inference]], [[least-squares-regression-qa]],
  index.md
- notes: Handwritten revision notes (scanned PDF, read via rendered images).
  Covers ML foundations + Least Squares Regression + exercise set "Ex 1" (4
  exercises filed as worked solutions). Created 2 topics, 3 concepts, 1 source,
  1 exam page.

## [2026-09-15] ingest | Machine Learning Wdh 2
- pages touched: [[wdh2]], [[optimization-for-ml]], [[gradient-descent]],
  [[convexity]], [[line-search]], [[subgradient-method]], [[matrix-calculus]],
  [[positive-semidefinite-matrix]], [[optimization-qa]],
  [[least-squares-regression]], index.md
- notes: Handwritten revision notes (11-page scanned PDF, read via rendered
  images). Covers optimization for ML — gradient descent, matrix calculus,
  convexity (convex sets/functions, local⇒global theorem), PSD/Hessian test,
  line search, subgradient method — plus exercise set "Ex 2" (4 exercises filed
  as worked solutions). Created 5 topics, 2 concepts, 1 source, 1 exam page;
  cross-linked LSR to gradient descent / convexity.

## [2026-09-15] ingest | Machine Learning Wdh 3
- pages touched: [[wdh3]], [[polynomial-regression]], [[basis-functions]],
  [[overfitting-underfitting]], [[model-selection]], [[cross-validation]],
  [[regularization]], [[risk-minimization]], [[bias-variance-tradeoff]],
  [[regularization-qa]], [[least-squares-regression]], index.md
- notes: Handwritten revision notes (7-page scanned PDF, read via rendered
  images). Covers model complexity and generalization — polynomial regression,
  arbitrary basis functions, over-/underfitting and the train/validation/test
  split, model selection, k-fold cross validation, regularization (constrained
  vs. penalised form, regularization path, ridge/lasso), ERM/RRM, and the
  bias-variance decomposition — plus one exercise (ridge closed form) filed as a
  worked solution. Created 8 topics, 1 source, 1 exam page; cross-linked LSR to
  polynomial regression / regularization / ridge closed form.

## [2026-09-15] ingest | Machine Learning Wdh 4
- pages touched: [[wdh4]], [[regression-models]], [[lasso]], [[elastic-net]],
  [[robust-regression]], [[maximum-likelihood-estimation]],
  [[maximum-a-posteriori]], [[p-norms]], [[feature-scaling]],
  [[probabilistic-view-of-regression]], [[mle-map-qa]], [[regularization]],
  [[risk-minimization]], index.md
- notes: Handwritten revision notes (13-page scanned PDF, read via rendered
  images). Covers the regression-model family (ridge, LASSO with L0→L1 sparsity
  for gene expression, elastic net, robust/Huber regression), feature scaling,
  and the probabilistic view of ML — maximum likelihood (MLE ≡ ERM) and maximum
  a posteriori (MAP ≡ RRM), with noise ↔ loss and prior ↔ regularizer — plus
  exercise set "Ex 4" (Gaussian MLE → mean, Laplace MLE → median, robustness,
  ElasticNetCV) filed as worked solutions. Created 5 topics, 3 concepts, 1
  source, 1 exam page; cross-linked regularization/risk-minimization to the new
  probabilistic and sparse-regression pages.

## [2026-09-15] ingest | Machine Learning Wdh 5
- pages touched: [[wdh5]], [[binary-classification]], [[logistic-regression]],
  [[support-vector-machine]], [[margin]], [[hinge-loss]], [[smooth-max]],
  [[svm-logreg-qa]], [[risk-minimization]], index.md
- notes: Handwritten revision notes (7-page scanned PDF, read via rendered
  images). Covers the move from regression to classification — binary
  classification (linear separator, sign prediction, 0-1 loss, ERM NP-hard),
  logistic regression (smooth convex surrogate = MLE of the logistic model,
  trained with L2 regularizer), and support vector machines (large-margin
  principle, signed distance, hard-margin QP, soft-margin with slack, which
  equals RRM with the hinge loss; C as the trade-off parameter) — plus exercise
  set "Ex 5" (smooth-max/log-sum-exp two-sided bound proof and the logistic↔SVM
  relation; training a classifier with k-fold CV over the regularization path).
  Created 3 topics, 3 concepts, 1 source, 1 exam page; cross-linked
  risk-minimization to SVM/logistic regression (RRM with hinge/logistic loss).

## [2026-09-15] ingest | Machine Learning Wdh 6
- pages touched: [[wdh6]], [[lagrange-duality]], [[support-vectors]],
  [[kernel-methods]], [[parametric-vs-nonparametric]],
  [[multiclass-classification]], [[kernels-qa]], [[support-vector-machine]],
  [[logistic-regression]], [[basis-functions]], index.md
- notes: Handwritten revision notes (12-page scanned PDF, read via rendered
  images). Covers going non-linear with linear methods — primal & dual
  optimization (the Lagrangian, weak vs. strong duality), the dual SVM (depends on
  data only through inner products $x_i^\top x_j$; support vectors = points with
  $\alpha_i>0$), the kernel trick ($k(x,x')=\phi(x)^\top\phi(x')$ without forming
  $\phi$; polynomial & Gaussian/RBF kernels; PSD Gram matrix), kernelizing other
  L2-regularized methods via the Representer Theorem ($w^*=\sum_i\beta_i\phi(x^i)$;
  kernelized least squares/ridge/logistic), the linear-vs-non-linear and
  parametric-vs-non-parametric taxonomies, and multiclass classification
  (One-vs-Rest, One-vs-One, direct) — plus exercise set "Ex 6" (polynomial-kernel
  feature map derivation; conic-combination kernel closure) filed as worked
  solutions. Created 2 topics, 3 concepts, 1 source, 1 exam page; extended
  support-vector-machine with dual & kernel sections; cross-linked
  logistic-regression and basis-functions to kernel-methods.

## [2026-09-15] ingest | Machine Learning Wdh 7
- pages touched: [[wdh7]], [[k-nearest-neighbors]], [[naive-bayes]],
  [[laplacian-smoothing]], [[decision-trees]], [[ensemble-learning]],
  [[random-forest]], [[wdh7-qa]], index.md
- notes: Ingested Wdh 7 (13 pages, scanned). Covered KNN (classification &
  regression, non-parametric/lazy, bias-variance in k, curse of dimensionality),
  Naive Bayes (Bayes rule + conditional independence + Laplace smoothing),
  decision trees (recursive partitioning; Gini/entropy/variance impurity),
  ensemble learning (bootstrapping, bagging), and random forests (feature
  subsampling for decorrelation). Ex 7 filed to [[wdh7-qa]]: Naive Bayes unigram
  vs. bigram sentiment with Laplace smoothing, injecting prior/expert knowledge,
  TF-IDF text vectorization, one-hot encoding. Created 5 topics, 1 concept, 1
  source, 1 exam page; cross-linked parametric-vs-nonparametric.
## [2026-09-15] ingest | Machine Learning Wdh 8
- pages touched: [[wdh8]], [[model-evaluation]], [[confusion-matrix]],
  [[baselines-and-bounds]], [[discriminative-vs-generative]],
  [[discriminant-analysis]], index.md
- notes: Ingested Wdh 8 (8 pages, scanned, no exercise set). Evaluation half:
  regression metrics (MSE/MAE/RMSE), confusion matrix, precision/recall/
  specificity/accuracy/balanced accuracy, F-score (F1 & F_beta), micro vs. macro
  averaging, baselines (majority/random), upper bounds, significance testing
  (permutation test, p<0.05). Generative half: discriminative vs. generative
  models, QDA & LDA (Gaussian class-conditionals via MLE, quadratic vs. linear
  boundary, parameter counts). Created 3 topics, 2 concepts, 1 source; no exam
  page (no Ex 8). Cross-linked naive-bayes, logistic-regression, MLE.
## [2026-09-15] ingest | Machine Learning Wdh 9
- pages touched: wiki/sources/wdh9.md; wiki/topics/clustering.md; wiki/topics/k-means.md; wiki/topics/principal-component-analysis.md; wiki/exam/wdh9-qa.md; index.md (Topics/Sources/Exam)
- notes: unsupervised learning. Clustering + k-means (Lloyd's algorithm, distortion objective, initialization sensitivity, k-means++, elbow method). PCA (centering, covariance, eigen-decomposition, projection, variance explained, when it makes sense, applications). Ex 9: k-means by hand (k=2,3); proof optimal centroid = cluster mean; image compression via k-means (colors) and PCA (dimensions).
## [2026-09-15] ingest | Machine Learning Wdh 10
- pages touched: wiki/sources/wdh10.md; wiki/topics/kernel-pca.md; wiki/topics/multidimensional-scaling.md; wiki/exam/wdh10-qa.md; index.md (Topics/Sources/Exam)
- notes: non-linear & distance-based dimensionality reduction. Kernel PCA (covariance C=X^T X vs kernel K=XX^T eigenvector duality; projections via K only; centered kernel matrix algorithm). Multidimensional Scaling (recover embedding from distance matrix D; Euclidean distance matrix conditions; classic MDS via Gram matrix + eigen-decomposition; metric MDS stress; non-metric MDS ordering). Ex 10: PCA?MDS relation; proof max x^T A x s.t. ||x||=1 is top eigenvector; MDS vs PCA sketch.
## [2026-09-15] ingest | Machine Learning Wdh 11
- pages touched: wiki/sources/wdh11.md (new), wiki/topics/isomap.md (new), wiki/topics/matrix-factorization.md (new), wiki/topics/topic-modeling.md (new), index.md (Topics + Sources), log.md.
- notes: Isomap (manifold learning, geodesic distances via k-NN graph shortest paths, then metric MDS) and Matrix Factorization (M=UV^T). MF introduced via recommender systems (sparse rating matrix, ALS block-coordinate descent), variants regularized/NMF/SVD, applications to topic modeling (document-term matrix, TF-IDF, NMF with KL divergence) and k-means-as-MF (soft clustering). Theory only, no exercise set (no wdh11-qa page).
## [2026-09-15] ingest | Machine Learning Wdh 12
- pages touched: wiki/sources/wdh12.md (new); wiki/topics/neural-networks.md, wiki/topics/backpropagation.md, wiki/topics/stochastic-gradient-descent.md (new); wiki/concepts/activation-functions.md (new); wiki/exam/wdh12-qa.md (new); index.md (Topics +3, Concepts +1, Sources +1, Exam +1).
- notes: Neural networks from a single linear/sigmoid neuron to deep nets (halfspaces combined by layers, universal approximation, XOR/logical-circuit intuition); formal one-neuron l=g(x^T w+b) and one-layer maps; non-convex training. Backpropagation as reverse-mode autodiff on a computational graph with worked derivative examples (log(sin(a^2)), log(sin(ab)), single sigmoid neuron, vectorized one-layer with Hadamard product); gradient costs ~2x the function evaluation, must store all intermediates (large memory). SGD: sample a mini-batch S to approximate the summed loss/gradient; pick learning rate, line search fails, Adam speeds it up. Worked derivative examples filed to wiki/exam/wdh12-qa.md (no formal numbered exercise set).
## [2026-09-15] ingest | Machine Learning Alt-Klausur (old exam)
- pages touched: wiki/sources/altklausur.md (new), wiki/exam/altklausur-qa.md (new), index.md (Sources +1, Exam +1)
- notes: Full past exam paper "ML KV Hoch", 7 scanned pages, 14 numbered tasks spanning the whole course. No new topic/concept pages needed � all tasks map to existing slugs (bias-variance-tradeoff, regularization, k-nearest-neighbors, subgradient-method, convexity, discriminative-vs-generative, binary-classification, overfitting-underfitting, kernel-methods, k-means, principal-component-analysis). Wrote one comprehensive Q&A page with boxed worked solutions for all 14 tasks (fill-ins, true/false, level sets, subgradient at a kink, convexity checks, sample complexity on {0,1}^d, learning curves, MAE subgradient update rule, polynomial-kernel feature map, k-means centroid proof, PCA variance=reconstruction proof).