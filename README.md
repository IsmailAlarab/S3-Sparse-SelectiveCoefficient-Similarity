# Sparse-Selective Similarity ($S_3$)

Official code repository accompanying the paper:  
**"Sparse-Selective Coefficient Similarity in Logistic Regression: Effects on Feature Balance and Local Explanations"**  
*Ismail Alarab, Mohammad Naiseh, and Simant Prakoonwit*

---

## Overview

**Sparse-Selective Similarity ($S_3$)** is a regularisation penalty designed to reduce differences between dominant coefficients in a sparse logistic regression model.

### $S_3$ Regularisation Penalty

$$
\boxed{R_{S_3}(\beta) = \sum_{\substack{i < j \\ i,j \in A}} \lvert \beta_i - \beta_j \rvert}
$$

### Active Coefficient Set

$$
\boxed{A = \Big\lbrace j : \frac{\lvert \beta_j \rvert}{\sum_k \lvert \beta_k \rvert} > \tau \Big\rbrace}
$$


The included Jupyter notebook provides the complete $S_3$ implementation, matched-control baselines, and the evaluation pipeline across eight binary tabular datasets (measuring coefficient balance, prediction variability under feature perturbation, SHAP stability, comprehensiveness, and sufficiency).

---

## Usage

Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook** and run all cells to reproduce the experiments and statistical results.
