# Customer Churn Prediction

## Overview
This project analyzes customer churn behavior and builds machine learning models to identify customers at risk of leaving.

The goal is to support customer retention strategies through exploratory analysis, predictive modeling, and business-oriented insights.

---

## Business Problem
Customer churn directly impacts revenue, customer lifetime value, and growth.

Companies need to detect high-risk customers early in order to:
- Reduce revenue loss
- Improve customer retention
- Prioritize customer success actions
- Support targeted marketing campaigns

---

## Dataset
This project uses a Telco Customer Churn dataset containing customer demographics, service usage, billing information, contract type, and churn status.

Target variable:
- `Churn`

---

## Exploratory Analysis

### Customer Churn Distribution
![Churn Distribution](images/churn_distribution.png)

### Churn Rate by Contract Type
![Churn by Contract](images/churn_by_contract.png)

Initial analysis suggests that churn behavior varies across customer segments, especially by contract type, tenure, and monthly charges.

---

## Machine Learning Model

Two models were tested:
- Logistic Regression
- Random Forest Classifier

The Random Forest model achieved a ROC AUC of approximately **0.82**, showing solid predictive capability for identifying churn risk.

### Random Forest ROC Curve
![Random Forest ROC Curve](images/random_forest_roc_curve.png)

---

## Key Insights
- Month-to-month contract customers show higher churn risk.
- Customers with lower tenure tend to churn more frequently.
- Monthly charges appear to be associated with churn behavior.
- Predictive models can help prioritize retention campaigns.

---

## Business Impact
This project can support:
- Customer retention campaigns
- Churn risk scoring
- Customer success prioritization
- Revenue protection initiatives
- Data-driven marketing segmentation

---

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Project Structure

```text
customer-churn-prediction/
├── notebooks/
├── data/
├── sql/
├── images/
├── README.md
└── requirements.txt
```

---

## Next Steps

- Add feature importance analysis
- Tune model hyperparameters
- Build churn risk scoring output
- Create Power BI dashboard
- Deploy model as a simple API or batch scoring pipeline

---

## Author

Alfredo Kaleniuszka  
Senior Data Analyst / Analytics Engineer  

- LinkedIn: https://www.linkedin.com/in/alfredo-kaleniuszka  
- GitHub: https://github.com/akaleniuszka  
- Website: https://alfredokaleniuszka.com