# Index — ML Wiki (UHH Machine Learning)

Content catalog of the whole wiki. Updated on every ingest. When answering a
query, read this file first to locate relevant pages, then drill in.

## Topics
- [[foundations-of-ml]] — what ML is, the supervised setup, why learning is possible. `exam_relevance: high`
- [[least-squares-regression]] — linear model fit by minimising squared error; 1D & normal equations; complexity. `exam_relevance: high`
- [[optimization-for-ml]] — the general problem $\min_w L(w)$; the five key questions. `exam_relevance: high`
- [[gradient-descent]] — iterative minimisation $w^{t+1} = w^t - \gamma_t \nabla L$; convergence on convex loss. `exam_relevance: high`
- [[convexity]] — convex sets/functions, local vs. global minima, Hessian test, key theorem. `exam_relevance: high`
- [[line-search]] — exact and backtracking line search for choosing the step length. `exam_relevance: medium`
- [[subgradient-method]] — optimizing non-differentiable convex losses via subgradients. `exam_relevance: medium`
- [[polynomial-regression]] — fit polynomials via the feature map $x\mapsto(x^d,\dots,1)$; reduces to linear LSR. `exam_relevance: high`
- [[basis-functions]] — generalise polynomials: linear model on arbitrary basis functions $f_1,\dots,f_d$. `exam_relevance: high`
- [[overfitting-underfitting]] — too simple vs. too complex; train/validation/test split; error curves. `exam_relevance: high`
- [[model-selection]] — choose complexity by validation error, then refit on all data. `exam_relevance: high`
- [[cross-validation]] — k-fold cross validation for reliable error estimates on small data. `exam_relevance: high`
- [[regularization]] — constrain the parameter norm; ridge/lasso; regularization path. `exam_relevance: high`
- [[risk-minimization]] — Empirical (ERM) and Regularized (RRM) risk minimization. `exam_relevance: high`
- [[bias-variance-tradeoff]] — expected error = bias$^2$ + variance; the complexity trade-off. `exam_relevance: high`
- [[regression-models]] — the family of loss+regularizer models (ridge/LASSO/elastic net/robust). `exam_relevance: high`
- [[lasso]] — L1 regularization for sparse solutions / feature selection ($n\ll d$). `exam_relevance: high`
- [[elastic-net]] — interpolates between ridge and LASSO (L1+L2). `exam_relevance: medium`
- [[robust-regression]] — L1 / Huber loss for outliers and non-Gaussian noise. `exam_relevance: medium`
- [[maximum-likelihood-estimation]] — pick the parameter making the data most likely; MLE ≡ ERM. `exam_relevance: high`
- [[maximum-a-posteriori]] — most probable parameter given a prior; MAP ≡ RRM. `exam_relevance: high`
- [[binary-classification]] — labels $\{-1,+1\}$, linear separator, sign prediction, 0-1 loss; ERM is NP-hard. `exam_relevance: high`
- [[logistic-regression]] — smooth convex classifier; logistic loss = MLE of the logistic model. `exam_relevance: high`
- [[support-vector-machine]] — large-margin classifier; hard/soft margin; SVM = RRM with hinge loss; dual & kernels. `exam_relevance: high`
- [[kernel-methods]] — the kernel trick; kernelizing L2 methods via the Representer Theorem; polynomial/RBF kernels. `exam_relevance: high`
- [[multiclass-classification]] — One-vs-Rest, One-vs-One, and direct strategies for $k>2$ classes. `exam_relevance: medium`
- [[k-nearest-neighbors]] — vote/average over the $k$ closest points; non-parametric, lazy; $k$ trades bias/variance. `exam_relevance: high`
- [[naive-bayes]] — $\arg\max_y p(y)\prod_j p(x_j\mid y)$; conditional-independence assumption; great for text. `exam_relevance: high`
- [[decision-trees]] — recursive axis-aligned splits; Gini/entropy (classification), variance (regression). `exam_relevance: high`
- [[ensemble-learning]] — bootstrapping and bagging; average/vote over models to reduce variance. `exam_relevance: high`
- [[random-forest]] — bagged trees + random feature subset per split (decorrelation). `exam_relevance: high`
- [[model-evaluation]] — regression metrics (MSE/MAE/RMSE), precision/recall/F-score, micro/macro averaging. `exam_relevance: high`
- [[baselines-and-bounds]] — majority/random baselines, upper bounds, permutation-test significance. `exam_relevance: medium`
- [[discriminant-analysis]] — QDA/LDA: Gaussian generative classifiers; quadratic vs. linear boundary. `exam_relevance: high`
- [[clustering]] — unsupervised grouping of unlabeled data; problem setup and applications. `exam_relevance: high`
- [[k-means]] — Lloyd's algorithm, distortion objective, k-means++, elbow method for choosing $k$. `exam_relevance: high`
- [[principal-component-analysis]] — linear dimensionality reduction via covariance eigenvectors; variance explained. `exam_relevance: high`
- [[kernel-pca]] — non-linear PCA via the kernel matrix; covariance↔kernel eigenvector duality; centered KPCA. `exam_relevance: high`
- [[multidimensional-scaling]] — recover an embedding from a distance matrix; classic/metric/non-metric MDS. `exam_relevance: high`
- [[isomap]] — non-linear manifold learning; geodesic distances via $k$-NN graph shortest paths + metric MDS. `exam_relevance: medium`
- [[matrix-factorization]] — $M\approx UV^\top$; recommender systems, ALS, regularized/non-negative MF, SVD, link to k-means. `exam_relevance: high`
- [[topic-modeling]] — document–term matrix, TF-IDF, NMF/KL to assign topics to documents and words. `exam_relevance: medium`
- [[neural-networks]] — from a linear neuron to deep nets; activation, universal approximation, non-convex training. `exam_relevance: high`
- [[backpropagation]] — reverse-mode autodiff on a computational graph; gradient ≈2× function cost; heavy memory. `exam_relevance: high`
- [[stochastic-gradient-descent]] — mini-batch sampling of the summed loss; learning rate; line search fails; Adam. `exam_relevance: high`

