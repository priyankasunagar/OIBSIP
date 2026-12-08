# 💳 Credit Card Fraud Detection

### Oasis Infobyte Data Analytics Internship – Task 3

A Machine Learning project that identifies potentially fraudulent credit card transactions using classification algorithms. The project focuses on handling highly imbalanced transaction data, evaluating model performance, and understanding the factors that influence fraud predictions.

---

## 📌 Project Overview

Credit card fraud is a major challenge in the financial industry. Detecting fraudulent transactions accurately is essential to prevent financial losses and protect customers.

In this project, Exploratory Data Analysis (EDA), data preprocessing, and machine learning classification models are used to distinguish between genuine and fraudulent transactions.

Two machine learning algorithms are implemented and compared:

- Logistic Regression
- Random Forest Classifier

## 🎯 Objectives

- Analyze credit card transaction data.
- Understand the distribution of fraudulent and genuine transactions.
- Perform data cleaning and preprocessing.
- Handle class imbalance during model training.
- Build and evaluate classification models.
- Compare models using Precision, Recall, and F1-score.
- Identify important features influencing fraud predictions.
- Discuss scalability for real-world transaction processing.

## 📂 Dataset

**Dataset:** Credit Card Fraud Detection Dataset

**Source:** Kaggle – European Credit Card Fraud Detection

Dataset characteristics:

| Attribute | Details |
|---|---|
| Original records | 284,807 |
| Records after duplicate removal | 283,726 |
| Total features | 30 |
| Target variable | Class |
| Genuine transactions | 0 |
| Fraudulent transactions | 1 |

The dataset contains anonymized PCA-transformed features (`V1` to `V28`), along with transaction time and amount.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Exploratory Data Analysis

EDA was performed to understand transaction patterns, feature relationships, and differences between genuine and fraudulent transactions.

### 1. Feature Correlation

![Feature Correlation](graphs/feature_correlation.png)

### 2. Transaction Amount Distribution

![Transaction Amount Distribution](graphs/transaction_amount_distribution.png)

### 3. Transaction Amount by Class

![Amount by Class](graphs/amount_by_class.png)

### 4. Transaction Time Distribution

![Transaction Time Distribution](graphs/transaction_time_distribution.png)

### 5. Transaction Time by Class

![Time by Class](graphs/time_by_class.png)

## ⚙️ Methodology

The project follows these steps:

1. **Data Loading:** Imported the credit card transaction dataset using Pandas.
2. **Data Cleaning:** Checked missing values and removed duplicate records.
3. **Exploratory Data Analysis:** Studied transaction distributions and feature correlations.
4. **Feature and Target Separation:** Separated input features and the target variable (`Class`).
5. **Train-Test Split:** Divided the data into 80% training and 20% testing sets using stratification.
6. **Feature Scaling:** Applied StandardScaler to the `Time` and `Amount` columns.
7. **Model Building:** Trained Logistic Regression and Random Forest classifiers using class weighting.
8. **Model Evaluation:** Compared classification reports, confusion matrices, Precision, Recall, and F1-score.

## 🤖 Machine Learning Models

### 1. Logistic Regression

Logistic Regression was implemented as a baseline classification model. Class weighting was used to account for the imbalance between genuine and fraudulent transactions.

![Logistic Regression Confusion Matrix](graphs/logistic_regression_confusion_matrix.png)

### 2. Random Forest Classifier

Random Forest combines multiple decision trees to improve classification performance. It was trained using 100 estimators and balanced class weights.

![Random Forest Confusion Matrix](graphs/random_forest_confusion_matrix.png)

## 📊 Model Performance Comparison

The models were evaluated using fraud-class Precision, Recall, and F1-score.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 5.62% | 94.52% |
| Recall | 87.37% | 72.63% |
| F1-score | 10.57% | 82.14% |

![Model Performance Comparison](graphs/model_performance_comparison.png)

### Key Observations

- Logistic Regression achieved higher fraud recall, identifying a larger proportion of fraudulent transactions.
- However, its low precision resulted in many genuine transactions being incorrectly flagged as fraud.
- Random Forest achieved significantly higher precision and F1-score.
- Random Forest produced only 4 false positives, compared with 1,393 for Logistic Regression.

**Best-performing model:** Random Forest based on the fraud-class F1-score and precision.

## 📈 Important Evaluation Metrics

Fraud detection involves highly imbalanced data, so accuracy alone can be misleading.

- **Precision:** Measures how many transactions predicted as fraudulent are actually fraudulent.
- **Recall:** Measures how many actual fraudulent transactions are successfully detected.
- **F1-score:** Balances precision and recall.
- **PR-AUC:** Evaluates precision-recall performance across different classification thresholds.

Both precision and recall are important because missed fraud can cause financial losses, while false alarms can inconvenience genuine customers.

## 🔎 Feature Importance and Coefficient Analysis

Feature importance from Random Forest can help identify which input variables contribute most to model predictions.

Logistic Regression coefficients indicate whether a feature pushes the prediction towards or away from the fraud class.

Since `V1` to `V28` are anonymized PCA-transformed features, their original real-world meanings cannot be directly identified.

## 🚀 Scalability and Real-World Applications

The proposed system can be extended to process millions of transactions per hour using:

- **Apache Kafka:** For continuous transaction streaming.
- **FastAPI:** For exposing the trained model through an API.
- **Parallel Processing:** For handling multiple predictions concurrently.
- **Horizontal Scaling:** For increasing the number of model-serving instances.
- **Monitoring:** For tracking prediction speed, false alarms, and fraud detection performance.

Actual production capacity would require deployment and load testing.

## 💡 Key Findings

- The dataset contains a severe imbalance between genuine and fraudulent transactions.
- Removing duplicates reduced the dataset to 283,726 records.
- Logistic Regression achieved 87.37% fraud recall.
- Random Forest achieved 94.52% fraud precision and an 82.14% fraud F1-score.
- Random Forest provided a better balance between precision and recall for this experiment.

## ⚠️ Limitations

- The dataset contains anonymized PCA features.
- The models were evaluated on a historical dataset.
- No live banking transaction integration was implemented.
- Production scalability has not yet been benchmarked.
- Fraud patterns can change over time, requiring continuous monitoring and model updates.

## 🏁 Conclusion

This project demonstrates how machine learning can be applied to credit card fraud detection. By comparing Logistic Regression and Random Forest, the project highlights the importance of selecting suitable evaluation metrics for imbalanced classification problems.

Random Forest achieved the strongest overall fraud-class F1-score in this experiment, making it the better-performing model among the two evaluated.

---

### 👩‍💻 Internship Project

**Organization:** Oasis Infobyte  
**Domain:** Data Analytics  
**Task:** Task 3 – Credit Card Fraud Detection  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

