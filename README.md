Predicting Employee Retention using Logistic Regression
📌 Project Overview

This project focuses on predicting employee retention using a Logistic Regression model. The goal is to identify employees who are likely to stay or leave an organization based on demographic, job-related, compensation, and work-environment factors. The insights from this analysis can help HR teams design proactive retention strategies.

🧠 Business Objective

A mid-sized technology company wants to improve workforce stability by understanding the key drivers of employee retention. This project provides a data-driven solution to predict retention and uncover factors influencing employee loyalty.

📊 Dataset Description

The dataset contains employee-level information including:

Demographics (Age, Gender, Marital Status, Education)

Job details (Job Role, Job Level, Performance Rating)

Compensation & benefits (Monthly Income, Promotions)

Work environment (Overtime, Work-Life Balance, Remote Work)

Organizational factors (Company Size, Reputation, Innovation Opportunities)

Target Variable:

Attrition (Whether the employee left the company)

⚙️ Methodology

Data Understanding & Cleaning

Exploratory Data Analysis (EDA)

Feature Engineering (Dummy Variables & Scaling)

Feature Selection using Recursive Feature Elimination (RFE)

Logistic Regression Model Building (Statsmodels)

Model Evaluation using:

Accuracy

Sensitivity & Specificity

Precision & Recall

ROC & Precision-Recall Curves

Optimal Cutoff Selection

Validation Set Evaluation

📈 Key Outcomes

Identified key factors influencing employee retention

Improved model performance using optimal probability cutoff

Built an interpretable model suitable for business decision-making

Delivered actionable HR insights for reducing attrition

🛠️ Tools & Technologies

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Statsmodels

📁 Repository Structure
Predicting_Employee_Retention/
│
├── Predicting_Employee_Retention.ipynb   # Complete analysis & modeling
├── Predicting_Employee_Retention_Report.pdf
├── Employee_data.csv
└── README.md
