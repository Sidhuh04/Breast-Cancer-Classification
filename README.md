# Breast-Cancer-Classification
# Breast Cancer Classification Using Machine Learning

## Project Overview
This project focuses on building and evaluating supervised machine learning classification models to predict whether a breast tumor is **Malignant or Benign** using the Breast Cancer Wisconsin dataset.

The main objective is to compare different classification algorithms and identify the model that provides the best predictive performance.

## Dataset
- **Dataset:** Breast Cancer Wisconsin Dataset
- **Source:** Scikit-learn (`sklearn.datasets`)
- **Total Records:** 569
- **Features:** 30 numerical features
- **Target Variable:** Diagnosis
  - `0` – Malignant
  - `1` – Benign

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. **Data Collection:** Loaded the Breast Cancer Wisconsin dataset using Scikit-learn.
2. **Data Exploration:** Examined dataset structure, feature information, and target distribution.
3. **Data Preprocessing:** Checked for missing values and handled preprocessing.
4. **Feature and Target Separation:** Separated independent variables and the target variable.
5. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data using stratification.
6. **Feature Scaling:** Applied StandardScaler to standardize numerical features.
7. **Model Building:** Implemented five supervised classification algorithms.
8. **Model Evaluation:** Evaluated the models using multiple performance metrics.
9. **Performance Comparison:** Compared the algorithms using tables and visualizations.

## Machine Learning Algorithms Implemented

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree Classifier
4. Random Forest Classifier
5. Support Vector Machine (SVM)

## Evaluation Metrics

The models were evaluated using:

- **Accuracy:** Overall correctness of predictions.
- **Precision:** Correct positive predictions out of all positive predictions.
- **Recall:** Ability to identify actual positive cases.
- **F1-Score:** Balance between precision and recall.
- **Confusion Matrix:** Shows correct and incorrect classifications.
- **ROC-AUC Score:** Measures the ability to distinguish between the two classes.

## Results and Performance Comparison

The performance of all five classification algorithms was compared using accuracy, precision, recall, F1-score, and ROC-AUC.

The best-performing model was identified based on the evaluation results, with particular attention to recall for the malignant class.

*Note: Actual model scores and the best-performing algorithm should be added after completing the evaluation.*

## Key Learnings

- Understanding supervised machine learning classification.
- Performing data preprocessing and feature scaling.
- Implementing multiple classification algorithms.
- Evaluating models using different classification metrics.
- Comparing model performance through visualizations.
- Understanding the importance of recall in medical classification problems.

## Conclusion

This project provided practical experience in applying supervised machine learning algorithms to a real-world medical classification dataset.

By comparing five different classification techniques, the project demonstrates how different models can perform differently on the same dataset and why selecting an appropriate evaluation metric is important.

**Disclaimer:** This project is for educational purposes only and is not intended for clinical diagnosis or medical decision-making.
