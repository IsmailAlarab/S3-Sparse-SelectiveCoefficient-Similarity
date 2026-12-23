# Sparse-Selective Similarity (S₃)

Official code repository accompanying the paper:  
**"Sparse-Selective Coefficient Similarity in Logistic Regression: Effects on Feature Balance and Local Explanations"**  

---

---

## Overview

**Sparse-Selective Similarity (S₃)** is a regularisation penalty designed to reduce differences between dominant coefficients in a sparse logistic regression model:

```math
\(R_{S_3}(\beta) = \sum_{i < j;\, i,j \in A} \vert{}\beta_i - \beta_j\vert{}, \quad A = \left\{ j \;\middle\vert{}\; \frac{\vert{}\beta_j\vert{}}{\sum_k \vert{}\beta_k\vert{}} > \tau \right\} \%\%\)MAGIT_PARSER_PROTECT%%```

The included Jupyter notebook contains the S₃ penalty implementation, matched-control baselines, and the full evaluation pipeline across eight binary tabular datasets (coefficient concentration, prediction variability under feature perturbation, SHAP stability, comprehensiveness, and sufficiency).

---

## Usage

Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook** and run all cells to reproduce the experiments and statistical results.

