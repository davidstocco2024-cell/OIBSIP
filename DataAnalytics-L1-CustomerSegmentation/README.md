# Customer Segmentation Analysis (RFM + K-Means)

Task 2 of the Oasis Infobyte Data Analytics program.

## Objective
Segment the customers of an online retailer by purchasing behaviour to support targeted marketing.

## Dataset
[Online Retail Dataset (Kaggle)](https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset): 541,909 transaction lines, December 2010 to December 2011. The CSV is not included in this repository.

## Tech stack
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Google Colab

## Method
1. Cleaning: removed rows without customer ID, duplicates, non-product codes and zero prices. Cancellations are subtracted from spend.
2. RFM features: Recency, Frequency, Monetary.
3. Log transform and `StandardScaler`.
4. K-Means, with K = 4 chosen from the elbow method and business usefulness (silhouette favours K = 2).

## Results (4,320 customers)
| Segment | Customers | Revenue | Action |
|---|---|---|---|
| Champions | 16% | 64% | Loyalty programme, early access |
| Loyal, cooling down | 27% | 24% | Personalised, time-limited offers |
| Recent / New | 19% | 5% | Welcome series, second-order incentive |
| Lost / Inactive | 38% | 7% | Low-cost reactivation |

## How to run
1. Download the dataset and save it as `online_retail.csv`.
2. Open `CustomerSegmentation.ipynb` in Google Colab.
3. Update the `folder` variable with your Google Drive path.
4. Run all cells. The notebook also exports `rfm_segments.csv`.
