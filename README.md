# Student Academic Success Prediction

## Project Overview

This project aims to predict students’ academic outcomes using Machine Learning techniques.

The system classifies students into three academic outcome categories:

- **Graduate:** Students who successfully completed their studies.
- **Enrolled:** Students who are still continuing their studies.
- **Dropout:** Students who discontinued their studies.

## Project Objectives

- Analyze student academic data.
- Identify patterns related to academic performance.
- Build Machine Learning models to predict students’ academic outcomes.
- Compare the performance of different classification algorithms.

## Dataset Description

The project uses the **Predict Students’ Dropout and Academic Success** dataset from the UCI Machine Learning Repository.

- Number of records: 4,424 students.
- Number of features: 36.
- Target variable: `Target`.
- Number of classes: 3.

**Dataset Source:** UCI Machine Learning Repository.

## Machine Learning Algorithms

The project uses two classification algorithms:

1. Decision Tree
2. Random Forest

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- GitHub

## Project Workflow

1. Dataset Analysis and Exploratory Data Analysis (EDA).
2. Data Preprocessing.
3. Decision Tree Model Development.
4. Random Forest Model Development.
5. Model Evaluation and Comparison.

## Data Splitting

The dataset was divided into three subsets:

- **Training Set:** 70%
- **Validation Set:** 10%
- **Testing Set:** 20%

The Validation Set was used for model selection and hyperparameter tuning, while the Test Set was used for final model evaluation.

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Results

Both Decision Tree and Random Forest models were trained and evaluated.

Their performance was compared using evaluation metrics on the Test Set.

The project also includes:
- Classification Reports.
- Confusion Matrices.
- Feature Importance Analysis for Random Forest.
- Model Comparison Results.

## Repository Structure

```text
CS432-Student-Success-Prediction/
│
├── CS432_Project_Jupyter_Ready.ipynb
│
├── student_data_preprocessed.csv
├── student_features.csv
├── student_targets.csv
│
├── X_train.csv
├── y_train.csv
├── X_val.csv
├── y_val.csv
├── X_test.csv
├── y_test.csv
│
├── decision_tree_validation_results/
│
└── random_forest_results/
```

## Team Project

**Course:** CS432 – Artificial Intelligence

**Project Title:** Student Academic Success Prediction
