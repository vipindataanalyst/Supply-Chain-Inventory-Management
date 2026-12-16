# Supply Chain & Inventory Management (Power BI)

An interactive **Power BI** dashboard built with **Live Power Query** and **DAX** to monitor FY 2024–25 supply chain operations across Enterprise & Retail segments—tracking On-Time In-Full (OTIF) delivery rates, regional warehouse stock valuation, stockout SKU reduction, supplier lead times, and reorder alerts.

## Dashboard Preview
![Supply Chain & Inventory Management Dashboard](supply_chain_inventory_dashboard.png)

## Key Performance Indicators (FY 2024–25)
| Metric | Value | YoY Trend / Target |
| :--- | :--- | :--- |
| **On-Time Delivery (OTIF)** | 95.6% | +3.4% YoY |
| **Inventory Value** | ₹86.4 Lakhs | 18 Days Cover |
| **Stockout SKUs** | 1.2% | -2.1% Reduced |
| **Average Lead Time** | 3.2 Days | -0.8 Days Faster |
| **Inventory Turnover Ratio** | 8.4x | Target: >7.5x |

## Key Operational Insights
- **Warehouse Fulfillment Growth:** On-Time Fulfillment improved steadily from **92.4% (Jan)** to **98.2% (Dec)**, averaging **95.6%** across FY 2024–25 alongside Dispatch Efficiency rising to **97.1%**.
- **Stock Health Status:** **74% (₹63.94 L)** of inventory remained healthy **In Stock**, **18% (₹15.55 L)** was **In Transit**, and **8% (₹6.91 L)** triggered **Reorder Alerts** to prevent stockouts.
- **Regional Hub Distribution:** **Mumbai (₹21.6 L)**, **Delhi NCR (₹18.4 L)**, and **Bengaluru (₹15.8 L)** held **64.6%** of total warehouse inventory value.
- **Supplier Lead Time Variance:** **FMCG & Essentials (2.2 days)** and **Apparel & Retail (2.8 days)** moved fastest, while **Electronics & Tech (4.1 days)** and **Industrial Parts (3.6 days)** exceeded the **3.2-day** network average.

## Repository Files
- `README.md` – Project overview, KPIs, and supply chain insights
- `supply_chain_inventory_dashboard.png` – High-resolution Power BI dashboard visual
- `dax_measures.dax` – Custom DAX formulas for OTIF %, Stockout Rate, Inventory Cover, and Lead Time
- `supply_chain_summary.csv` – Aggregated monthly fulfillment, warehouse inventory, stock status, and lead time dataset

## Tools & Skills Used
- **Power BI Desktop** (Power Query ETL, Star Schema Data Modeling, DAX Supply Chain KPIs, Interactive Dashboarding)
