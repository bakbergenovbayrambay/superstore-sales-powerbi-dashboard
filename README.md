# 📊 US Superstore Sales & Profitability Analytics (Power BI)

![Dashboard Preview](dashboard_preview.png)

## 📌 Project Overview
An end-to-end interactive business intelligence dashboard built in **Microsoft Power BI** to analyze retail sales performance, profit margins, regional distribution, and product category trends across the United States (2014–2017).

## 📈 Key Business Metrics (KPIs)
* **Total Sales:** $2,297,201
* **Total Profit:** $286,397 (12.47% Overall Profit Margin)
* **Total Orders:** 5,009 unique orders (9,994 line items)
* **Total Quantity Sold:** 37,873 units

## 🔍 Key Insights & Findings
* **Top Performing Category:** **Technology** leads both revenue ($836.2K) and profit ($145.5K), followed by **Office Supplies** ($719.0K sales, $122.5K profit).
* **Margin Bottleneck:** **Furniture** generates high revenue ($742.0K) but suffers from a very low profit margin ($18.5K profit / ~2.49% margin) due to heavy discounting.
* **Regional Leaders:** The **West** region is the strongest market ($725.5K sales, $108.4K profit), while the **Central** region shows the lowest profitability ($39.7K profit).

## 🛠️ Tools & Technical Skills Applied
* **Power Query:** Data cleaning, type formatting, and date parsing.
* **Data Modeling & DAX:** Calculated measures for Total Sales, Total Profit, Profit Margin %, YoY Growth, and Order Counts.
* **Data Visualization:** Interactive KPI cards, regional map/bar breakdowns, category profitability comparisons, and dynamic slicers (Year, Region, Segment, Ship Mode).

## 📂 Repository Structure
* `Superstore_Sales_Dashboard.pbix` — Main Power BI Desktop report file.
* `superstore_sales_data.csv` — Raw dataset (9,994 records, 21 attributes).
* `dashboard_preview.png` — Visual snapshot of the executive dashboard.
