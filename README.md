# Supermart Grocery Sales Dashboard

**Student:** Rajshree Patel | **Tool used:** Microsoft Excel

## 1. Project Overview

This project analyzes Supermart grocery sales data from 2015 to 2018 to evaluate sales performance, profitability, product category performance, discount patterns, and geographic trends.

The objective is to provide business insights through an interactive Excel dashboard, helping business stakeholders understand performance trends, identify areas requiring attention, and make informed decisions.

## 2. Dataset

- **Source:** Supermart Grocery Sales dataset.
- **Records:** 9,994 rows and 11 columns.
- **Date range:** 03-Jan-2015 to 30-Dec-2018.
- **Key fields:** Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit, and State.

The project brief was addressed through four analytical objectives:

1. **Overall Sales Performance:** Analyze total sales, total profit, category contribution, sales trends, and regional performance.
2. **Product Performance:** Identify high-performing categories and sub-categories based on sales and profitability.
3. **Profit and Discount Analysis:** Compare profitability across categories and regions and examine discount patterns in relation to profit.
4. **Geographic Performance:** Analyze sales and profit across states and cities and identify locations with comparatively lower profitability.

## 3. Data Preparation

The dataset was checked and prepared before performing the analysis.

- **Missing values:** Checked all 11 columns; no blank cells were found.
- **Duplicate records:** Checked for exact duplicate rows; none were found.
- **Data types:** Verified the numeric fields (Sales, Discount, and Profit) and confirmed that all 9,994 records contained valid numeric values.
- **Date formatting:** The Order Date column contained a mixture of text and Excel date values. Text dates were converted into valid Excel dates using the MDY format and standardized to `dd-mmm-yyyy`.
- **Date validation:** Verified the date values and sorted the records from oldest to newest.
- **Negative values:** Checked Sales, Discount, and Profit for negative values; none were found.
- **Text fields:** Reviewed customer, category, sub-category, city, region, and state fields for inconsistent naming or spelling.
- **Data organization:** Preserved the original dataset and created a separate cleaned dataset. The cleaned data was formatted as an Excel Table named `tbl_Supermart` for structured analysis.

## 4. KPI Definitions

The dashboard uses five key performance indicators (KPIs) to summarize overall business performance.

- **Total Sales:** Sum of sales generated across all orders.
  - Formula: `=SUM(tbl_Supermart[Sales])`
  - Result: ₹1,49,56,982.00

- **Total Profit:** Sum of profit generated across all orders.
  - Formula: `=SUM(tbl_Supermart[Profit])`
  - Result: ₹37,47,121.20

- **Profit Margin (%):** Percentage of total sales retained as profit.
  - Formula: `=Total Profit / Total Sales`
  - Result: 25.05%

- **Total Orders:** Count of non-empty Order IDs.
  - Formula: `=COUNTA(tbl_Supermart[Order ID])`
  - Result: 9,994

- **Average Order Value (AOV):** Average sales value per order.
  - Formula: `=Total Sales / Total Orders`
  - Result: ₹1,496.60
 
## 5. Dashboard Preview

![Supermart Grocery Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings

1. **Consistent Yearly Sales Growth:** Annual sales increased every year, rising from ₹29.76 lakh in 2015 to ₹49.78 lakh in 2018. This indicates an upward sales trend throughout the analyzed period.

2. **Leading Sales Category:** Eggs, Meat & Fish generated the highest category sales of ₹22.67 lakh, contributing approximately 15.16% of total sales.

3. **Regional Performance:** The West region recorded the highest sales (₹47.99 lakh) and highest profit (₹11.92 lakh). In contrast, the North region recorded unusually low sales of ₹1,254, which requires further investigation.

4. **Sub-Category Performance:** Health Drinks generated the highest sub-category sales (₹10.51 lakh) and profit (₹2.67 lakh), making it the strongest performer on both measures.

5. **Discount and Profit Patterns:** The 25% discount group recorded the highest total profit (₹1,64,579.47), while the 13% discount group had the highest average profit per order (₹396.23). Average profit did not follow a consistent upward or downward pattern across discount levels.

## 7. Recommendations

1. **Investigate North Region Performance:** Review the underlying North region records to understand the unusually low sales and profit figures. Validate the data before making regional business decisions.

2. **Review Sub-Category Profitability:** Evaluate the pricing, costs, and discount strategies of Soft Drinks and Cookies, which generate substantial sales but have profit margins below the overall margin of 25.05%.

3. **Study High-Performing Segments:** Examine the factors contributing to the strong sales and profitability of the West region and Health Drinks sub-category. Consider applying relevant business practices to other regions and sub-categories where appropriate.

4. **Evaluate Discount Strategies:** Compare both total and average profit across discount levels before changing discount policies. Higher discount levels should not automatically be assumed to generate higher profitability.

## 8. How to Use the Dashboard

The Excel dashboard includes interactive filters to explore sales performance across different time periods and regions.

- **Region Slicer:** Select a region to view the corresponding regional performance.
- **Date Timeline:** Select a date range to analyze performance over a specific period.
- **Clear Filters:** Remove the applied selections to return to the overall dataset view.

The dashboard charts update based on the selected filters, allowing users to explore changes in sales, profit, and product performance.

## 9. Limitations

- **No Individual Product Details:** The dataset contains Category and Sub Category fields but does not include individual product names. Therefore, product-level performance could not be analyzed, and sub-categories were used for detailed comparisons.
- **Limited State-Level Analysis:** The State column contains only one unique state value, so meaningful comparisons across states were not possible. Geographic analysis focused primarily on regions and cities.
- **Missing Order Information:** The dataset does not contain order status, payment method, or fulfillment details. Therefore, cancelled and returned orders, payment preferences, and fulfillment performance could not be evaluated.
- **Discount Analysis:** The analysis identifies patterns between discount levels and profit but does not establish a causal relationship.
- **Unusual Regional Values:** The North region has exceptionally low sales and profit figures compared with other regions. These values require further validation before drawing business conclusions.

   
