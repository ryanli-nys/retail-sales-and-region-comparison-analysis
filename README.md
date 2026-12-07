# Retail Sales and Region Comparison Analysis

This project explores the sales performance of a apparel & footwear company by comparing sales performance across regions, product categories, and sales channels through an end-to-end business analytics pipeline: raw CSV ingestion and data cleaning in SQL, structured SQL analysis (aggregations, KPI calculations such as average selling price, and time-series trend analysis), and an interactive multi-page Power BI dashboard built on DAX measures. The analysis seeks to deliver actionable insights to support inventory planning, regional strategy, and retailer performance decisions.

## Project Overview

Apparel and footwear companies lose billions due to overproduction, with roughly 30% of clothing produced worldwide going unsold. This project uses SQL and Power BI to analyze historical sales data across regions, products, months, and retail channels to identify seasonal trends, regional product preferences, and differences between unit volume and revenue. The findings aim to inform better inventory planning, regional allocation, and retailer performance decisions.

## Dataset

| Attribute | Detail |
| :--- | :--- |
| Datasource (Synthetic) | https://www.kaggle.com/datasets/krishnavamsis/nike-sales |
| Rows | 9,360 |
| Columns | 9 |
| Total Sales | $11,619,146 |
| Total Units Sold | 241,984 |
| Coverage | Retailers, Sales Methods, Product Categories |

**Note**: This project is only limited to the Year 2021 in terms of data due to there not being enough data for 2020.

## Key Insights

The Northeast outsold the Southeast by about $377K (+18%), driven by volume (+23% units) rather than price (ASP only 5% lower), as it dominates physical channels (in-store and outlet) while the Southeast leans heavily on online sales. The regions also follow opposite seasonal patterns, with the Northeast peaking in December and the Southeast in September, which creates room for well-timed promotions and inventory planning. Foot Locker accounts for over a third of sales in both regions, so diversifying across other retailers would reduce the risk of losing the account.

## Tools and Skills

- SQL Server (Data cleaning, transformation & loading, stored procedures, derived columns)
- Power BI (Data visualization, DAX)

## How to View

The Power BI report is included as a `.pbix` file: `Nike_Sales_Dashboard.pbix`.

1. **Install Power BI Desktop.** It's free from the [Microsoft Store](https://www.microsoft.com/store/productId/9NTXR16HNW1T) or [Microsoft's download page](https://powerbi.microsoft.com/desktop/).
2.  **Download the file.** Open `Nike_Sales_Dashboard.pbix` in this repository and click **Download raw file** (or clone the repo).
3. **Open the file.** Double-click the `.pbix`, or open it from Power BI Desktop via **File > Open report**.
4. **Explore.** Use the arrows on the top of the pages or the page tabs at the bottom to switch between report pages (e.g., *Sales Sorted By Region*, *Comparison Across Regions*). Slicers and filters are interactive.

**Notes**
- Power BI Desktop runs on **Windows only**. Mac users can use a Windows virtual machine or upload the file to the Power BI web service (app.powerbi.com), which requires a free work or school account.
- The data is embedded in the file, so no database connection is needed to view the report.

## About the Data

The project uses a Nike sales dataset (Nike_Dataset.csv, 9,360 rows and 9 columns) loaded into a SQL table (nike_sales), where it was then transformed into 15 columns after deriving an additional 6 fields. Its main limitations are that some retailer and sales-method pairings were unrealistic (for example, online-only retailers showing in-store sales, which led to swapping Amazon for Dickies), so the data is most likely not fully real-world. Price per Unit is also assumed to be consumer-facing, and the derived product_gender field reflects the product's target gender, not necessarily the buyer's, so gender-based conclusions should be framed carefully.

