# Superstore Sales & Profitability Analysis in Power BI

## Project Overview

This project involves an in-depth analysis of the Global Superstore dataset. The primary objective is to create a dynamic and interactive Power BI dashboard that provides key insights into sales performance, profitability, and geographical trends to support data-driven business decisions.

---

## Problem Statement

The management team requires a clear overview of the company's performance. They need to identify:
*   Key performance indicators (KPIs) such as total sales, profit, and profit margin.
*   The top-performing product categories and regions.
*   Areas of low profitability that may require strategic intervention.
*   Sales and profitability trends over time.

---

## Tools Used

*   **Power Query:** For data cleaning, transformation, and creating calculated columns (`Profit Margin`, `Processing Days`).
*   **Power BI:** For creating interactive data visualizations and the final dashboard.
*   **DAX (Data Analysis Expressions):** Implicitly used by Power BI for aggregations like Sum and Average.

---

## Data Cleaning and Preparation

In Power Query, the following steps were taken to prepare the data for analysis:
1.  **Data Type Correction:** Ensured all columns had the correct data types (e.g., dates, decimals, whole numbers).
2.  **Column Enrichment:** Created new calculated columns:
    *   `Profit Margin`: `[Profit] / [Sales]`
    *   `Processing Days`: `[Ship Date] - [Order Date]`
3.  **Removed Duplicates & Errors:** Checked for and handled any inconsistencies in the dataset.

---

## Dashboard Sneak Peek

Here is a screenshot of the final interactive dashboard:

![Superstore Dashboard](Superstore_Dashboard.png)

---

## Key Insights & Recommendations

1.  **Consistent Growth & Efficiency:** The company shows strong year-over-year sales growth. Notably, the **Office Supplies** category, while not the highest in sales volume, is the most efficient category with the highest average profit margin.
    *   **Recommendation:** Focus marketing efforts on scaling the high-margin Office Supplies category.

2.  **Geographic Hotspots:** North America and Europe are the dominant markets for both sales and profit. However, conditional formatting on the map reveals that several smaller markets in **Central America and Southeast Asia** offer exceptionally high profit margins.
    *   **Recommendation:** Explore targeted expansion or investment in these high-efficiency emerging markets.

3.  **Product Profitability:** While the Technology category drives significant sales, the Furniture category shows a comparatively low profit margin.
    *   **Recommendation:** Conduct a deeper analysis into the product mix and pricing strategy for the Furniture category to improve its profitability.

---
