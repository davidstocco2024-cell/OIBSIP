# Task 3 · Data Cleaning: Financial Transactions

Cleaning a deliberately messy dataset of 100,000 transactions into an analysis-ready file, documenting every decision.

**Tech stack:** Python, pandas, numpy, matplotlib, Jupyter Notebook

## Problems found

- Truncated product names (46 variants of 5 products)
- Inconsistent payment methods and statuses (`pay pal`, `PayPal `, `complete`, `Completed`)
- Impossible dates (`2023-13-01`, `2025-02-30`)
- Negative quantities and prices, and `$` symbols in prices
- Missing values: 33.5% of prices, 16.7% of statuses, about 5% in four other columns
- 994 duplicate rows

## Key decisions

| Issue | Decision |
|---|---|
| Duplicates | Removed after standardising text |
| Missing IDs | Rebuilt from row position |
| Missing price and quantity | Median per product, with flag columns |
| Missing customer and status | `Unknown` |
| Invalid dates | `NaT`, with flag column |
| Negative values | Absolute value (assumed sign error), with flag columns |
| Outliers | IQR and Z-score; retained and flagged |

## Before vs. after

| Metric | Before | After |
|---|---|---|
| Rows | 100,000 | 99,006 |
| Null cells | 69,971 | 67,566 |
| Null + invalid cells | 133,352 | 67,566 |
| Duplicate rows | 994 | 0 |
| Correct dtypes | 0/8 | 8/8 |

All remaining nulls are dates that cannot be recovered.

## Project structure

```
L1-CleaningData/
├── data/
│   ├── dirty_financial_transactions.csv
│   └── clean_financial_transactions.csv
├── outputs/
│   ├── before_after_summary.csv
│   └── distributions.png
├── data_cleaning.ipynb
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook data_cleaning.ipynb
```

## Limitations

- Most dates are invalid, so time-series analysis is not reliable.
- Use `Price_Imputed == False` for price and revenue analysis.
- The sign correction is an assumption that should be confirmed with the data owner.
