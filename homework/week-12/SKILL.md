---
name: cluster-report
description: Compare at least three clustering algorithms on a user-supplied numeric dataset, select one by pre-stated unsupervised criteria, and write a one-page report presenting only the selected clustering. Explicit invocation only.
disable-model-invocation: true
argument-hint: "<data file; ID, feature and optional label columns; output path>"
---

# Clustering exploration and one-page report

Data details for this run: $ARGUMENTS

If the file, feature columns, ID column, optional label column or output format is unclear, ask first. Write one reproducible script (fixed seeds) that produces every number, figure and table in the report.

## 1. Inspect and preprocess
- Check dimensions, types, missing values, constant features and scales. Note preprocessing already applied; do not repeat it.
- Fit, tune and select using the feature columns only. Set aside identifiers and any known labels. Labels may be used **only to interpret the final clustering**, never for preprocessing, tuning, choosing K or choosing the method.
- Transform strongly skewed features (e.g., log) and standardize features on different scales; state the choice.
- If features greatly outnumber observations, filter by an unsupervised criterion (e.g., highest variance) and/or apply PCA, keeping enough components by scree or cumulative variance. Treat filter size and component count as tuning choices; re-check conclusions under at least one alternative.
- UMAP or t-SNE may be used for display only. An embedding is not a clustering algorithm; never cluster t-SNE coordinates.

## 2. Candidate algorithms (at least three distinct families)
- K-means with many random starts (n_init >= 50).
- Agglomerative hierarchical: Ward on Euclidean distance and/or average linkage on correlation distance.
- Spectral clustering (k-NN or RBF affinity; tune neighbours or bandwidth).
- Optional: Gaussian mixture (constrained covariance when n is small), k-medoids, HDBSCAN.
Fit all methods on the same representation so comparisons are fair.

## 3. Choose the number of clusters
For K = 2..Kmax (Kmax about min(8, n/4)), compute for every method:
- mean silhouette width, computed in one common space for all methods;
- a second internal index (gap statistic, Calinski-Harabasz, or BIC for mixtures);
- stability: re-fit on >= 100 random 80% subsamples and report the mean adjusted Rand index (ARI) between each subsample clustering and the full-data clustering on the shared observations.
Per method, choose the K with the highest silhouette among K with stability >= 0.75; break near-ties (within 0.02) toward smaller K, and note whether the second index agrees. Reject solutions dominated by singletons or tiny clusters unless they are clear outliers.

## 4. Compare methods and select one
Write the selection rule down before looking at any labels. At each method's chosen K, rank by (1) stability, (2) silhouette, (3) robustness: ARI between the clusterings obtained under alternative preprocessing choices, (4) cluster balance, interpretability and simplicity. A method wins on (1) only if it leads by more than 0.05; otherwise move to the next criterion. Select exactly one method and K.

## 5. Interpret the selected clustering
- Show it visually: a 2-D view (first two PCs, or UMAP labelled as display only) coloured by cluster with a second cue (shape or label). Add a heatmap of top discriminating features, a dendrogram or a silhouette plot only if it adds evidence.
- Profile the clusters: sizes, separation, and the features that differ most (e.g., largest standardized mean differences).
- If labels exist, cross-tabulate them against the final clusters and report ARI or purity as external interpretation only. Discuss observations that disagree.
- State limitations: sample size, dependence on preprocessing and distance, residual instability, post-hoc feature profiling (selection bias), and that clusters are hypotheses, not confirmed classes.

## 6. Report: hard requirements
- **Limit the generated analysis report to ONE printed page (US Letter, text at least 9 pt), including all text, figures and tables.** Print it to PDF, count pages, and cut content until it fits on one page.
- **Present clustering results from ONLY the one selected method.** Other methods may be named, with their selection-criterion values in one compact table, to justify the choice. Never show their assignments, plots, cross-tabulations or profiles.
- Layout: title; data and preprocessing (2-3 sentences); methods considered, selection rule and comparison table; one main figure for the selected clustering; interpretation; limitations.
- Choose figures, tables and evidence for clarity: readable fonts, labelled axes, colour-blind-safe colours, no redundant charts.
- Every number must come from the script output; re-check the report against it before delivering.
- Deliver a self-contained HTML file with embedded images, or a PDF, as requested.
