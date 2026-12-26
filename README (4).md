# Excel Data Analysis Practice — Egypt Store Orders 2025

A practice workbook I am working through to build Excel data analysis on top of my accounting work. The dataset is synthetic: 500 order rows from an imaginary Egyptian online store, January to December 2025. No real customers, products or orders are in it.

## What is in the workbook

`Egypt_Store_Orders_2025_Practice.xlsx`

- **Orders** — 500 rows, 16 columns: order ID, date, customer ID, governorate, channel, product, category, quantity, unit price, discount, shipping, order total, payment method, status, delivery days, rating.
- **Questions** — 16 tasks in four levels (Cleaning, Basic, Intermediate, Advanced), each with a hint and the skill it targets.
- **About** — the column guide, the business rules, and the list of problems deliberately planted in the data.

## What the exercise covers

**Cleaning**
- Duplicate orders and duplicated order IDs
- Blank cells and inconsistent spellings across governorate, payment method, status, channel and product names
- Impossible values: zero and negative quantities, a 500-unit order, ratings outside 1–5, a 45-day delivery, a negative price
- Order totals that do not equal `Quantity × Unit_Price × (1 − Discount) + Shipping`
- Discounts stored as text (`10%`) that will not sum
- Dates stored as text, one date that never existed, one date outside the 2025 period

**Analysis**
- COUNTIF / SUMIFS / AVERAGEIFS, with revenue counted on delivered orders only
- Monthly revenue trend in a pivot table, and separating a real move from order volume
- Cancellation and return rate for cash on delivery versus prepaid
- Average delivery days by governorate, and whether slow delivery shows up in ratings
- Whether discounts pay for themselves
- Pareto of products by delivered revenue
- Repeat-customer segmentation and the gap between their orders
- Governorate × category revenue matrix

## Status

Working through the question set. This repository holds the exercise workbook; the raw **Orders** sheet stays untouched and the answers go in a separate working copy.
