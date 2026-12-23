# Telco Customer Churn — EDA, Cleaning, Feature Engineering & Hypothesis Test

## Business Problem
A telecom company loses 1 in 4 customers. Who leaves, and why?
This project explores the data, cleans it, engineers features, and tests hypotheses — before any predictive model.

## Dataset
- Source: `WA_Fn-UseC_Telco-Customer-Churn.csv`
- Raw: 7,043 rows, 21 columns
- Clean: 7,032 rows, 21 columns + 3 engineered features = 24 columns
- Target: Churn — Yes 26.54%, No 73.46%

## Project Structure
data/
WA_Fn-UseC_Telco-Customer-Churn.csv
telco_churn_cleaned.csv
notebooks/
01_EDA_Cleaning_Feature_Engineering.ipynb
images/
churn_distribution.png
churn_by_contract.png
tenure_by_churn.png
report/
Telco_Customer_Churn_Report.pdf

## Key Findings
1. **Contract:** Month-to-month churn 42.71%, One year 11.27%, Two year 2.83%
2. **Tenure:** New (0-12 months) churn 47.68%, Loyal (49-72 months) churn 9.51%. Median tenure: No churn ~38 months, Yes churn ~10 months.
3. **InternetService:** Fiber optic churn 41.89%, DSL 18.96%, No internet 7.40%
4. **Services:** Customers who stay have 2.14 add-on services on average, churners have 1.77

## Cleaning
TotalCharges was text because of 11 blank values. All 11 had tenure = 0 (brand-new, not yet charged). Dropped 11 rows (0.16%). Converted TotalCharges to float64.

## Feature Engineering
- `Churn_Num`: Yes = 1, No = 0
- `TenureGroup`: 0-12 New, 13-24 Early, 25-48 Mid, 49-72 Loyal
- `TotalServices`: Count of 6 add-on services

## Hypothesis Test — H1
Chi-square test, Contract vs Churn:
Chi-square = 1,179.55, dof = 2, p-value = 7.3e-257 (< 0.05)
Reject null hypothesis. Contract significantly affects Churn.

## Conclusion
Highest risk: new, Month-to-month, Fiber optic customer with few services.
Recommendation: Offer 1-year / 2-year incentive in first 3 months, bundle 1-2 services, review Fiber optic onboarding / price / quality.

## Tools
Python, Pandas, Seaborn, Matplotlib, SciPy, Jupyter Notebook

## Author
Gangese Terkula Felix — AI/ML Engineer in Training | Fellow, Learn2Earn NG

