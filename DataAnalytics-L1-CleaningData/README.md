# Task 3 · Data Cleaning: Financial Transactions

Oasis Infobyte Data Analytics Internship.

Cleaning a messy dataset of 100,000 transactions while keeping the recorded values traceable.

**Dataset:** [Dirty Financial Transactions (Kaggle)](https://www.kaggle.com/datasets/alfarisbachmid/dirty-financial-transactions-dataset)

**Tools:** Python, pandas, Matplotlib, Jupyter Notebook / Google Colab

## Problems found

- Truncated product names (46 variants of 5 products)
- Inconsistent payment methods and statuses
- Impossible dates (`2023-13-01`, `2025-02-30`)
- Negative quantities and prices, and `$` symbols in prices
- Missing values: 33.5% of prices, 16.7% of statuses, about 5% in four other columns
- 994 duplicate rows

## Key decisions

| Issue | Decision |
|---|---|
| Duplicates | Removed exact duplicates, then checked again after cleaning |
| Missing transaction IDs | Left missing; added `Record_ID` |
| Missing quantity and price | Product median in separate `_Filled` columns, with flags |
| Missing customer and status | Labeled `Unknown` |
| Invalid dates | Set to `NaT`, with a flag column |
| Negative values | Signs kept in the original columns; `_Filled` columns use absolute values |
| Outliers | Flagged with IQR, not removed |

## Before vs. after

| Metric | Before | After |
|---|---|---|
| Rows | 100,000 | 99,006 |
| Missing values (excluding invalid dates) | 69,971 | 47,890 |
| Invalid dates | 63,381 | 62,745 |
| Duplicate rows | 994 | 0 |
| Blank / Unknown `Customer_ID` | 4,878 | 4,830 |
| Blank / Unknown `Transaction_Status` | 16,679 | 16,521 |

Fewer missing values does not mean data was recovered: much of the drop comes from labeling blanks as `Unknown`.

## Project structure

```
DataAnalytics-L1-CleaningData/
├── data/
│   ├── processed/
│   │   └── clean_financial_transactions.csv
│   └── raw/
│       └── dirty_financial_transactions.csv
├── outputs/
│   ├── before_after_summary.csv
│   ├── price_distribution.png
│   └── quantity_distribution.png
├── CleaningData.ipynb
├── requirements.txt
└── README.md
```


## How to run

1. `data/raw/dirty_financial_transactions.csv` is already included in the repository (or can be re-downloaded from Kaggle).
2. Install the dependencies and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook CleaningData.ipynb
```

In Google Colab, set `BASE` to your project folder and run all cells.

## Limitations

- Most dates are invalid, so time-series analysis is not reliable.
- Treating negative values as sign errors is an unconfirmed assumption.
- `_Filled` columns are exploratory estimates. Do not report revenue until negative values are clarified.

## Author

David Stocco
