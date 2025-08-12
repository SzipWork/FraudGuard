# FraudGuard
Predictive Modeling &amp; Strategic Insights for Financial Transaction Fraud Detection


## Project Overview
This project aims to develop a machine learning–based fraud detection system for a financial company. The dataset contains 6,362,620 transactions with 10 features, and the goal is to accurately identify fraudulent transactions while providing actionable insights for prevention.

The solution combines statistical analysis, machine learning models, and domain-driven rules to both detect and help mitigate fraud.

## Dataset
- File: **[Fraud Data.csv](https://drive.google.com/file/d/1JvR_R-Y2gMA1i8i0uDqkKbkpn0FhRCgl/view?usp=sharing)**

- Rows: 6,362,620

- Columns: 10

- Target Variable: Fraud flag (binary classification)

- Key features include:

- Transaction type (e.g., CASH_OUT, TRANSFER)

- Transaction amount

- Source and destination account balances

- Transaction timestamp

## Approach
> ### Data Preparation & Cleaning
- Handled missing values (imputation for small gaps, removal for irreparable rows)

- Outlier handling via capping/extreme value flags (important for fraud signals)

= Feature encoding for categorical variables

- Scaling of numerical features for certain algorithms

> ### Model Development
Multiple models were explored:

- Gaussian Naive Bayes (baseline)

- Logistic Regression

- Decision Tree & Random Forest

- KNN

- SVM

Best-performing models were selected based on recall and precision for fraud cases rather than accuracy (due to class imbalance).

> ### Model Evaluation
- Confusion Matrix

- Precision, Recall, F1-score

- Precision–Recall Curves

- Cross-validation scores


## Key Insights
- Fraudulent transactions often involve:

  - Large sudden transfers

  - Balance mismatches

  - Unusual transaction times

  - Repeated rapid transfers

- CASH_OUT and TRANSFER types are higher risk

- Certain account IDs show suspicious repeated patterns


## Recommended Prevention Strategies
- Real-time transaction scoring with instant blocking for high-risk cases

- Balance mismatch checks at transaction time

- Rate-limiting for repeated transfers

- Stronger authentication for high-value transactions

- Continuous feedback loop from fraud analysts to retrain the model

 ## Requirements
```pip install pandas numpy seaborn matplotlib plotly scikit-learn tensorflow```

