# 🏦 Bank GoodCredit - Credit Risk Prediction
## Rubiex-AI Company Internship Project | Machine Learning | Banking Risk Analytics

> End-to-End Machine Learning project developed during my **AI Internship at Rubiex-AI Company** to predict customer credit risk using banking data.

---

# 📌 Overview

Financial institutions face significant losses due to customer loan defaults. Early identification of high-risk customers enables banks to make informed lending decisions and reduce financial risk.

This project develops a supervised Machine Learning model that predicts whether a customer has a **Good Credit History** or a **Bad Credit History** based on historical banking information.

The project was completed as part of my **Rubiex-AI Company Internship**, demonstrating the complete Machine Learning lifecycle—from data preprocessing to model evaluation.

---

# 🏢 Internship Information

**Company:** Rubiex-AI Company

**Internship Domain:** Artificial Intelligence & Machine Learning

**Project Title:**
Bank GoodCredit – Credit Risk Prediction

**Project Type:**
Machine Learning Classification

**Industry Domain:**
Banking & Financial Risk Analytics

---

# 🎯 Business Problem

Banks need an intelligent system capable of identifying customers who are likely to default before approving loans or credit cards.

The objective is to classify customers into:

| Bad_label | Description |
|-----------|-------------|
| 0 | Good Credit History |
| 1 | Bad Credit History (30+ Days Past Due) |

The business objective is to improve customer creditworthiness prediction while minimizing default risk. The project also evaluates performance using **Gini Score**

---

# 📂 Dataset Description

The project uses three banking datasets:

### Customer Account Dataset
Contains historical account information including:

- Account Type
- High Credit Amount
- Current Balance
- Credit Limit
- Cash Limit
- Payment History
- Interest Rate
- Amount Past Due
- Actual Payment Amount

---

### Customer Enquiry Dataset

Contains customer enquiry information such as:

- Enquiry Purpose
- Enquiry Amount
- Enquiry Date

---

### Customer Demographics Dataset

Contains:

- Customer demographic information
- Anonymized features (Feature_1 to Feature_79)
- Target variable (Bad_label)

---

# 🎯 Project Objectives

- Understand customer financial behaviour.
- Perform comprehensive Exploratory Data Analysis.
- Clean and preprocess banking data.
- Handle missing values and class imbalance.
- Engineer meaningful customer-level features.
- Train multiple Machine Learning models.
- Compare model performance.
- Evaluate using banking risk metrics.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- SQLAlchemy
- MySQL
- Jupyter Notebook

---

# 🔄 Machine Learning Workflow

```
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
Data Preprocessing
        │
        ▼
Handling Class Imbalance
        │
        ▼
Train-Test Split
        │
        ▼
Model Training
        │
        ▼
Model Evaluation
        │
        ▼
Credit Risk Prediction
```

---

# 📊 Exploratory Data Analysis

Performed analysis including:

- Dataset Overview
- Missing Value Analysis
- Duplicate Record Analysis
- Statistical Summary
- Outlier Detection
- Feature Distribution
- Correlation Analysis
- Univariate Analysis
- Bivariate Analysis
- Target Class Distribution

---

# ⚙️ Data Preprocessing

The following preprocessing techniques were applied:

- Missing Value Imputation
- Duplicate Removal
- Date Feature Processing
- Feature Encoding
- Standardization (StandardScaler)
- Class Imbalance Handling
- Train-Test Split

---

# 🧠 Feature Engineering

Feature engineering was performed by combining customer account and enquiry information to derive meaningful customer-level indicators, including:

- Credit Utilization Ratio
- Current Balance / Credit Limit Ratio
- Payment Behaviour Features
- Account Age
- Enquiry Frequency
- Enquiry Recency
- Payment Delay Indicators

These engineered features improve model performance and customer risk prediction.

---

# 🤖 Machine Learning Models

The following classification models were developed:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier

Each model was trained and compared to identify the most suitable algorithm for credit risk prediction.

---

# 📈 Model Evaluation

Performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve
- Gini Score
---

# 🚀 Getting Started

Clone the repository

```bash
git clone https://github.com/Manojg14/credit-risk-prediction-for-bank-goodcredit-using-machine-learning.git
```

Navigate to the project

```bash
cd credit-risk-prediction-for-bank-goodcredit-using-machine-learning
```
Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 💼 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning
- Classification
- Imbalanced Data Handling
- Model Evaluation
- Banking Risk Analytics
- Python Programming

---

# 🚀 Future Improvements

- Hyperparameter Optimization
- XGBoost
- LightGBM
- CatBoost
- Explainable AI (SHAP)
- Streamlit Dashboard
- FastAPI Deployment
- Real-Time Credit Risk Prediction API

---

# 👨‍💻 Author

## Manoj G

AI Engineer | Machine Learning Engineer | Python Developer

**GitHub:** https://github.com/Manojg14

**LinkedIn:** https://www.linkedin.com/in/manoj-g141203/

---

# 🙏 Acknowledgements

This project was completed during my **AI Internship at Rubiex-AI** as an end-to-end Machine Learning implementation.

The business problem and banking dataset are based on the **Bank GoodCredit Credit Risk Prediction** case study used for educational and project-based learning. The original case study defines the business objective of predicting customer creditworthiness (`Bad_label`) using customer account, enquiry, and demographic data.

---
