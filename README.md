# Adenocarcinoma-scRNAseq

Background & Motivation

Prevalence & Importance of Adenocarcinoma
Adenocarcinoma is a type of cancer that originates in glandular epithelial tissue. It can affect many organs (e.g. colon, lung, pancreas, prostate, breast), and in the gastrointestinal tract, colorectal adenocarcinoma (including colon and rectal cancer) is one of the most common malignancies worldwide. According to global cancer statistics, colorectal cancer ranks among the top 3–4 in incidence and is a leading cause of cancer-related mortality.

Within colorectal cancer, tumors arising in the rectum pose distinct clinical challenges (e.g. in terms of surgical approach, recurrence, radiotherapy). Understanding the cellular heterogeneity and the tumor microenvironment in rectal adenocarcinoma is critical because:
-Tumors often exhibit high intratumoral heterogeneity (subpopulations of malignant, immune, stromal, endothelial cells).
-The response to therapy (chemotherapy, immunotherapy, radiotherapy) is often influenced by minor subpopulations or the stromal/immune microenvironment.
-Identifying marker genes or distinct cell subtypes may help guide prognostic biomarkers or therapeutic targeting.
Thus, applying high-resolution single-cell approaches to rectal adenocarcinoma (or adenocarcinoma–affected rectal tissue) offers a promising path to dissect the complexity at cellular resolution.

scRNA-seq Analysis of Adenocarcinoma-Affected Rectal Tissue
In this project, we analyzed a rectum tissue dataset (from the CellxGene collection: dataset ID ff668d5d-5b3f-49ee-a007-ff0664bf35ec, https://cellxgene.cziscience.com/collections/ff668d5d-5b3f-49ee-a007-ff0664bf35ec) to explore the cellular landscape in adenocarcinoma-affected tissue.

Computational Workflow Overview

1. Data Acquisition & Preprocessing
We downloaded the raw counts (or normalized matrix) and associated metadata from the CellxGene portal for the dataset.
We filtered out poor-quality cells using standard QC metrics:
-Cells with very low total UMI counts (likely empty droplets or dying cells)
-Cells with extreme mitochondrial gene fraction (high % mito reads, indicating poor integrity)
-Outlier cells with extremely high gene counts or UMI counts (potential doublets)
We also filtered genes, retaining those expressed in a minimum number of cells (e.g. detected in ≥3 cells) to reduce noise.
After filtering, we normalized the counts (e.g. using log-normalization or CPM / scran / SCTransform) and scaled (mean = 0, variance = 1) for downstream dimensionality reduction.

2. Quality Control (QC) & Diagnostic Plots
To ensure the robustness of the analysis, we generated a suite of QC and diagnostic plots:
Pre- and post-filtering distributions of UMI counts, gene counts per cell, and mitochondrial percentages
Scatter plots (e.g. gene count vs UMI count, mito fraction vs UMI count) to inspect relationships
Scree / elbow plots showing PCA variance explained per PC
Neighbor graph or kNN distances diagnostics (e.g. distribution of distances to k-th neighbor)
Embedding vs QC overlays: color UMAP / t-SNE by QC metrics (library size, mito%) to detect batch effects or artifacts
Cluster silhouette scores or other cluster stability metrics (optional)
Expression heatmap of top marker genes across clusters

3. Feature Selection & Dimensionality Reduction
Highly variable genes (HVGs) were identified (e.g. top 1,500–3,000 variable genes) for dimension reduction and clustering.
Principal Component Analysis (PCA) was applied on the HVGs to reduce dimensionality.
-We examined variance explained (scree plot / elbow plot) to choose the number of principal components (e.g. top 20–30 PCs) for downstream embedding and clustering.

4. Embedding: UMAP & t-SNE
Using the selected PCs, we computed two low-dimensional embeddings:
-UMAP (Uniform Manifold Approximation and Projection) to capture global structure and preserve neighborhood relationships.
-t-SNE (t-distributed Stochastic Neighbor Embedding) for complementary visualization emphasizing local neighborhood relationships.
We plotted both embeddings, coloring points (cells) by QC metrics (library size, mitochondrial content), sample/patient origin, or by clustering assignments, to check for batch effects or QC artifacts.

5. Clustering: Leiden Algorithm
On the PCA-reduced space (or neighbor graph built from PC space), we constructed a k-nearest neighbor graph (e.g. k = 10–30) and ran the Leiden clustering algorithm (a community detection method) to partition cells into discrete clusters.
We tested a range of resolution parameters (e.g. 0.2, 0.5, 1.0, 1.5) to find a clustering granularity that balances over-splitting vs. under-resolving distinct cell types.
The resulting cluster labels were overlaid on UMAP / t-SNE plots to visually assess cluster separation and interpretability.
