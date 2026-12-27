# Telecom Customer Churn Analysis

Which telecom customers are most likely to leave, and what could be tested to keep them?

An exploratory analysis of 7,043 customer records (21 variables) using Python.

## Key findings

- **26.54%** of customers have churned (1,869 of 7,043).
- **The highest-risk group churns at 66%** (651 of 989): month-to-month contract, fiber optic, electronic check, with neither online security nor tech support. In the first 12 months this rises to 74%.
- **62%** of first-month customers leave.
- Churned customers account for **30.5%** of all monthly charges.

| Factor | Higher churn | Lower churn |
|---|---|---|
| Contract | Month-to-month: 42.7% | Two-year: 2.8% |
| Internet service | Fiber optic: 41.9% | DSL: 19.0% |
| Payment method | Electronic check: 45.3% | Credit card (automatic): 15.2% |
| Online security (internet customers) | Without: 41.8% | With: 14.6% |
| Tech support (internet customers) | Without: 41.6% | With: 15.2% |
| Age group | Senior citizens: 41.7% | Others: 23.6% |

A logistic regression that considers these factors and tenure together gives fiber optic about 2.6 times the odds of churn compared with DSL, and two-year contracts about 75% lower odds than month-to-month.

## Recommendations

1. Contact new month-to-month fiber customers during their first 90 days.
2. Test a discount for moving to a one-year contract.
3. Trial bundled online security and tech support.
4. Test an incentive to switch from electronic check to automatic payment.
5. Survey fiber customers about price and service quality.
6. Review what senior customers find difficult or costly.

These are associations, not proven causes, so each action should be tested on a small group first.

## Files

| File | Contents |
|---|---|
| `Teleco_Churn_Analysis.ipynb` | Data cleaning, exploration and modelling |
| `churn_report.py` | Recalculates the figures and builds the PDF report |
| `Customer Churn.csv` | Dataset |
| `Telecom Customer Churn Report.pdf` | Full report |
| `Telecom Churn Executive Summary.docx` | Short summary |

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn reportlab ydata-profiling jupyter
python churn_report.py
jupyter notebook Teleco_Churn_Analysis.ipynb
```

Keep `Customer Churn.csv` in the same folder as the script and notebook. Running the script replaces the PDF report of the same name.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, ReportLab, ydata-profiling

## Author

Ashish Kumar Rai ([LinkedIn](https://linkedin.com/in/ashishrai95))
