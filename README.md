# Loan-Approval-Prediction-with-WoE-IV-Analysis

## 📌 Project Overview
This project aims to automate the loan approval process by predicting the likelihood of a loan being approved or rejected based on customer financial data. Using a dataset of over 4,000 loan applications, I implemented a machine learning pipeline that follows the risk assessment standards used by Indian NBFCs and banks.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn
* **Visualization:** Matplotlib, Seaborn
* **Model:** Logistic Regression

## 📊 Key Features & Methodology
1. **Exploratory Data Analysis (EDA):** Visualized the critical relationship between **CIBIL Scores** and loan approval status.
2. **Feature Engineering (WoE & IV):** * Applied **Weight of Evidence (WoE)** to transform continuous and categorical variables into a linear scale.
   * Used **Information Value (IV)** to determine the predictive power of features, identifying the CIBIL score as a "Strong Predictor."
3. **Modeling:** Developed a **Logistic Regression** model, which is the industry baseline for credit scoring due to its interpretability.
4. **Evaluation:** Measured performance using Accuracy, Confusion Matrix, and Precision-Recall metrics to ensure a balance between approving loans and minimizing default risk.

## 🚀 Results
* The model achieved a high accuracy in predicting loan status.
* Successfully identified key drivers of creditworthiness: CIBIL Score, Income Level, and Loan-to-Income Ratio.

## 📂 How to Run
1. Clone the repository.
2. Ensure you have `loan_approval_dataset.csv` in the root folder.
3. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
4. Run the script: `python main.py`
