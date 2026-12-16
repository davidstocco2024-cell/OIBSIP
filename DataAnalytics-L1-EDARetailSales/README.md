# E-commerce Sales Analysis

Oasis Infobyte - Data Analytics Internship

Exploratory Data Analysis (EDA) of 34,500 e-commerce orders from September 2023 to September 2025.

The goal was to understand sales performance, identify patterns in customer behaviour, and find opportunities to improve profitability.

## Dataset

[E-commerce Sales Transactions Dataset - Kaggle](https://www.kaggle.com/datasets/miadul/e-commerce-sales-transactions-dataset)

The dataset contains 34,500 transactions with information about products, customers, prices, discounts, payments, shipping, returns, and order dates.

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Analysis

The notebook covers:

- Data inspection, cleaning and a quality audit.
- Descriptive statistics and numerical distributions.
- Monthly and quarterly sales trends and seasonality.
- Customer demographics (age and gender).
- Product and category performance, including revenue concentration.
- Correlation between numerical variables.
- Profitability, discount, logistics and returns analysis.

## Key Findings

| Area | Finding |
|---|---|
| Sales trends | Revenue is flat over the two years (monthly 210K-280K, 3-month average has no trend). YoY growth is +3.9% / -2.1% / -0.6% across the three comparable quarters. |
| Product categories | Electronics and Home generate ~75% of revenue and 62.6% of profit on 33.8% of orders. Electronics alone is 56.6% of revenue at a 537 AOV. |
| Revenue concentration | Top 20% of products carry 69.84% of revenue; top 10 products only 1.37%. Top 20% of customers account for 53.95%. No single hero product or whale customer. |
| Profitability | Grocery loses money on 95.5% of orders (8% margin on 20.21 AOV cannot cover shipping). Toys 21% and Beauty 11.7% loss rates. |
| Discounts | Average profit drops from 30.07 at 0% to 19.43 at 30% (-35%), while average quantity stays at 1.46-1.50. Discount level is independent of category (chi-square p=0.659, V=0.012). |
| Logistics | East averages 5.99 delivery days vs 4.01/3.98 in Central/North. Regional return rates stay within 5.10%-5.91%, and delivery-return correlation is ~0.005. |
| Returns | Fashion (8.3%) and Electronics (7.3%) have the highest return rates vs 5.5% overall; Grocery has the lowest (1.3%) despite the worst profitability. |
| Customer demographics | AOV is flat by age (159-179) and gender (160-171); profit per order is 27-30 in every bucket. Demographics don't segment spending. |

## Business Recommendations

1. Revisit pricing, order size and shipping rules for Grocery first (95.5% loss-making, ~1.62 before shipping vs ~4 shipping). Check Toys (21%) and Beauty (11.7%) next.
2. Avoid blanket discounts: quantity doesn't move with discount and profit drops ~35% at 30%. If used, target segments and track units and margin.
3. Protect Electronics and Home (75% revenue, 62.6% profit) while investigating return drivers in Fashion (8.3%) and Electronics (7.3%).
4. Audit East delivery operations (6.0 vs 4.0 days). Return rates are narrow regionally and delivery-return correlation is ~0.005, so don't assume faster delivery cuts returns.
5. Grow basket size and category mix rather than acquisition/retention: repeat rate is already 94% with 4.4 orders per customer, and demographics don't predict spend.

## Limitations

- No product names or subcategories; `product_id` isn't tied to a single category (26.7% appear in more than one), so per-product category labels need cleanup.
- No customer satisfaction data or return cost field. `profit_margin` doesn't subtract refunds, so returned orders look more profitable (32.5 vs 27.9).
- Customer age and gender are recorded per order, not fixed per customer (24,318/15,283 bucket counts vs 7,903 unique customers).
- Discount analysis is descriptive, not causal; seasonality rests on 23 complete months (September has one observation).
- Costs, margins and discounts appear rule-generated (fixed margins 8%-45%, discounts on 0.05 steps), suggesting synthetic data; findings describe this dataset's logic and need re-checking on real data.

## Project Structure

```text
DataAnalytics-L1-EDARetailSales/
├── data/
│   └── ecommerce_sales_34500.csv
├── outputs/
│   ├── 01_numeric_distributions.png
│   ├── 02_time_series_monthly_quarterly.png
│   ├── 03_seasonality.png
│   ├── 04_demographics.png
│   ├── 05_top10_products.png
│   ├── 06_category_revenue.png
│   ├── 07_pareto_concentration.png
│   ├── 08_correlation.png
│   ├── 09_additional_insights.png
│   ├── category_summary.csv
│   ├── monthly_summary.csv
│   └── quarterly_summary.csv
├── eda_retail_sales.ipynb
└── README.md
```

## How to Run

Clone the repository and install the required libraries:

```bash
git clone https://github.com/davidstocco2024-cell/OIBSIP.git
cd OIBSIP/DataAnalytics-L1-EDARetailSales
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Download the dataset from Kaggle and place it inside the `data/` folder.

Run Jupyter Notebook:

```bash
jupyter notebook eda_retail_sales.ipynb
```

## Author

David Stocco

[GitHub](https://github.com/davidstocco2024-cell)
