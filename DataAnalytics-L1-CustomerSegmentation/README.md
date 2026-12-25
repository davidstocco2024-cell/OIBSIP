# Customer Segmentation Analysis (RFM + K-Means)

Task 2 of the Oasis Infobyte Data Analytics program.

## Objective
Group the customers of an online retailer by purchasing behaviour and recommend a marketing action for each group.

## Dataset
[Online Retail Dataset (Kaggle)](https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset): 541,909 transaction lines from 1 December 2010 to 9 December 2011. The CSV is not included in this repository.

## Tech stack
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Google Colab

## Method
1. **Cleaning:** removed rows without customer ID, exact duplicates, non-product codes and zero prices.
2. **Exploration:** monthly net revenue and top countries.
3. **RFM features:** Recency, Frequency and net Monetary. Purchases returned in full don't count for Recency or Frequency.
4. **Preprocessing:** log transform and `StandardScaler`.
5. **Clustering:** K-Means with K = 4, based on the elbow curve, cluster sizes and business usefulness. K = 2 has a higher Silhouette Score.

## Results (4,320 customers)
| Cluster | Segment | Customers | Net spend | Suggested action |
|---|---|---|---|---|
| 0 | Champions | 16% | 64% | Loyalty programme and early access |
| 1 | Regular Customers | 27% | 24% | Personalised recommendations and time-limited offers |
| 2 | Recent, Low-Frequency | 19% | 5% | Welcome emails and a second-purchase incentive |
| 3 | Inactive | 38% | 7% | Low-cost reactivation campaign |

## Visualisations

### Exploration
![Monthly net revenue and top countries](screenshots/exploration.png)

### RFM distributions
![RFM distributions before and after log transform](screenshots/rfm_distributions.png)

### Choosing K
![Elbow method and Silhouette Score](screenshots/elbow_silhouette.png)

### Clusters
![Cluster scatter plots](screenshots/clusters.png)

### Segment size and value
![Customers per cluster](screenshots/customers_per_segment.png)
![Customer share vs revenue share](screenshots/revenue_by_segment.png)

## Key findings
- About 16% of customers generate about 64% of net spend.
- The UK accounts for about 82% of net revenue.
- Revenue rises from September to November. With one year of data, this can't be confirmed as seasonal.

## Limitations
- One year of data; lifetime value is historical, not predictive.
- About 25% of rows have no customer ID and are excluded.
- Returns are only matched when quantities are identical.
- Discounts and manual adjustments are not reflected in net spend.
- Clusters overlap, and the marketing actions have not been tested.

## How to run
1. Download the dataset and save it as `online_retail.csv`.
2. Open `CustomerSegmentation.ipynb` in Google Colab.
3. Update the `folder` variable with your Google Drive path.
4. Run all cells. Charts are saved in `screenshots/` and customer segments in `rfm_segments.csv`.
