# Customer Segmentation & Sales Analysis: Online Retail II

Python analysis of 1M+ transactions from a UK online gift retailer (Dec 2009 to Dec 2011): where sales come from, which customers matter most, and how many come back.

## Key findings
- Net sales peak in November (about £1.4M in both years), roughly double a normal month.
- The UK is 85.5% of revenue. Cancellations are 3.7% of gross sales.
- The top 20% of customers generate 76.7% of net revenue. "Champions" (14.6% of customers) generate 52.9%.
- 826 "At Risk" customers hold about £1.4M of past spend and are the clearest win-back target.
- K-means clusters confirm the RFM result: 1,107 high-value active customers generate 71.8% of revenue.
- Only about 20% of new customers return within a month, and about 17% are still buying after 12 months.

## Charts
![Monthly sales](images/monthly_sales.png)
![Cohort retention](images/cohort_retention.png)

## What I did
1. **Cleaning:** separated cancellations, removed non-product codes (postage, bank charges), removed duplicates and invalid rows.
2. **Sales analysis:** monthly trend, 2010 vs 2011 seasonality, top products and countries, order value, cancellations.
3. **RFM segmentation:** scored customers on Recency, Frequency and Monetary value, then grouped them into business segments.
4. **K-means clustering:** k = 4 on log-scaled RFM features, compared against the RFM segments.
5. **Cohort retention:** tracked customers by first-purchase month over 12 months.
6. **Recommendations:** stock before September, protect Champions, win back At Risk customers, follow up new customers within 30 days.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to run
1. Download the dataset from [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and save it as `online_retail_II.csv` next to the notebook.
2. Open `retail_customer_segmentation.ipynb` and run all cells.

## Limitations
Revenue only (no cost or profit data), two years of data, 23% of rows have no Customer ID, and the sample is UK-heavy.
