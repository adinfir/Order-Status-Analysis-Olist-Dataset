# Order Status Analysis Olist Dataset
Analysis order status from dataset Olist
# Olist E-Commerce — Order Status Analysis

## Project Overview

This project explores order status and operational performance using the Olist Brazilian E-Commerce dataset. The analysis focuses on understanding order status distribution, comparing average time from order purchase to approval across order statuses, and identifying product categories with the highest percentage of canceled items.

Through this analysis, I aim to understand order processing patterns, evaluate approval time across different order statuses, and identify product categories with relatively high cancellation rates.

## Business Objectives

This project covers three business cases to evaluate order status and operational performance.

### Business Case 1: Order Status Distribution

**Objective:** Analyze the distribution of order statuses to understand the overall order lifecycle and identify the most common order statuses within the dataset.

### Business Case 2: Purchase-to-Approval Time by Order Status

**Objective:** Compare the average time between order purchase and order approval across different order statuses to understand differences in the approval process.

### Business Case 3: Canceled Items by Product Category

**Objective:** Calculate the percentage of canceled items and identify product categories with the highest cancellation percentages to highlight categories that may require further evaluation.

## Dataset

This project uses the Olist Brazilian E-Commerce Public Dataset from Kaggle.

**Main Tables Used:**
- `orders_dataset`
- `order_items_dataset`
- `products_dataset`
- `product_category_name_translation`

**Key Columns:**

- **Orders:**
  - `order_id`
  - `order_status`
  - `order_purchase_timestamp`
  - `order_approved_at`

- **Order Items:**
  - `order_id`
  - `order_item_id`
  - `product_id`

- **Products:**
  - `product_id`
  - `product_category_name`

- **Product Category Translation:**
  - `product_category_name`
  - `product_category_name_english`

**Data Scope:**
- Order status distribution includes all orders to describe the distribution of order statuses.
- Purchase-to-approval time is calculated from `order_purchase_timestamp` to `order_approved_at` and grouped by order status.
- 160 orders with missing `order_approved_at` are excluded from the second business case.
- Cancellation analysis is based on order items associated with canceled orders.
- Product categories are translated into English using the category translation dataset.
- Missing product categories are handled using the `unkown_` prefix followed by the last five characters of `product_id`, as implemented in the notebook.
- Cancellation percentages are calculated at the item level and grouped by product category.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Matplotlib Ticker
- Jupyter Notebook

## Analysis Workflow

1. **Import Libraries** — Import Python libraries needed for data analysis and visualization.
2. **Data Gathering** — Load the orders, order items, products, and product category translation datasets.
3. **Data Understanding** — Explore dataset structures, dimensions, column names, data types, and relationships between tables.
4. **Data Quality Assessment & Cleaning** — Check missing values and data inconsistencies. Handle missing approval timestamps and product categories based on the requirements of each business case.
5. **Data Preparation** — Prepare order status data, calculate purchase-to-approval time, merge order items with orders and product data, and translate product category names.
6. **Exploratory Data Analysis (EDA)** — Analyze order status distribution, average purchase-to-approval time by order status, and canceled item percentages by product category.
7. **Key Insights** — Highlight the main findings related to order status distribution, approval time, and canceled items.
8. **Business Implications** — Discuss potential areas for monitoring order processing and evaluating product categories with relatively high cancellation percentages.

## Key Findings

### Business Case 1: Order Status Distribution

- Orders with `delivered` status dominated the dataset, with **96,478 orders**.
- `shipped` ranked second, with **1,107 orders**.
- The distribution shows that delivered orders accounted for the largest share of order records, while other statuses represented considerably smaller portions of the dataset.

### Business Case 2: Purchase-to-Approval Time by Order Status

- Orders with `approved` status recorded the highest average purchase-to-approval time at **2.90 days**.
- `invoiced` recorded the lowest average purchase-to-approval time at **0.38 days**.
- Most other order statuses recorded an average purchase-to-approval time of less than one day.

### Business Case 3: Canceled Items by Product Category

- `sports_leisure` recorded the highest canceled item percentage at **9.41%**, representing **51 canceled items**.
- `housewares` ranked second, with a canceled item percentage of **9.04%**, representing **49 canceled items**.
- These results highlight differences in canceled item percentages across product categories and identify categories that may warrant further evaluation.

## Dashboard Preview

The dashboard brings together the main findings from this analysis, covering order status distribution, average purchase-to-approval time by order status, and canceled item percentages by product category.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/DashboardOrderstatusanalysis/DashboardOrderStatusAnalysis)**

### Dashboard Screenshot

![Order Status Dashboard](Dashboard/Dashboard_Order_Status_Analysis.png)

## Business Implications

- **Monitor order status distribution:** The dominance of delivered orders provides an overview of order completion performance. Monitoring order status distribution over time may help evaluate whether the overall order fulfillment process remains consistent.
- **Evaluate the approval process:** Differences in purchase-to-approval time across order statuses may provide a starting point for monitoring approval processes and identifying potential bottlenecks that could require further evaluation.
- **Review product categories with higher cancellation percentages:** The relatively high canceled item percentages in `sports_leisure` and `housewares` may warrant further investigation into product availability, fulfillment processes, or cancellation reasons to better understand factors associated with cancellations.

## Repository Structure

```text id="m7sk92"
Order-Status-Analysis-Olist-Dataset/
├── README.md
├── Order status analysis.ipynb
└── Dashboard/
    └── Dashboard_Order_Status_Analysis.png
```

## Conclusion

This analysis provides an overview of order status distribution, purchase-to-approval time across order statuses, and canceled item percentages by product category.

The findings show that delivered orders dominated the dataset, while average purchase-to-approval time varied across order statuses. The analysis also identified `sports_leisure` and `housewares` as the product categories with the highest canceled item percentages among the categories analyzed.

These findings provide a starting point for monitoring order processing performance and evaluating product categories with relatively high cancellation percentages.

## Project Category

**Data Analysis | E-Commerce | Order Status Analysis**

**Dataset:** Olist Brazilian E-Commerce Public Dataset
