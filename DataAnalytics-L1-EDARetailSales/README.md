# 📊 Task 1 · EDA on Retail Sales Data

**Oasis Infobyte · Data Analytics Internship**

Exploratory Data Analysis of **34,500 e-commerce orders** (Sept 2023 – Sept 2025) to uncover sales patterns, customer behaviour and profitability drivers, ending with actionable business recommendations.

## 🎯 Objective
Perform a thorough EDA on a retail sales dataset and translate the findings into specific, data-backed recommendations.

## 🗂️ Dataset
[E-commerce Sales Transactions Dataset (Kaggle)](https://www.kaggle.com/datasets/miadul/e-commerce-sales-transactions-dataset)

| Column | Description |
|---|---|
| `order_id`, `customer_id`, `product_id` | Identifiers |
| `category` | Product category (7 categories) |
| `price`, `discount`, `quantity` | Unit price, discount rate (0–30%), units per order |
| `total_amount` | Revenue = price × quantity × (1 − discount) |
| `shipping_cost`, `profit_margin` | Shipping cost and profit per order (absolute value) |
| `payment_method`, `region` | Payment type and region (5 regions) |
| `order_date`, `delivery_time_days`, `returned` | Order date, delivery time, return flag |
| `customer_age`, `customer_gender` | Customer demographics |

> The CSV is not tracked in the repo (see `.gitignore`). Download it from Kaggle and place it in `data/ecommerce_sales_34500.csv`.

## 🛠️ Tech Stack
Python · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## 📚 Reference & Methodology
The data loading, cleaning, statistical analysis, visualization design, and business-driven EDA workflows in this notebook draw on concepts and techniques from:
- ***Python for Data Analysis, 3rd Edition*** by Wes McKinney — tabular manipulation, type auditing, `to_datetime`, `Period`, `groupby`, and data cleaning/preparation.
- ***Practical Statistics for Data Scientists*** by Peter Bruce, Andrew Bruce, and Peter Gedeck — exploratory data analysis, mean vs. median on skewed distributions, long tails, correlation vs. causation, and statistical pitfalls.
- ***Python Data Science Handbook*** by Jake VanderPlas — technical figure construction in Matplotlib and Seaborn (`subplots`, `twinx`, `FuncFormatter`, and `triu` heatmaps).
- ***Storytelling with Data*** by Cole Nussbaumer Knaflic and ***Fundamentals of Data Visualization*** by Claus O. Wilke — visual hierarchy, intentional color use (muted greys vs. alert accents), action-oriented titles, and clutter reduction.
- ***Data Science for Business*** by Foster Provost and Tom Fawcett — business KPIs, unit economics, Pareto concentration, and distinguishing descriptive analysis from experimentation/A/B testing.
- ***Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*** by Aurélien Géron — end-to-end project structure and initial data inspection/quality checks.

## 📁 Project Structure
```
DataAnalytics-L1-EDARetailSales/
├── data/
│   └── ecommerce_sales_34500.csv
├── outputs/                  # exported charts and summary tables
├── eda_retail_sales.ipynb
└── README.md
```

## ✅ What's Covered
- [x] Initial inspection: shape, dtypes, null values and duplicates
- [x] Descriptive statistics: mean, median, mode and standard deviation for all numerical columns
- [x] Time series: monthly and quarterly sales trends (incomplete periods excluded) + seasonality
- [x] Customer demographics: age groups and gender breakdown
- [x] Product analysis: top 10 best-selling products and revenue by category
- [x] Correlation heatmap of numerical variables
- [x] Additional analysis: profitability, discounts, regional logistics and returns
- [x] Markdown observations after every chart
- [x] Conclusions with 5 actionable business recommendations

## 🔍 Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Revenue is **flat**, with mild seasonality | Monthly revenue stays within 210K–280K; same-quarter YoY between −2% and +4% |
| 2 | Revenue is **concentrated** in Electronics and Home | ~75% of revenue; Electronics alone is ~57% |
| 3 | **Low-ticket categories destroy value** | ~95% of Grocery orders lose money; Toys 21%, Beauty 12% |
| 4 | **Discounts don't increase volume** | Quantity stays ~1.5 units; profit per order drops ~35% at a 30% discount |
| 5 | **East region is slower**; Fashion and Electronics have the most returns | 6.0 vs 4.0 delivery days; returns 8.3% (Fashion) and 7.3% (Electronics) |
| 6 | Age and gender **don't differentiate** spending | AOV 159–179 across age groups; gender split 49% / 47% / 4% |

### Charts
![Time series](outputs/02_time_series_monthly_quarterly.png)
![Category revenue](outputs/06_category_revenue.png)
![Additional insights](outputs/08_additional_insights.png)

## 💡 Business Recommendations
1. **Fix the unit economics of Grocery, Toys and Beauty:** minimum order value / free-shipping threshold, multi-unit bundles and a pricing or supplier-cost review.
2. **Replace blanket discounts with targeted promotions:** cap standard discounts at 5–10%, remove the 30% tier and A/B test discounts by category.
3. **Protect the profit engine (Electronics + Home) and reduce returns** in Fashion and Electronics through better product pages, size guides and quality control; measure profit net of returns.
4. **Improve fulfilment in the East region** with a pilot regional fulfilment point or faster carrier, tracking delivery time, returns and repeat purchases.
5. **Address flat growth** with campaigns in soft months (Jan, Feb, Aug, Sep), a loyalty / cross-sell programme, and **behavioural segmentation** (RFM, category, region) instead of demographic targeting.

## ⚠️ Limitations
- No product names or sub-categories (only `product_id`) and no customer satisfaction data.
- `profit_margin` does not appear to be net of returns, so real profitability is likely lower.

## ▶️ How to Run
```bash
git clone https://github.com/davidstocco2024-cell/OIBSIP.git
cd OIBSIP/DataAnalytics-L1-EDARetailSales
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook eda_retail_sales.ipynb
```

## 👤 Author
**David Stocco** — [GitHub](https://github.com/davidstocco2024-cell)