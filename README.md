# Predictive Analysis of Credit Card Defaults

## Project Overview

This project focuses on predicting whether a credit card client is likely to default on their payment using machine learning classification techniques.

The objective is to develop predictive models that can support credit risk assessment by identifying customers with a higher likelihood of default. The project applies data preprocessing, feature engineering, and classification algorithms to evaluate the effectiveness of different modelling approaches.

---

## Business Problem

Credit card default prediction is an important task in financial risk management. Traditional credit assessment methods classify customers based on historical information; however, predictive analytics can improve decision-making by identifying patterns associated with future payment defaults.

This project aims to answer:

**"Can customer demographic and payment behaviour data be used to accurately predict credit card default risk?"**

---

## Dataset Description

The dataset contains customer information including:

### Customer Demographics
- Gender (`SEX`)
- Education level (`EDUCATION`)
- Marital status (`MARRIAGE`)
- Age (`AGE`)

### Credit Information
- Credit limit (`LIMIT_BAL`)

### Payment History
- Monthly repayment status (`PAY_0` - `PAY_6`)

### Billing Information
- Monthly bill statement amounts (`BILL_AMT1` - `BILL_AMT6`)

### Previous Payments
- Previous payment amounts (`PAY_AMT1` - `PAY_AMT6`)

### Target Variable

`default payment next month`

- 0 = No default
- 1 = Default

---

## Data Preprocessing

The following data preparation steps were performed:

### 1. Data Cleaning
- Removed unnecessary identifier variable (`ID`)
- Investigated dataset structure and variable types
- Examined unique values in categorical variables

### 2. Missing Value Handling
Missing values were identified across multiple variables.

Treatment methods:
- Mean imputation for numerical variables
- Mode imputation for categorical variables

### 3. Feature Engineering
Categorical variables were transformed into machine learning compatible formats:

- Converted `SEX` into dummy variables
- Converted `MARRIAGE` into binary dummy variables:
  - Married
  - Single
  - Other

### 4. Category Standardisation
Inconsistent values in `EDUCATION` were cleaned by converting:

- 0 → 4
- 5 → 4
- 6 → 4

This ensured consistent category representation.

---

## Machine Learning Methodology

### Data Preparation

The dataset was divided into:

- Training data: 70%
- Testing data: 30%

The split was performed using:
- `random_state = 31`
- Stratified sampling to maintain target class proportions

Feature scaling was performed using:

- StandardScaler

to transform variables to mean zero and variance one.

---

## Models Implemented

Two classification models were developed:

### 1. Logistic Regression (Linear Classifier)

Logistic Regression was used as the linear classification approach.

Performance:

| Model | Training Accuracy | Testing Accuracy |
|---|---|---|
| Logistic Regression | 82.08% | 80.48% |

---

### 2. Decision Tree Classifier (Nonlinear Classifier)

A Decision Tree model was implemented to capture nonlinear relationships within the data.

Performance:

| Model | Training Accuracy | Testing Accuracy |
|---|---|---|
| Decision Tree | 99.98% | 70.95% |

---

## Model Evaluation and Findings

### Logistic Regression

- Achieved consistent training and testing performance.
- Demonstrated good generalisation to unseen data.
- Showed limited overfitting.

### Decision Tree

- Achieved almost perfect training accuracy.
- Testing accuracy decreased significantly.
- Indicates overfitting due to memorisation of training patterns.

---

## Final Recommendation

Based on model performance, **Logistic Regression is recommended as the preferred model** for credit card default prediction.

Although the Decision Tree achieved higher training accuracy, its poor testing performance indicates weaker generalisation. Logistic Regression provides a more reliable and stable prediction approach for real-world credit risk assessment.

---

## Tools and Technologies

Programming Language:
- Python

Libraries:
- Pandas
- NumPy
- Scikit-learn

Environment:
- Jupyter Notebook

Machine Learning Techniques:
- Data preprocessing
- Feature engineering
- Logistic Regression
- Decision Tree Classification
- Model evaluation

---

## Project Structure