## Concepts
- [[deductive-vs-inductive-inference]] — two modes of reasoning; ML automates induction. `exam_relevance: medium`
- [[inductive-bias]] — assumptions that make generalisation possible (2^101 example). `exam_relevance: high`
- [[matrix-calculus]] — computing gradients/Jacobians; common vector-matrix derivatives. `exam_relevance: high`
- [[no-free-lunch-theorem]] — no algorithm is best for all problems. `exam_relevance: medium`
- [[positive-semidefinite-matrix]] — PSD/PD, eigenvalue test, Hessian convexity test. `exam_relevance: high`
- [[p-norms]] — $\lVert w\rVert_p=(\sum|w_i|^p)^{1/p}$; norm for $p\ge1$; L1 sparsity vs. L2. `exam_relevance: medium`
- [[feature-scaling]] — center + normalise features; regularizers are not scale-invariant. `exam_relevance: medium`
- [[probabilistic-view-of-regression]] — MLE≡ERM, MAP≡RRM; noise↔loss, prior↔regularizer. `exam_relevance: high`
- [[margin]] — signed distance to a hyperplane; large-margin principle (robustness, low complexity). `exam_relevance: high`
- [[hinge-loss]] — 0-1 vs. logistic/hinge/squared-hinge surrogate losses on the margin $t=y(x^\top w+b)$. `exam_relevance: high`
- [[smooth-max]] — log-sum-exp softening of $\max$; links logistic regression and SVM. `exam_relevance: medium`
- [[lagrange-duality]] — the Lagrangian; primal/dual; weak (always) vs. strong duality; basis of the dual SVM. `exam_relevance: high`
- [[support-vectors]] — training points with dual weight $\alpha_i>0$; define the SVM; give sparsity. `exam_relevance: high`
- [[parametric-vs-nonparametric]] — fixed #params (linear) vs. #params growing with data (Gaussian-kernel SVM). `exam_relevance: medium`
- [[laplacian-smoothing]] — add-$\alpha$/add-one smoothing to avoid zero probabilities in Naive Bayes. `exam_relevance: medium`
- [[confusion-matrix]] — TP/FP/FN/TN table; source of precision/recall/accuracy/F-score. `exam_relevance: high`
- [[discriminative-vs-generative]] — model $p(y\mid x)$ vs. $p(x,y)$; generative models can synthesize data. `exam_relevance: high`
- [[activation-functions]] — the non-linearity $g$ in a neuron; sigmoid; without it layers collapse to a linear map. `exam_relevance: medium`

