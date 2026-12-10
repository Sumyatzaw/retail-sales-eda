# Explanatory Data Analysis of US Retail Product Sales

An exploratory data analysis of 200,000 US retail order line items from January 2023 to December 2024, answering 8 business questions about revenue, profit, and customer behaviour.

**Author:** Su Myat Zaw

## What this project does

The client is a mid-size, multi-category retailer in the United States with plenty of transactional data but no dedicated analytics team. This analysis turns that raw data into decisions: which product lines to invest in, where margins are being left on the table, and how demand moves over time and geography.

## Dataset

- **Source:** US Retail Product Sales Dataset
- **Rows:** 200,000 individual order line items
- **Period:** January 2023 – December 2024
- **Categories:** Electronics, Home & Furniture, Clothing & Apparel, Accessories
- **Columns (14):** Order_ID, Order_Date, Customer_Name, City, State, Region, Country, Category, Sub_Category, Product_Name, Quantity, Unit_Price, Revenue, Profit

Each row is one customer order, with customer, location, product, quantity, price, revenue, and profit.

## Business questions

1. Which categories bring in the most revenue, and are the highest-revenue categories also the most profitable?
2. How has monthly revenue trended across 2023–2024?
3. Do profit margins differ meaningfully by region within each category?
4. Which individual products are the biggest revenue drivers?
5. Does ordering a larger quantity per order come with a different profit margin?
6. Does the day of the week affect the average order value?
7. Which sub-categories are the most profitable, within their category?
8. What share of revenue comes from repeat customers vs. one-time buyers?

## Key findings

- Prioritise margin-focused growth in **Clothing & Apparel** and **Accessories** rather than chasing more Electronics volume — Electronics revenue growth barely moves profit.
- No region-specific pricing action is currently justified — margin is uniform nationwide.
- Treat the top 10 products (including Tempur-Pedic Mattress, Instant Pot, and MacBook Air) as priority SKUs for inventory and supplier planning, given their outsized share of revenue.
- Don't expect quantity-based discounting or day-of-week promotions to move profitability based on this dataset.

See Section 8 (Discussion and Conclusion) and Section 9 (Recommendations) in the notebook for the full discussion.

## How to view

👉 [View the notebook in your browser](https://htmlpreview.github.io/?https://github.com/Sumyatzaw/retail-sales-eda/blob/main/retail-sales-eda.html) — this renders the full notebook with code, tables, and charts.

Note: if you click the file in the repo file list above, GitHub shows the HTML code, not the rendered page. Use the link above, or download the file and open it locally.

The analysis uses Python and pandas (aggregation, resampling, pivoting, ranking, correlation, and categorical reindexing).

## Files

| File | Description |
| --- | --- |
| [retail-sales-eda.html](https://github.com/Sumyatzaw/retail-sales-eda/blob/main/retail-sales-eda.html) | Full Jupyter notebook, exported as HTML |
| [README.md](https://github.com/Sumyatzaw/retail-sales-eda/blob/main/README.md) | This overview |
