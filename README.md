# Sparse-Selective Similarity (S₃)

Official code repository accompanying the paper:  
**"Sparse-Selective Coefficient Similarity in Logistic Regression: Effects on Feature Balance and Local Explanations"**  

---



## Overview

**Sparse-Selective Similarity (S₃)** is a regularisation penalty designed to reduce differences between dominant coefficients in a sparse logistic regression model:

$$
R_{S_3}(\beta) = \sum_{i < j;\, i,j \in A} \lvert \beta_i - \beta_j \rvert, \quad A = \left\{ j \;\middle\vert\; \frac{\lvert \beta_j \rvert}{\sum_k \lvert \beta_k \rvert} > \tau \right\}
$$

The included Jupyter notebook contains the S₃ penalty implementation, matched-control baselines, and the full evaluation pipeline across eight binary tabular datasets (coefficient concentration, prediction variability under feature perturbation, SHAP stability, comprehensiveness, and sufficiency).

---


## Usage

Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook** and run all cells to reproduce the experiments and statistical results.

