# E-commerce Sales Analysis

Exploratory data analysis of 34,500 e-commerce orders (September 2023 to September 2025), built as Task 1 of the Oasis Infobyte Data Analytics Internship.

I wanted to answer three simple questions: how are sales moving, how do customers behave, and where is the business losing money?

## Dataset

[E-commerce Sales Transactions Dataset](https://www.kaggle.com/datasets/miadul/e-commerce-sales-transactions-dataset) from Kaggle. It has 34,500 orders and 17 columns covering products, customers, prices, discounts, payments, shipping, returns and order dates.

## What the notebook covers

1. Setup and first look at the data
2. Cleaning, data quality audit and main KPIs
3. Descriptive statistics and distributions
4. Sales over time (monthly, quarterly, seasonality)
5. Customers by age and gender
6. Top products, revenue by category and revenue concentration
7. Correlations between numeric columns
8. Profitability: loss-making orders, discounts, delivery and returns
9. Conclusions and recommendations

## Key findings

- **Sales are flat.** Monthly revenue stays between 213K and 278K with no clear trend. Year-over-year growth was +3.9%, -2.1% and -0.6% across the three quarters that can be compared.
- **Electronics and Home carry the business.** Together they bring in about 75% of revenue and 62.6% of profit. Electronics alone is 56.6% of revenue.
- **No hero product or whale customer.** The top 10 products make up only 1.37% of revenue. The top 20% of products bring in 69.8% of revenue, and the top 20% of customers 54%.
- **Grocery loses money on almost every order.** About 95% of Grocery orders have negative profit: an 8% margin on a ~20 order cannot cover shipping. Toys (~21%) and Beauty (~12%) are next.
- **Discounts cut profit but don't sell more.** Average profit per order falls from 30.07 at 0% discount to 19.43 at 30% (-35%), while units per order stay around 1.5.
- **Returns depend on the category, not the region.** Fashion (~8.3%) and Electronics (~7.3%) are well above the 5.5% average. Regional return rates stay between 5.1% and 5.9%.
- **East is the slowest region.** Deliveries take about 6 days there versus 4 in Central and North, but this doesn't show up in return rates.
- **Age and gender don't explain spending.** Average order value is similar in every age group (159 to 179) and gender.

## Recommendations

1. Fix Grocery first: review pricing, minimum order size and shipping rules. Then look at Toys and Beauty.
2. Avoid blanket discounts. If they are used, target them by category or segment and track both units and margin.
3. Protect Electronics and Home, and look into why Fashion and Electronics get returned more often.
4. Review delivery operations in the East region.
5. Focus on growing basket size and category mix instead of acquisition. The repeat customer rate is already 94%, with 4.4 orders per customer.

## Limitations

- There are no product names or subcategories, and 26.7% of `product_id` values appear in more than one category. Category totals are reliable, but product-level labels would need cleaning.
- `profit_margin` doesn't subtract refunds, so returned orders look more profitable than they really are (32.5 vs 27.9 on average). There is no return cost field either.
- Age and gender change from order to order for the same customer, so demographic results are at order level, not customer level.
- The discount analysis is descriptive, not causal.
- Seasonality is only suggestive: there are 23 complete months, and September appears only once.
- Profit margins are fixed per category (8% to 45%) and discounts move in 5% steps. The data looks synthetic, so these findings describe this dataset and should be checked against real data.

## Project structure

```text
DataAnalytics-L1-EDARetailSales/
├── data/
│   └── ecommerce_sales_34500.csv
├── outputs/
│   ├── 01_numeric_distributions.png
│   ├── 02_time_series_monthly_quarterly.png
│   ├── 03_seasonality.png
│   ├── 05_gender_analysis.png
│   ├── 05_top10_products.png
│   ├── 06_category_revenue.png
│   ├── 07_pareto_concentration.png
│   ├── 08_correlation.png
│   ├── 09a_loss_by_category.png
│   ├── 09b_discounts_profitability.png
│   ├── 09c_region_delivery_returns.png
│   ├── 09d_returns_by_category.png
│   ├── category_summary.csv
│   ├── monthly_summary.csv
│   └── quarterly_summary.csv
├── eda_retail_sales.ipynb
└── README.md
```

## How to run

```bash
git clone https://github.com/davidstocco2024-cell/OIBSIP.git
cd OIBSIP/DataAnalytics-L1-EDARetailSales
pip install pandas numpy matplotlib seaborn jupyter
```

Download the dataset from Kaggle, place it in the `data/` folder, and open the notebook:

```bash
jupyter notebook eda_retail_sales.ipynb
```

## Author

David Stocco · [GitHub](https://github.com/davidstocco2024-cell)