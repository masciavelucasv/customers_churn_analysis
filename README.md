# Telco Customer Churn: Logistic Regression

Which telecom customers are likely to leave, and who should get a retention
offer? A practice project on IBM's fictional Telco dataset (7,043 customers).

## Method
- Cleaned TotalCharges, one-hot encoded categories and scaled numbers
- Stratified 80/20 train/test split
- Logistic regression, compared with a "nobody churns" baseline

## Results
| Metric (test set, threshold 0.5) | Value |
|---|---|
| Baseline accuracy | 73% |
| Model accuracy | 81% |
| Precision (churn) | 66% |
| Recall (churn) | 56% |
| ROC AUC | 0.84 |

![ROC curve](roc_curve.png)

## What is associated with churn?
- **Higher risk:** month-to-month contracts and fiber optic internet
- **Lower risk:** longer tenure and two-year contracts

![Churn by contract](churn_by_contract.png)
![Top factors](top_factors.png)

## Who should get an offer?
| Threshold | Contacted (of 1,409) | Precision | Recall |
|---|---|---|---|
| 0.3 | 543 | 52% | 75% |
| 0.5 | 320 | 66% | 56% |
| 0.7 | 92 | 74% | 18% |

If missing a leaver costs much more than an offer, I would use 0.3. It finds
75% of churners, although about half of those contacted would not have left.

## Simulated A/B test
High-risk customers (risk of 0.3 or more) were randomly split into two groups
of 1,334, **assuming** an offer cuts churn risk by 20%.

| Group | Churn |
|---|---|
| Offer | 44.8% |
| No offer | 54.4% |

p < 0.001. This is simulated data: it shows how I would analyze a real test,
not that an offer works.

## Limitations
- Associations are not causes.
- Tenure, monthly charges and total charges are related, so their individual
  coefficients should be read with care.
- Results come from a single train/test split.

## How to run
```bash
pip install pandas numpy matplotlib scikit-learn statsmodels
python src/churn.py
```
