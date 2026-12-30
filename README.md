# E-Commerce Return Risk Analysis

## Problem

Which orders get returned, why, and what can reduce returns?

## Data

India E-Commerce Return Risk & Prevention Dataset: 165,157 order items, 68 columns. It appears to be synthetic or anonymised.
Cancelled and RTO items were excluded, leaving 156,304 items.

## Tools

Python (pandas, matplotlib), Power BI

## Dashboard

Dashboard

## Key findings

* Overall return rate is 13.33% (20,843 items, about ₹4.34 crore refunded).
* Women's fashion (26.9%), men's fashion (24.0%) and footwear (22.8%) have the highest return rates.
* Size issues cause about 38–40% of fashion and footwear returns.
* "Defective / not working" is the top reason for electronics, mobiles and appliances.
* Late deliveries are returned more often: 18.2% vs 11.7%.
* Cash on Delivery orders are returned more often than UPI orders: 16.9% vs 12.4%.
* Grocery has no returns in this dataset.

## Recommendations

1. Improve size charts and fit guidance for fashion and footwear.
2. Add quality checks before dispatch for electronics and appliances.
3. Test a small prepaid incentive to shift buyers from Cash on Delivery.

These findings show associations, not proven causes.
