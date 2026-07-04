# AI Assignment 15: Loan Default Prediction Using Machine Learning

## Project Overview

This project develops a machine learning solution to predict whether a borrower is likely to default on a loan. The project follows a complete machine learning workflow, including data exploration, preprocessing, feature engineering, model development, explainability, fairness evaluation, and ethical considerations.

The goal is to help financial institutions identify high-risk borrowers while improving transparency and responsible AI practices.

---

## Dataset

**Dataset:** Bank Loan Dataset (`bank-loan.csv`)

The dataset contains customer demographic and financial information, including:

- Age
- Education Level
- Employment Years
- Address Years
- Income
- Debt-to-Income Ratio
- Credit Card Debt
- Other Debt
- Loan Default (Target Variable)

---

## Project Workflow

### Task 1 – Data Analysis and Cleaning

- Loaded the dataset
- Explored dataset structure
- Generated summary statistics
- Performed Exploratory Data Analysis (EDA)
- Visualized feature distributions
- Checked duplicate records
- Handled missing values
- Prepared the dataset for modeling

---

### Task 2 – Feature Engineering

Created two new features:

- **Total Debt**
- **Income per Employment Year**

Additional steps:

- Preserved the original dataset before scaling
- Standardized numerical features using StandardScaler

---

### Task 3 – Model Building and Evaluation

Built a Random Forest Classifier.

Model evaluation included:

- Accuracy
- Confusion Matrix
- Classification Report
- Feature Importance Analysis

---

### Task 4 – Explainability and Fairness Analysis

Used SHAP to explain model predictions.

Performed fairness analysis across different age groups to evaluate model consistency and identify potential bias.

---

### Task 5 – Ethical Considerations

Prepared a separate ethical considerations report discussing:

- Fairness
- Privacy
- Transparency
- Recommendations for reducing bias
- Responsible AI practices

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SHAP

---

## Project Structure

```
AI_Assignment_15/
│
├── Assignment_15_Loan_Default_Prediction.ipynb
├── Assignment_15_Loan_Default_Prediction.pdf
├── Ethical_Considerations_Report.pdf
├── README.md
└── bank-loan.csv
```

---

## Machine Learning Model

**Algorithm:**

- Random Forest Classifier

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Feature Importance
- SHAP Explainability

---

## Key Findings

- Debt-to-Income Ratio was the most influential feature for predicting loan default.
- Feature engineering improved the dataset by creating meaningful financial indicators.
- SHAP improved model transparency by explaining prediction decisions.
- Fairness analysis showed slight performance differences across age groups, highlighting the importance of continuous bias monitoring.

---

## Author

**Mohammed Harkan**

Business Intelligence Analyst Student

Bachelor of Business Administration