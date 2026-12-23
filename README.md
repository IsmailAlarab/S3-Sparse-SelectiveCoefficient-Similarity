# Sparse-Selective Similarity (S₃)

Official code repository accompanying the paper:  
**"Sparse-Selective Coefficient Similarity in Logistic Regression: Effects on Feature Balance and Local Explanations"**  

---

## Overview

**Sparse-Selective Similarity (S₃)** is a regularisation penalty designed to reduce differences between dominant coefficients in a sparse logistic regression model.

### **S₃ Regularisation Penalty**

$$
\boxed{
R_{S_3}(\beta)
=
\sum_{\substack{i<j\\ i,j\in A}}
|\beta_i-\beta_j|
}
$$

### **Active Coefficient Set**

$$
\boxed{
A =
\left\{
j :
\frac{|\beta_j|}{\sum_k |\beta_k|}
>
\tau
\right\}
$$

---


## Usage

Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook** and run all cells to reproduce the experiments and statistical results.

