# dataminingfinal
B141 Data Mining - Telco customer churn prediction
# Telco Customer Churn for Data Mining Project

My data mining project for the B141 module. I use the Telco Customer Churn
dataset to find out which customers are most likely to cancel their service
(churn), and why, so the company can act to keep them.

## Dataset
Telco Customer Churn (Kaggle): https://www.kaggle.com/datasets/blastchar/telco-customer-churn
7,043 customers, 21 columns, target column `Churn` (Yes/No).

## What's in here
- `DataMiningFinal(2).ipynb` the full project notebook (runs top to bottom)
- `B141 Data Mining - Luis Intriago.pdf`  the written report

## What the project does
1. Load and explore the data
2. Clean it (fix TotalCharges, drop the ID column, encode the rest)
3. EDA for charts of churn by contract, tenure and monthly charges
4. Modeling a random forest classifier with balanced class weights
5. Evaluate the accuracy, precision, recall, F1 and ROC-AUC (-0.82)
6. Feature importance for what drives churn the most
7. Clustering with K-Means to group customers into segments by churn risk
8. Conclusions and business recommendations

## How to run
Open the notebook in Google Colab or Jupyter and run all cells from top to
bottom. The dataset loads automatically from its public URL.

## Main findings
- New customers and customers with high charges churn the most.
- Month-to-month customers churn far more than those on longer contracts.
- K-Means showed the highest-risk group clearly: new customers who already
  pay high monthly charges because almost half of them churn.
