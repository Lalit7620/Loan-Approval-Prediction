# CreditWise: Loan Approval Prediction

## Overview

This project predicts whether a loan application will be approved or rejected based on applicant financial, demographic, and credit-related information.

The project covers the complete Machine Learning workflow, including:

- Data Cleaning
- Missing Value Handling
- Exploratory Data Analysis (EDA)
- Feature Encoding
- Feature Scaling
- Model Training
- Hyperparameter Tuning
- Model Evaluation

---

## Problem Statement

Financial institutions receive a large number of loan applications every day. Manual verification can be time-consuming, inconsistent, and prone to human bias.

The goal of this project is to build a Machine Learning model that can assist in predicting loan approval decisions using applicant information such as income, credit score, savings, employment status, and loan details.

---

## Dataset Features

Some important features used in this project:

- Applicant Income
- Coapplicant Income
- Age
- Credit Score
- Existing Loans
- DTI Ratio
- Savings
- Collateral Value
- Loan Amount
- Loan Term
- Employment Status
- Marital Status
- Property Area
- Education Level

### Target Variable

- Loan Approved
  - 1 = Approved
  - 0 = Rejected

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Machine Learning Workflow

1. Data Preprocessing
2. Missing Value Handling
3. Exploratory Data Analysis (EDA)
4. One-Hot Encoding
5. Feature Scaling
6. Train-Test Split
7. Model Training
8. Hyperparameter Tuning
9. Model Evaluation

---
## Models Used

The following classification algorithms were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

The models were compared using evaluation metrics such as Accuracy, Precision, Recall, and F1-Score.

---

## Results

After comparing all models, Gaussian Naive Bayes achieved the best Precision score and was selected as the best-performing model for this project.

## Project Structure

```text
.
├── credit_wise.ipynb
├── loan_approval_data.csv
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/Lalit7620/Loan-Approval-Prediction.git

cd Loan-Approval-Prediction

pip install -r requirements.txt
```

Open:

```bash
jupyter notebook
```

and run `credit_wise.ipynb`.

---

## Author

Lalit Sahoo
