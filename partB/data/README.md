# MidSem Part B Dataset Documentation

This directory contains the dataset components generated and used for Questions 2 and 3 of the **Adaptive Kernel Approximation** reproduction.

## Dataset Selection
The dataset is a **synthetic binary classification dataset** generated using the `sklearn.datasets.make_classification` utility. 
- **Total Samples:** 5,000  
- **Total Features:** 20 ($K=20$)
- **Informative Features:** 10
- **Redundant Features:** 5
- **Classes:** 2 (Binary labels mapped to $\{-1, 1\}$ to properly align with Support Vector Machine derivations).

## Justification
As discussed in `task 21.ipynb`, this dataset is highly appropriate for testing the *AdaptSVM* core algorithm. The paper targets computational bottlenecks arising from a large volume of Support Vectors in high-dimensional spaces. With 5,000 samples and 20 features, the standard RBF Kernel SVM naturally learns hundreds to thousands of non-linear support vectors. A feature dimension of $K=20$ is mathematically sufficient to guarantee "concentration of distances" (Assumption 1) and normally distributed angle variance (Assumption 2) required by the approximation integral in the paper.

## Directory Contents

| Filename | Description | Shape |
| :--- | :--- | :--- |
| `X_train.npy` | Standardized feature matrix for training the baseline standard SVC and clustering groups. | `(4000, 20)` |
| `y_train.npy` | Exact label vector containing `{-1, 1}` for the training set. | `(4000,)` |
| `X_test.npy` | Standardized feature matrix for validating the `AdaptSVM` prediction online logic. | `(1000, 20)` |
| `y_test.npy` | Exact label vector containing `{-1, 1}` for the test set. | `(1000,)` |
| `y_test_sub.npy` | Reduced label vector of the first 500 test points used to measure accuracy metrics rapidly. | `(500,)` |
| `orig_preds.npy` | Exact algebraic boundary baseline prediction (`-1` or `1`) for the test set subset, produced by the standard sklearn SVM loop. | `(500,)` |
| `orig_scores.npy`| Exact algebraic decision boundary raw continuous score from the baseline standard SVM. Used as the ground truth value for MSE measurements. | `(500,)` |
| `adapt_preds.npy`| Predicted labels (`-1` or `1`) utilizing the geometric clustering + numerical approximation with dynamic fallbacks reproducing Algorithm 1. | `(500,)` |
| `adapt_scores.npy`| Raw bounded expected score resulting from the integration layer surrogate algorithm. Compared against `orig_scores.npy` in scatter plots. | `(500,)` |