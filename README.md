# Sales Performance & Business Intelligence Dashboard

## 1. Project Overview

The **Sales Performance & Business Intelligence Dashboard** is an interactive Power BI project designed to analyze sales, profit, products, customers, regions, and sales channels.

The dashboard helps users understand business performance, identify sales trends, compare product performance, and monitor progress toward a sales target.

## 2. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query – Data cleaning and transformation
- DAX – Measures and calculations
- Data modeling – Relationships and date table
- Microsoft Excel – Source dataset

## 3. Dataset Description

The project uses three main business tables and one calculated date table.

| Table | Records / Description |
|---|---|
| Orders | 600 records |
| Products | 8 products |
| Customers | 80 customers |
| DateTable | Calculated date dimension |

The dataset contains sales information for 2025.

## 4. Data Modeling

Relationships established:

- Products (1) → Orders (*)
- Customers (1) → Orders (*)
- DateTable (1) → Orders (*)

The model uses a one-to-many relationship structure.

## 5. Key DAX Measures

- Total Sales
- Total Profit
- Total Orders
- Profit Margin
- Previous Month Sales
- Month-over-Month Growth %
- Product Rank
- Previous Year Sales
- Year-over-Year Growth %
- Running Total Sales
- Sales Contribution %
- Sales Target
- Target Achievement %
- Target Variance

## 6. Dashboard Pages

### Page 1 – Executive Summary
Overall business KPIs, performance highlights, management recommendations, and page navigation.

### Page 2 – Sales Overview
Overall sales performance, KPI cards, monthly sales, top products, and interactive slicers.

### Page 3 – Monthly Analysis
Monthly sales and growth analysis.

### Page 4 – Product Analysis
Product category, product profit, regional sales, and sales channel analysis.

### Page 5 – Advanced Sales Analytics
Running total sales, monthly growth, product contribution, Top 5 products by profit, regional contribution, and sales target analysis.

## 7. Key Business Results

| Metric | Result |
|---|---:|
| Total Sales | ₹27,814,835 |
| Total Profit | ₹6,571,135 |
| Total Orders | 600 |
| Profit Margin | 23.62% |
| Sales Target | ₹30,000,000 |
| Target Achievement | Approximately 92.72% |

## 8. Business Insights

- Total sales are approximately ₹2.78 crore.
- Total profit is approximately ₹65.71 lakh.
- The overall profit margin is approximately 23.62%.
- The project tracks performance against a ₹3 crore sample sales target.
- Product, regional, and sales channel performance can be compared interactively.

## 9. Limitations

- The available dataset contains only 2025 data, so a meaningful year-over-year comparison requires additional historical data.
- The ₹3 crore sales target is a sample project assumption, not a verified company target.

## 10. Future Enhancements

- Add multiple years of sales data.
- Introduce sales forecasting.
- Add customer segmentation analysis.
- Integrate real-time sales data.
- Develop additional profitability analysis.

## 11. Conclusion

This project demonstrates practical skills in data cleaning, data modeling, DAX calculations, interactive dashboard development, and business intelligence reporting using Power BI.