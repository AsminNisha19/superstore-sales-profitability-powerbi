# Superstore Sales, Profitability & Customer Analysis (Power BI)

An interactive two-page Power BI executive dashboard analyzing **$2.27M in revenue** and **$282.86K in net profit** across **4,931 orders** and **793 customers**, designed to uncover sub-category margin drag and discount-driven profit erosion.

---

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](page1_executive_overview.png.png)

### 2. Discount & Customer Analysis
![Discount & Customer Analysis](page2_discounts_customers.png.png)

---

## Key Business Insights
* **Top-Line Performance:** Generated **$2.27M** in total revenue with **$282.86K** net profit (**12.45% profit margin**) and an average order value of **$460.85**.
* **Sub-Category Margin Drag:** While *Phones* and *Chairs* drive top-line sales, *Tables* and *Bookcases* operate at a net loss despite steady order volume.
* **Discount Erosion:** Orders with **High (> 20%) discount bands** sharply compress profitability compared to Low (1%–20%) and No-Discount tiers.
* **Regional & Segment Concentration:** The **West** region leads overall profit, while the **Consumer** segment accounts for the largest share of revenue and active customers.

---

## Technical Highlights
* **Data Modeling:** Star-schema architecture connecting `vw_fact_sales` with dimension attributes (`Date`, `Customer`, `Product`, `Region`, `Segment`).
* **Custom DAX Measures:** Built dynamic KPIs (`Profit Margin %`, `Avg Order Value`, `Profit/Customer`, `Discounted Orders`, `Avg Discount %`) and a live `Active Filter Summary` subtitle card.
* **UI/UX Design:** Custom dark-mode themes, asymmetric 2+3 visual grid, custom pill-shaped dropdown slicers, and cross-page drill-down storytelling.

---

## How to Use
1. View the static multi-page report directly in `Superstore_Sales_Profitability_Dashboard.pdf`.
2. Or download `Superstore_Sales_Profitability_Dashboard.pbix` and open it in **Power BI Desktop** to interact with the Year, Region, Segment, Category, and Ship Mode slicers.
