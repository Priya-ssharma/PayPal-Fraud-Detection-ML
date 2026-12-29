# PayPal Fraud Detection ML

## 1. Project Overview

This project focuses on building a Machine Learning-based fraud detection system to identify potentially fraudulent online transactions.

The objective is to analyse transaction patterns, handle imbalanced data, train classification models, and develop a risk-based decision system that can classify transactions as **Approve, Review, or Block**.

The project uses Python and Machine Learning techniques to explore how transaction behaviour and risk indicators can help detect suspicious activity.

## 2. Project Architecture & Workflow

The project follows an end-to-end Machine Learning workflow, starting from data exploration and preprocessing through model development, evaluation, and transaction risk scoring.

[![PayPal Fraud Detection ML Architecture](https://gitdiagram.com/priya-ssharma/paypal-fraud-detection-ml/diagram.png)](https://gitdiagram.com/priya-ssharma/paypal-fraud-detection-ml)

[View Interactive Project Architecture](https://gitdiagram.com/priya-ssharma/paypal-fraud-detection-ml)

## 3. Project Objectives

- Understand transaction patterns and identify potential fraud indicators.
- Explore and preprocess transaction data.
- Handle class imbalance in fraud detection.
- Build and compare multiple Machine Learning models.
- Evaluate model performance using appropriate classification metrics.
- Identify an effective decision threshold based on fraud detection costs.
- Analyse important features influencing fraud predictions.
- Develop a transaction risk scoring system.

## 4. Dataset

The project uses a transaction dataset containing genuine and fraudulent transaction records.

**Dataset features include:**

| Feature | Description |
|---|---|
| txn_id | Transaction identifier |
| hour | Transaction hour |
| day_of_week | Day of transaction |
| amount_usd | Transaction amount |
| merchant_category | Merchant category |
| payment_method | Payment method |
| device_type | Device used |
| is_new_device | Indicates a new device |
| account_age_days | Age of the account |
| txns_last_24h | Transactions in the last 24 hours |
| avg_amount_30d | Average transaction amount over 30 days |
| failed_logins_24h | Failed login attempts |
| distance_from_home_km | Distance from home |
| is_international | International transaction indicator |
| country_mismatch | Country mismatch indicator |
| fraud | Target variable |

**Target variable:** `fraud`

- `0` – Genuine transaction
- `1` – Fraudulent transaction

## 5. Project Workflow

The project is organised into the following 10 stages:

### 1. Problem Understanding and Dataset Exploration
- Define the fraud detection problem.
- Understand the dataset structure and features.
- Identify the target variable.

### 2. Exploratory Data Analysis
- Analyse genuine and fraudulent transactions.
- Explore transaction amounts and patterns.
- Study fraud trends across merchant categories, hours, and country mismatches.

### 3. Data Cleaning and Feature Engineering
- Handle duplicate records and missing values.
- Standardise categorical values.
- Create additional features to improve fraud detection.

### 4. Data Preprocessing and Pipeline
- Separate input features and target variable.
- Apply appropriate encoding and scaling.
- Create a stratified training and testing split.
- Build preprocessing pipelines.

### 5. Logistic Regression and Class Imbalance
- Build a Logistic Regression baseline model.
- Explore class weighting and oversampling.
- Understand the impact of imbalanced data and data leakage.

### 6. Advanced Models and Cross-Validation
- Implement Random Forest and Gradient Boosting.
- Compare model performance.
- Apply stratified cross-validation.

### 7. Hyperparameter Tuning
- Use GridSearchCV to identify suitable model parameters.
- Compare model performance after tuning.

### 8. Cost-Based Threshold Selection
- Evaluate precision and recall.
- Analyse the Precision-Recall curve.
- Select a decision threshold considering the cost of missed fraud and false alerts.

### 9. Feature Importance and Anomaly Detection
- Identify important features influencing model predictions.
- Apply Isolation Forest for anomaly detection.
- Compare anomaly detection with supervised classification.

### 10. Transaction Risk Scoring
- Develop a transaction scoring function.
- Assign risk-based decisions:
  - **Approve:** Low-risk transactions.
  - **Review:** Transactions requiring further verification.
  - **Block:** High-risk transactions.

## 6. Data Visualizations

The notebook includes visualisations to understand transaction behaviour and evaluate model performance, including:

- Fraud vs. genuine transaction distribution.
- Fraud patterns across merchant categories.
- Transaction activity by hour.
- Country mismatch analysis.
- Model performance comparison.
- Cross-validation performance.
- Hyperparameter comparison.
- Confusion matrix comparison.
- Precision-Recall analysis.
- Isolation Forest anomaly score distribution.
- Transaction risk action distribution.

## 7. Tools and Technologies

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Evaluation | Classification Report, Confusion Matrix, Precision, Recall, PR-AUC |
| Version Control | Git, GitHub |

## 8. Repository Structure

```text
PayPal-Fraud-Detection-ML/
│
├── PayPal_Fraud_Detection_ML_Final_Colab.ipynb
├── transactions_class.csv
└── README.md
```

## 9. How to Run

1. Clone or download this repository.
2. Open `PayPal_Fraud_Detection_ML_Final_Colab.ipynb` in Google Colab.
3. Upload `transactions_class.csv` when prompted by the notebook.
4. Run the notebook cells sequentially.
5. Review the data analysis, model evaluation, visualisations, and transaction risk scoring results.

## 10. Key Learning Outcomes

Through this project, I explored:

- End-to-end Machine Learning project development.
- Data cleaning and exploratory data analysis.
- Handling imbalanced classification datasets.
- Building preprocessing pipelines.
- Training and comparing classification models.
- Cross-validation and hyperparameter tuning.
- Precision-Recall analysis and threshold optimisation.
- Feature importance and anomaly detection.
- Developing a risk-based transaction decision system.

