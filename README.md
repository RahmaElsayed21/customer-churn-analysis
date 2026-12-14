# Customer Churn: Data Exploration and Cleaning

Exploratory work on a telecom customer churn dataset: profiling, missing values, duplicates and the first steps of feature preparation.

This notebook covers the data stage only. No churn model is trained in this version; the encoding and PCA section at the end is unfinished.

## Dataset

7,043 customers and 20 columns, one row per customer: `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`, `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`, and the target `Churn`. The CSV is not included in this repository.

## What the notebook does

1. Loads the file and profiles it: shape, `info()`, `describe()`, dtypes.
2. Checks missing values: every column is complete except `TotalCharges`, which has 11 empty cells.
3. Checks for duplicate rows and prints them.
4. Drops `MonthlyCharges`.
5. Fills the 11 gaps in `TotalCharges` with the column median (1397.475) and confirms the frame is then complete.
6. Starts one-hot encoding of the categorical columns and a PCA step.

## What it shows

- 7,043 rows, 20 columns, no missing values apart from the 11 in `TotalCharges`.
- `TotalCharges` came in as a text column with a few blanks; after the median fill it is numeric and complete.
- Duplicate rows exist and are printed in full, but the notebook does not drop them, so they stay in the frame.
- The final cells operate on a small hand-made 5-row example frame rather than on the telecom data, so the encoding and PCA part does not produce a usable result yet.

## Next step if this is continued

Drop or keep the duplicates deliberately, restore `MonthlyCharges`, encode the remaining categorical columns on the real frame, then train a classifier against `Churn` with class weighting and report precision, recall and ROC-AUC for the churn class.

## Tools

Python, pandas, NumPy, scikit-learn (PCA), Matplotlib, Seaborn, Plotly.

## How to run

```
pip install pandas numpy scikit-learn matplotlib seaborn plotly
```

Put `customer_churn_telecom_services.csv` next to the notebook, then open `customer_churn_analysis.ipynb` and run the cells in order.
