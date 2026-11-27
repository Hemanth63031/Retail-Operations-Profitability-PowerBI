# Retail Operations & Profitability Command Center (Power BI)

An interactive 3-page Power BI executive dashboard designed to give leadership, sales managers, and supply chain teams end-to-end visibility into revenue performance, customer value, and inventory risk.

## Business Objective
Retail stakeholders often struggle with fragmented reporting across finance, sales, and warehouse operations. This project unifies those domains into a single star-schema data model to answer three core questions:
1. **Executive Leadership:** How healthy are our revenue, profit margins, and year-over-year growth?
2. **Sales Managers:** Which regions and days of the week drive the highest revenue and customer value?
3. **Supply Chain Managers:** Which products are at immediate risk of stocking out, and how efficiently is inventory turning over?

---

## Dashboard Pages & Key Metrics

### 1. Executive Summary
* **KPIs Tracked:** Total Revenue (`₹3.62M`), Total Orders (`2,000`), Total Profit (`₹1.20M`), Profit Margin (`33.12%`)
* **Visuals:** YoY Revenue Growth % by Year (`2025: -3.10%`, `2026: -2.55%`), Top 5 Performing SubCategories by Profit, and interactive Year filtering.
![Executive Summary](executive_summary.png)

### 2. Customer & Sales Insights
* **KPIs Tracked:** Average Order Value (`₹1.81K`), Total Orders (`2,000`), Active Customers (`200`), Customer Lifetime Value (`₹18.10K`)
* **Visuals:** Total Revenue by Region (`West` leading at `₹1.08M`), chronological Day-of-Week sales trend (`Sunday–Saturday`), and interactive Region & Year slicers.
![Customer & Sales Insights](customer_sales_insights.png)

### 3. Inventory & Operations
* **KPIs Tracked:** Return Rate (`7.55%`), Avg Shipping Delay (`4.04 Days`), Inventory Turnover Ratio (`3.23`), Stockout Risk Count (`16 SKUs`)
* **Visuals:** Inventory Turnover Ratio by Category (`Furniture` highest at `4.60`) and an actionable **High Risk (Reorder)** exception table flagging SKUs where `StockOnHand <= ReorderLevel` along with exact unit shortfalls.
![Inventory & Operations](inventory_operations.png)

---

## Data Model & Architecture
Built using a **Star Schema** in Power BI Desktop (`Retail_Operations_Raw_Data.xlsx`):
* **Fact Table:** `Orders_Data` (2,000 transactions)
* **Dimension Tables:** `Products_Data` (50 SKUs), `Customers_Data` (200 customers), and a custom DAX `Calendar` table (`2024–2026`)
* **Relationships:** One-to-many (`1:*`), single-direction filtering from dimensions to the fact table.

---

## Key DAX Measures
```dax
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

Inventory Value = 
SUMX('Products_Data', 'Products_Data'[StockOnHand] * 'Products_Data'[CostPrice])

Inventory Turnover Ratio = DIVIDE([Total Cost], [Inventory Value], 0)

Stockout Risk Count = 
COUNTROWS(
    FILTER(
        'Products_Data',
        'Products_Data'[StockOnHand] <= 'Products_Data'[ReorderLevel]
    )
)
```
 
## Tools & Skills Demonstrated
Power BI Desktop — Star Schema data modeling, Page Navigation, and interactive slicers

DAX — Time intelligence (YoY Growth), iterators (SUMX), filtering (FILTER, COUNTROWS), and safe division (DIVIDE)

Power Query — Data type standardization and schema preparation
