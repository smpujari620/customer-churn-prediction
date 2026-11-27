# Customer Churn Prediction

An end-to-end Machine Learning project that predicts customer churn and identifies the key factors driving customers to leave.

## Dataset
- **Dataset:** Telco Customer Churn dataset (~7,043 rows)
- **Target:** `Churn` (whether a customer stayed or left)

## Approach & Models
- Cleaned missing values, converted target/categorical features, and used an 80/20 stratified train-test split
- Trained and compared **Logistic Regression** and **Random Forest** models
- Evaluated using accuracy, ROC-AUC, and classification metrics

## Key Findings
- `TotalCharges`, `tenure`, and `MonthlyCharges` rank among the top features driving churn in the Random Forest model.

![Top 10 Features Driving Customer Churn](feature_importance.png)

## How to Run
1. Open `customer_churn_prediction.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells in order to reproduce preprocessing, training, evaluation, and the feature importance chart.
  
