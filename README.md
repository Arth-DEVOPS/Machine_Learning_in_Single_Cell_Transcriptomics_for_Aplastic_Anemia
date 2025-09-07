# Biologically-Guided Active Learning for Aplastic Anemia Transcriptomics

This project applies and benchmarks active learning strategies for classifying single-cell transcriptomic data from aplastic anemia (AA) patients and healthy donors. It also investigates the biological relevance of machine-selected genes using differential expression analysis.

## Motivation

Aplastic anemia is a rare bone marrow failure disorder where diagnostic data is limited. This project explores how active learning can reduce the need for expensive labels while maintaining high classification accuracy using single-cell RNA-seq data from hematopoietic stem and progenitor cells (HSPCs) and T cells.

## Methods Implemented

### Active Learning Strategies
- Passive Learning (Random Sampling) – Baseline
- Uncertainty Sampling
- Query by Committee (QBC)
- Fuzzy k-Nearest Neighbors (Fuzzy kNN)
- QUIRE (Querying Informative and Representative Examples)
- Bayesian Neural Networks (MC Dropout)

### Biological Validation
- Differential Expression Analysis using MAST
- Comparison of top features from ML vs DE
- Visualization of log2 fold changes and feature overlaps

## Key Results
- All active learning strategies achieved 94–96% test accuracy with ~40% fewer labeled samples compared to passive learning.
- Active learning identified subtle but informative gene sets (ribosomal & mitochondrial genes).
- Differential analysis uncovered inflammation-related genes (e.g., S100A8/A9) with no overlap with ML-selected genes.
- Highlighted the trade-off between statistical discrimination and biological relevance.

## Dataset

- Source: [GEO: GSE145668](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE145668)
- ~9,000 single-cell profiles (HSPCs + T cells)
- 17,282 genes per cell

## How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/active-learning-AA.git
   cd active-learning-AA
   ```

2. Set up your environment:
   ```bash
   pip install -r requirements.txt
   ```

3. Run notebooks in order:
   - `Project.ipynb`: Train and compare models
   - `DESeq.ipynb`: Biological validation using MAST

## Dependencies

- scikit-learn
- numpy, pandas
- seaborn, matplotlib
- torch
- scanpy (if extended to AnnData formats)
- statsmodels, MAST (via R or Python-R interface)


## Citation

If you use this work in your research, please cite:
> Banka et al., "Biologically-Guided Active Learning for Transcriptomic Classification of Aplastic Anemia", CMU, 2025.
