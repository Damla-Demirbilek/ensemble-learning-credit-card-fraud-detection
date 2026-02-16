# Ensemble Learning for Credit Card Fraud Detection

This project presents an end-to-end machine learning pipeline for detecting fraudulent credit card transactions using **ensemble learning techniques**. The study focuses on handling extreme class imbalance and comparing multiple ensemble strategies to improve fraud detection performance.

## Project Objective

Credit card fraud detection is a highly imbalanced classification problem where fraudulent transactions represent a very small portion of all transactions. The main objectives of this project are:

- Handle extreme class imbalance effectively
- Compare ensemble learning methods (Bagging, Boosting, Stacking)
- Evaluate models with imbalance-sensitive metrics
- Identify the most effective strategy for fraud detection

## Dataset

- Credit Card Fraud Detection dataset
- Highly imbalanced class distribution (Fraud ≪ Normal)
- Features include anonymized components (e.g., V1–V28) plus `Time` and `Amount` (dataset-dependent)

## Methodology

### 1) Data Preprocessing
- Exploratory Data Analysis (EDA)
- Class distribution inspection
- Train/test split with stratification (recommended)
- Feature scaling where required (e.g., `Amount`)

### 2) Handling Class Imbalance
Depending on the implementation, the pipeline may include:
- Sampling-based approaches (e.g., oversampling/undersampling)
- Model-based handling (class weights, thresholding)
- Before vs After comparisons (if applicable)

### 3) Ensemble Learning Models
Models compared in this project may include:

- Random Forest (Bagging-based ensemble)
- AdaBoost (Boosting)
- Gradient Boosting
- Stacking Classifier (meta-learning / ensemble of models)

### 4) Evaluation Metrics
Accuracy can be misleading for fraud detection. Therefore, we emphasize:

- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC curve comparisons (and PR curve if available)

Special focus is placed on **Recall / F1 for the Fraud class**, since missing fraudulent transactions can be costly.

## Experimental Design

- Stratified splitting to preserve the fraud ratio
- Cross-model performance comparison
- Summary tables and visualizations (ROC curves / metric comparisons) included in the notebook

## Key Findings (High-Level)

- Ensemble methods typically outperform single baseline models on imbalanced fraud detection
- Boosting and stacking can improve minority-class detection performance
- Trade-offs between precision and recall are discussed using ROC/metric analysis

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Team Members

- Damla Demirbilek
- Rana Kaplan — GitHub: https://github.com/ranakaplann
- Zeynep Selin Buyruk — GitHub: https://github.com/ZeynepSelinBuyruk
- Ece Sude Öztürk

## Academic Context

This project was developed as the **Final Project** for the **Data Mining** course.
