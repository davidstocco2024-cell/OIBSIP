# E-commerce Sales Analysis

**Oasis Infobyte · Data Analytics Internship**

Exploratory Data Analysis (EDA) of 34,500 e-commerce orders from September 2023 to September 2025.

The goal was to understand sales performance, identify patterns in customer behaviour, and find opportunities to improve profitability.

## Dataset

[E-commerce Sales Transactions Dataset – Kaggle](https://www.kaggle.com/datasets/miadul/e-commerce-sales-transactions-dataset)

The dataset contains 34,500 transactions with information about products, customers, prices, discounts, payments, shipping, returns, and order dates.

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis

The notebook covers the following areas:

- Data inspection and cleaning.
- Descriptive statistics and numerical distributions.
- Monthly and quarterly sales trends.
- Customer demographics.
- Product and category performance.
- Correlation between numerical variables.
- Profitability and discount analysis.
- Regional delivery performance and product returns.

## Key Findings

| Area | Finding |
|---|---|
| Sales trends | Revenue remained relatively stable, with limited year-over-year growth. |
| Product categories | Electronics and Home generated approximately 75% of total revenue. |
| Profitability | Grocery orders frequently generated negative profits. Toys and Beauty also showed profitability issues. |
| Discounts | Higher discounts reduced profit per order without a significant increase in units sold. |
| Logistics | The East region had the longest average delivery time. |
| Customer demographics | Spending patterns were relatively similar across age groups and genders. |

## Business Recommendations

Based on the analysis, five areas deserve attention:

1. **Improve profitability:** Review pricing, supplier costs, and shipping policies in low-margin categories.
2. **Review discount strategies:** Replace general discounts with targeted promotions and test their impact on profit.
3. **Reduce product returns:** Improve product descriptions, size guides, and quality control.
4. **Improve delivery times:** Investigate logistics performance in the East region.
5. **Increase customer retention:** Use customer purchasing behaviour to develop targeted campaigns and cross-selling strategies.

## Limitations

- Product names and subcategories are not available.
- Customer satisfaction data is not included.
- The available profit metric may not account for the financial impact of returns.

## Project Structure

```text
DataAnalytics-L1-EDARetailSales/
├── data/
│   └── ecommerce_sales_34500.csv
├── outputs/
├── eda_retail_sales.ipynb
└── README.md
```

## How to Run

Clone the repository and install the required libraries:

```bash
git clone https://github.com/davidstocco2024-cell/OIBSIP.git

cd OIBSIP/DataAnalytics-L1-EDARetailSales

pip install pandas numpy matplotlib seaborn jupyter
```

Download the dataset from Kaggle and place it inside the `data/` folder.

Run Jupyter Notebook:

```bash
jupyter notebook eda_retail_sales.ipynb
```

## Author

**David Stocco**

[GitHub](https://github.com/davidstocco2024-cell)
