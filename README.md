# Parkinson's Disease Transcriptomic Analysis

## Overview

This project investigates differential gene expression in Parkinson's disease using publicly available microarray data from the NCBI Gene Expression Omnibus (GEO).

Using Python, I analyzed gene expression from human substantia nigra tissue to identify genes and biological pathways associated with Parkinson's disease.

The project demonstrates a complete computational biology workflow, including statistical analysis, visualization, and pathway enrichment.

---

## Research Question

**Which genes and biological pathways are significantly altered in the substantia nigra of individuals with Parkinson's disease compared to healthy controls?**

---

## Dataset

Dataset:
GSE7621

Source:
NCBI Gene Expression Omnibus (GEO)

Platform:
Affymetrix Human Genome U133 Plus 2.0 Array (GPL570)

Samples:

- 9 Healthy Controls
- 16 Parkinson's Disease

---

## Methods

The analysis consisted of:

- Data preprocessing
- Differential expression analysis
- Welch's t-test
- Benjamini-Hochberg False Discovery Rate correction
- Volcano plot visualization
- Principal Component Analysis (PCA)
- Heatmap visualization
- Gene annotation
- Gene Ontology pathway enrichment using g:Profiler

---

## Results

Major findings include:

- Multiple genes were significantly differentially expressed after FDR correction.
- PCA showed partial separation between Parkinson's disease and control samples.
- Gene Ontology enrichment identified significant enrichment of:
  - Nucleoplasm
  - mRNA export from nucleus
  - Regulation of primary metabolic processes

---

## Figures

### Volcano Plot

(Add volcano_plot.png here)

### PCA

(Add PCA_plot.png here)

### Heatmap

(Add Parkinsons_heatmap.png here)

### Pathway Enrichment

(Add gProfiler_results.png here)

---

## Technologies

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Seaborn
- Scikit-learn
- g:Profiler

---

## Skills Demonstrated

- Bioinformatics
- Transcriptomics
- Statistical hypothesis testing
- Multiple testing correction
- Gene annotation
- Pathway enrichment
- Data visualization
- Scientific communication

---

## Future Work

Potential extensions include:

- Differential expression using limma
- Gene Set Enrichment Analysis (GSEA)
- Validation using independent datasets
- Single-cell RNA sequencing analysis
