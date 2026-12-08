# 📊 Oasis Infobyte Data Analytics Internship

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 👩‍💻 Internship Overview

This repository contains the projects completed as part of the **Oasis Infobyte Data Analytics Internship**.

The internship focuses on developing practical skills in data analysis, data visualization, statistical exploration, and machine learning using Python.

Three projects were completed, covering retail sales analysis, customer segmentation, and credit card fraud detection.

---

## 📂 Projects

### 🛍️ Task 1 – Retail Sales Analytics

**Objective:** Analyze retail sales data to identify purchasing patterns, customer behavior, product performance, and business insights.

**Dataset Information:**
- 10,000 records
- 26 features
- Data period: January 2023 – December 2024

**Technologies Used:**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

**Key Activities:**
- Data loading and cleaning
- Exploratory Data Analysis (EDA)
- Customer and product analysis
- Sales trend visualization
- Correlation analysis
- Business insights generation

**Key Findings:**
- Quantity and purchase amount showed a positive correlation of approximately 0.37.
- Delivery time and review rating showed a negative correlation of approximately -0.33.
- Age and purchase amount showed almost no correlation.
- Footwear had a return rate of 19.09%.
- Clothing had a return rate of 18.80%.
- Accessories had a return rate of 10.12%.

**Project Folder:** `OIBSIP_Task1_Retail_Sales_EDA/`

---

### 👥 Task 2 – Customer Segmentation

**Objective:** Segment customers based on purchasing behavior using RFM analysis and K-Means clustering.

**Dataset:** Online Retail Dataset

**Dataset Information:**
- Original records: 541,909
- Features: 8
- Missing values, duplicate records, cancelled invoices, and invalid transaction values were handled during preprocessing.

**Technologies Used:**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- K-Means Clustering

**Key Activities:**
- Data cleaning and preprocessing
- Missing value and duplicate handling
- RFM analysis (Recency, Frequency, Monetary)
- Data distribution analysis
- Elbow method
- K-Means clustering
- Customer segment evaluation

**Model Evaluation:**

The best silhouette score was obtained with K = 2.

| Number of Clusters | Silhouette Score |
|---|---:|
| K = 2 | 0.4328 |
| K = 3 | 0.3365 |
| K = 4 | 0.3375 |
| K = 5 | 0.3162 |

**Customer Segmentation Results:**

| Metric | Cluster 0 | Cluster 1 |
|---|---:|---:|
| Customers | 2,672 | 1,666 |
| Average Recency | 134.09 | 25.89 |
| Average Frequency | 1.67 | 8.44 |
| Average Monetary Value | 495.59 | 4,539.60 |
| Revenue Contribution | 14.9% | 85.1% |

**Key Findings:**
- Cluster 0 represents relatively less frequent and less recent customers.
- Cluster 1 represents more recent and frequent customers with higher average spending.
- Cluster 1 contributes approximately 85.1% of the revenue.
- RFM analysis helps businesses understand customer purchasing behavior and develop targeted marketing strategies.

**Project Folder:** `OIBSIP_Task2_Customer_Segmentation/`

---

### 💳 Task 3 – Credit Card Fraud Detection

**Objective:** Build machine learning models to identify fraudulent credit card transactions and compare their classification performance.

**Dataset:** European Credit Card Fraud Detection Dataset

**Dataset Information:**
- Original records: 284,807
- Records after duplicate removal: 283,726
- Input features: 30
- Target variable: Class (0 = Genuine, 1 = Fraud)

**Technologies Used:**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Random Forest Classifier

**Key Activities:**
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Class imbalance analysis
- Feature scaling
- Train-test splitting
- Logistic Regression model development
- Random Forest model development
- Confusion matrix analysis
- Precision, Recall, and F1-score comparison
- Feature importance and coefficient analysis

**Model Performance Comparison:**

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 5.62% | 94.52% |
| Recall | 87.37% | 72.63% |
| F1-score | 10.57% | 82.14% |

**Key Findings:**
- Logistic Regression achieved higher fraud recall but generated many false positives.
- Random Forest achieved higher fraud precision and F1-score.
- Random Forest produced only 4 false positives compared with 1,393 for Logistic Regression.
- Precision and Recall are particularly important for evaluating fraud detection models.
- The project also explores how streaming systems and parallel model serving could support large-scale transaction processing.

**Project Folder:** `OIBSIP_Task3_Credit_Card_Fraud_Detection/`

---

## 🧰 Overall Tools and Technologies

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

---

## 📈 Skills Developed

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Analysis
- Customer Segmentation
- RFM Analysis
- K-Means Clustering
- Classification Algorithms
- Model Evaluation
- Feature Importance Analysis
- Business Insight Generation
- Git and GitHub

---

## 📁 Repository Structure

```text
OIBSIP/
│
├── OIBSIP_Task1_Retail_Sales_EDA/
│   ├── Retail_Sales_EDA.ipynb
│   ├── customer_shopping_behavior.xlsx.xlsx
│   └── ...
│
├── OIBSIP_Task2_Customer_Segmentation/
│   ├── Customer_Segmentation.ipynb
│   ├── Online_Retail.xlsx
│   ├── assets/
│   └── ...
│
├── OIBSIP_Task3_Credit_Card_Fraud_Detection/
│   ├── Credit_Card_Fraud_Detection.ipynb
│   ├── creditcard.csv
│   ├── graphs/
│   └── README.md
│
└── README.md
```

*Note: Notebook, dataset, and asset filenames may differ from the examples above.*

---

## 🏁 Conclusion

The Oasis Infobyte Data Analytics Internship provided an opportunity to apply Python and data analytics concepts to real-world datasets.

Through these three projects, practical experience was gained in exploratory data analysis, customer behavior analysis, unsupervised learning, and fraud classification.

Each project demonstrates a different application of data analytics and machine learning, from extracting business insights to building predictive models.

---

## 👩‍💻 Author

**Priyanka Sunagar**

AI & Data Science Student

**GitHub:** [priyankasunagar](https://github.com/priyankasunagar)

**Repository:** [OIBSIP – Data Analytics Internship Projects](https://github.com/priyankasunagar/OIBSIP)

---

*Thank you to Oasis Infobyte for providing the opportunity to learn and work on practical data analytics projects.*
