# Week 4 ML-MCC — Loan Approval Classification

This repository contains the solution for the **Week 4 ML-MCC** task (`Task 4.ipynb`) using `loan_data.csv`.

## Overview
- Exploratory data analysis and outlier cleaning (`person_age <= 100`, `person_emp_exp <= 60`)
- Feature engineering (interest amount, total repayment estimate, income after loan, and age ratios)
- Preprocessing with `ColumnTransformer` (`OrdinalEncoder`, `OneHotEncoder`, and `StandardScaler`)
- Classification models and evaluation using **Logistic Regression** and **KNN** (Manhattan distance, distance-weighted)
