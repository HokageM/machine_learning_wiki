---
title: "Clustering"
type: topic
tags: [unsupervised-learning, clustering, k-means]
created: 2026-09-15
updated: 2026-09-15
sources: [wdh9]
exam_relevance: high
---

# Clustering

## Intuition
**Clustering** is the canonical **unsupervised learning** task: given data
**without labels**, partition the points into **groups (clusters)** so that points
in the same cluster are **similar** (close together) and points in different
clusters are **dissimilar**. There is no ground-truth $y$ to fit against — the
structure has to be discovered from the geometry of the data itself.

This contrasts with the supervised methods elsewhere in the wiki
([[binary-classification]], [[regression-models]]): there is no target to predict,
so there is no straightforward "accuracy". Success is measured by internal criteria
(e.g. within-cluster compactness) or by downstream usefulness.

## Problem setup
Given $n$ unlabeled points $x^1,\dots,x^n\in\mathbb{R}^d$, produce an assignment of
each point to one of $k$ clusters (hard clustering) such that a chosen similarity /
compactness criterion is optimized. The **number of clusters** $k$ is usually a
hyperparameter chosen by the practitioner (see [[k-means|elbow method]]).

## Uses
- **Exploratory analysis** — find natural groupings / segments in data.
- **Compression / quantization** — represent many points by a few prototypes
  (e.g. [[wdh9-qa|image compression]], see Ex 9.3).
- **Preprocessing** — cluster labels as engineered features for a downstream model.
- **Anomaly detection** — points far from any cluster centroid.

## Main method covered
- [[k-means]] — the prototypical **centroid-based** hard-clustering algorithm.

Other families exist (hierarchical, density-based like DBSCAN, and soft/probabilistic
methods such as Gaussian mixtures) but are **not** covered in this revision sheet.

## Strengths / weaknesses
- **+** Requires no labels; reveals latent structure; scalable variants exist.
- **–** Result depends on the chosen distance and $k$; no objective "correct"
  answer; sensitive to scaling of features (apply [[feature-scaling]] first).

## Common exam questions
- What distinguishes unsupervised from supervised learning? *(No labels; discover
  structure vs. predict a known target.)*
- Give three real applications of clustering. *(Segmentation, compression, anomaly
  detection, feature engineering.)*
- Why should features be scaled before clustering? *(Distance is dominated by
  large-range features otherwise — see [[feature-scaling]].)*

## Related
- [[k-means]]
- [[principal-component-analysis]]
- [[feature-scaling]]
- [[foundations-of-ml]]

## Sources
- [[wdh9]]