## Sources
- [[wdh1]] — Machine Learning Wdh 1: foundations + LSR + Ex 1 (handwritten revision notes).
- [[wdh2]] — Machine Learning Wdh 2: optimization, gradient descent, convexity, subgradients + Ex 2.
- [[wdh3]] — Machine Learning Wdh 3: polynomial/basis regression, model selection, regularization, bias-variance + Ex.
- [[wdh4]] — Machine Learning Wdh 4: ridge/LASSO/elastic net/robust regression, feature scaling, MLE & MAP + Ex 4.
- [[wdh5]] — Machine Learning Wdh 5: binary classification, logistic regression, SVM (hard/soft margin), hinge loss + Ex 5.
- [[wdh6]] — Machine Learning Wdh 6: primal/dual optimization, dual SVM, kernel trick, Representer Theorem, parametric vs. non-parametric, multiclass + Ex 6.
- [[wdh7]] — Machine Learning Wdh 7: KNN, Naive Bayes (Laplace smoothing), decision trees, ensembles (bootstrapping/bagging), random forest + Ex 7.
- [[wdh8]] — Machine Learning Wdh 8: model evaluation (metrics, confusion matrix, F-score, micro/macro), baselines/bounds/significance, discriminative vs. generative, QDA/LDA (no exercises).
- [[wdh9]] — Machine Learning Wdh 9: unsupervised learning — clustering / k-means (Lloyd, k-means++, elbow), PCA (covariance eigen-decomposition, variance explained) + Ex 9.
- [[wdh10]] — Machine Learning Wdh 10: kernel PCA (covariance↔kernel duality, centered KPCA) and multidimensional scaling (classic/metric/non-metric MDS from a distance matrix) + Ex 10.
- [[wdh11]] — Machine Learning Wdh 11: Isomap (manifold learning via geodesic distances) and matrix factorization (recommender systems, ALS, regularized/non-negative MF, topic modeling with TF-IDF/NMF, k-means link) (no exercises).
- [[wdh12]] — Machine Learning Wdh 12: neural networks (architecture, activation, universal approximation), backpropagation / automatic differentiation (worked derivative examples), and stochastic gradient descent (mini-batch, learning rate, Adam).
- [[altklausur]] — Machine Learning Alt-Klausur (old exam, "ML KV Hoch"): full past paper with 14 worked tasks spanning bias/variance, regularization, k-NN, subgradients, convexity, discriminative vs. generative, sample complexity, learning curves, kernels, k-means and PCA.

## Exam
- [[least-squares-regression-qa]] — worked solutions to Ex 1 (interpret w/b, gradient proof, existence proof, Python).
- [[optimization-qa]] — worked solutions to Ex 2 (gradients, convex sets/functions, local⇒global proof).
- [[regularization-qa]] — worked solution to the Wdh 3 exercise (ridge regression closed form derivation).
- [[mle-map-qa]] — worked solutions to Ex 4 (Gaussian MLE → mean, Laplace MLE → median, robustness, ElasticNetCV).
- [[svm-logreg-qa]] — worked solutions to Ex 5 (smooth-max two-sided bound proof, logistic↔SVM relation, train classifier with CV).
- [[kernels-qa]] — worked solutions to Ex 6 (polynomial-kernel feature map via binomial/multinomial expansion; kernel conic-combination closure via PSD).
- [[wdh7-qa]] — worked solutions to Ex 7 (Naive Bayes unigram/bigram sentiment with Laplace smoothing; injecting prior knowledge; TF-IDF vectorization; one-hot encoding).
- [[wdh9-qa]] — worked solutions to Ex 9 (k-means by hand for $k=2,3$; proof optimal centroid = cluster mean; image compression via k-means colors and via PCA dimensions).
- [[wdh10-qa]] — worked solutions to Ex 10 (PCA↔MDS relation; proof $\arg\max_{\lVert x\rVert=1}x^\top Ax$ = top eigenvector; MDS vs. PCA sketch).
- [[wdh12-qa]] — worked backprop derivative examples (Wdh 12): $\log(\sin(a^2))$, $\log(\sin(ab))$, single sigmoid neuron, vectorized one-layer gradients, backprop cost/memory.
- [[altklausur-qa]] — full old exam worked (14 tasks): bias, regularization, k-NN regime, true/false, level sets, subgradient at a kink, convexity checks, discriminative vs. generative, sample complexity on $\{0,1\}^d$, learning curves, MAE subgradient update, polynomial-kernel feature map, k-means centroid proof, PCA variance≡reconstruction proof.
