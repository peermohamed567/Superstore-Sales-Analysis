# Superstore Sales Analysis

End-to-end data analyst project analyzing 9,994 retail orders to identify 
profitability drivers, using Python, MySQL, and Power BI.

## Problem Statement
Revenue alone doesn't tell the full story. This project investigates *why* 
certain products and discount strategies quietly erode profit — even when 
sales numbers look strong.

## Tools Used
- **Python** (Pandas, NumPy) — data cleaning, feature engineering
- **MySQL** — structured storage, window functions, aggregations
- **Power BI** — interactive dashboard, DAX measures

## Pipeline
1. **Data Cleaning (Python)** — handled date formatting, created 
   `Shipping_Days` and `Profit_Margin` columns, checked for duplicates/outliers
2. **Database (MySQL)** — loaded cleaned data, wrote analytical queries 
   (category profitability, regional ranking with window functions, 
   monthly running totals)
3. **Dashboard (Power BI)** — built a 3-page report: Executive Summary, 
   Category Analysis, Customer Analysis

## Key Insights
- **18.72% of orders are unprofitable** — nearly 1 in 5 orders lose money
- **Furniture generates ₹733K in sales but only 3.75% margin**, compared 
  to Technology's ₹836K sales at 15.56% margin
- **Profit collapses once discounts exceed ~20-30%**, confirmed via 
  scatter analysis
- Sub-category analysis pinpoints the specific products driving 
  Furniture's losses

## Recommendation
Cap discounts at 20% for Furniture sub-categories and review pricing 
for the lowest-margin products — a targeted fix that can improve overall 
profitability without reducing sales volume.

## Dashboard Preview
See `/6_documentation` for full dashboard screenshots and the one-page 
insight summary.

## Author
Peer Mohamed
