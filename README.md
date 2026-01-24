# Iris Species Classification: Dimensionality Reduction Comparison

This project demonstrates a comparative study of different Dimensionality Reduction and Feature Selection techniques using the classic **Iris Dataset**. The goal is to evaluate how reducing the number of input variables affects the performance of a **Random Forest Classifier**.

## 📌 Project Overview

High-dimensional data can often lead to "the curse of dimensionality." This script explores three ways to reduce the Iris dataset from 4 features down to 2, comparing their impact on classification accuracy:

1. **Feature Selection (SelectKBest)**: Selecting the most statistically significant original features.
2. **PCA (Principal Component Analysis)**: Unsupervised linear transformation to capture maximum variance.
3. **LDA (Linear Discriminant Analysis)**: Supervised linear transformation focused on maximizing class separability.

## 🛠️ Tech Stack

* **Language**: Python
* **Machine Learning**: `scikit-learn`
* `RandomForestClassifier` (The primary learner)
* `StandardScaler` (Feature scaling)
* `PCA`, `LDA`, `SelectKBest` (Dimensionality reduction)


* **Data Analysis**: Pandas, NumPy

## 📊 Methodology & Results

The experiment reduced the data to 2 components/features and yielded the following accuracy results on the test set (30% split):

| Method | Accuracy | Key Finding |
| --- | --- | --- |
| **f_classif Selection** | **98%** | Identified **Petal Length** and **Petal Width** as the top features. |
| **LDA** | **98%** | Supervised reduction successfully maintained class boundaries. |
| **PCA** | **87%** | Lower accuracy because unsupervised variance doesn't always align with class labels. |

[Image comparing PCA vs LDA projections of the Iris dataset]

## 🚀 Key Workflow Steps

### 1. Feature Selection (SelectKBest)

Using the ANOVA F-value (`f_classif`), the system determined that **Petal** measurements are significantly more predictive of the species than **Sepal** measurements.

### 2. Principal Component Analysis (PCA)

PCA created two new orthogonal axes based on the highest variance in the data. While useful for visualization, the unsupervised nature led to a slight overlap between the "Versicolor" and "Virginica" species, resulting in lower accuracy.

### 3. Linear Discriminant Analysis (LDA)

Unlike PCA, LDA uses the class labels (`y`) during the transformation. It seeks to project the data in a way that maximizes the distance between the means of the three iris species while minimizing the variance within each species.

## 💻 How to Use

1. **Preprocessing**: The data is first standardized using `StandardScaler` to ensure features with larger scales don't dominate the transformations.
2. **Evaluation**: The `train_evaluate` helper function provides a consistent way to view the `classification_report`, showing Precision, Recall, and F1-Score for each iris species:
* Setosa (0)
* Versicolor (1)
* Virginica (2)



---

**Summary**: For the Iris dataset, **LDA** and **Raw Petal Feature Selection** are superior to PCA when the primary goal is classification accuracy.
