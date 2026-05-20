# Genomic Data Analysis: ML-Based Classification of Breast Cancer Molecular Markers

**Author:** Nguyen Phuc Minh Anh · Fulbright University Vietnam  
**GitHub:** [github.com/autumn0910](https://github.com/autumn0910)

---

## Overview

This project applies machine learning to classify breast cancer tumors using cellular morphology features derived from fine needle aspirate (FNA) images — a canonical problem in computational oncology. It also includes a protein sequence analysis component using BioPython, profiling the TP53 tumor suppressor protein.

## Contents

| Notebook | Description |
|---|---|
| `bioinformatics_svm.ipynb` | Full pipeline: EDA → protein analysis → SVM → ensemble methods |

## Methods

- **SVM with GridSearchCV** — hyperparameter tuning over kernel, C, gamma
- **Random Forest** — ensemble baseline
- **Voting Classifier** — soft-voting ensemble (SVM + RF)
- **BioPython / NCBI Entrez** — TP53 protein sequence fetch & amino acid composition profiling
- **Evaluation** — ROC-AUC, confusion matrix, classification report

## Key Results

| Model | AUC | Accuracy |
|---|---|---|
| SVM (tuned) | ~0.99 | ~98% |
| Random Forest | ~0.99 | ~97% |
| Voting Ensemble | ~0.99 | ~98% |

## Dataset

[Breast Cancer Wisconsin Diagnostic Dataset](https://scikit-learn.org/stable/datasets/toy_dataset.html#breast-cancer-dataset) — 569 samples, 30 features, 2 classes (malignant / benign).

## Next Steps

- Apply **Protein Language Models** (ESM-2, ProtTrans) for sequence-based property prediction
- Integrate real genomic variant data (TCGA, ClinVar) for disease risk modeling
- Explore **Graph Neural Networks** for protein-protein interaction mapping

## Setup

```bash
pip install biopython scikit-learn pandas matplotlib seaborn
```

Or open directly in Google Colab — all dependencies are installed in the first cell.

---

*Part of an ongoing exploration of deep learning applications in bioinformatics.*
