# Globalmart-supply-project
# GlobalMart Supply Chain Analytics

## Overview
Supply chain analysis for GlobalMart Ltd. (African markets) addressing delivery delays, inventory imbalance, and declining revenue. Raw data transformed into two interactive Power BI dashboards.

## Data
- **Source:** 2,090 order records → 2,010 after cleaning
- **Tools:** Excel → Power Query → Power BI (DAX measures)

## Methodology

### 1. Data Cleaning (Power Query)
- Removed 45 exact duplicate rows and 80 duplicate Order IDs
- Standardized text entries (e.g., "FASTTRACK" / "FastTrack" / "fasttrack" → "FastTrack")
- Resolved 5 mixed date formats to consistent date type
- Handled placeholder junk values ("?", "TBD", "#ERROR") across 9 numeric fields using business logic (e.g., Profit = Revenue − Cost)
- Applied conditional logic to populate missing values where possible

### 2. Data Modeling (DAX)
Built calculated measures for:
- **Delivery KPIs:** On-Time Delivery Rate, Late Delivery Rate, Average Shipping Time
- **Quality KPIs:** Damaged Goods Rate
- **Financial KPIs:** Total Revenue, Total Profit, Profit Margin %, Average Order Value
- **Operational KPIs:** Total Orders, Inventory Turnoveram

### 3. Dashboard Development (Power BI) _ not yet perfect regarding creation of dashboard still learnig across  hope to improve_
- **Page 1 — Supply Chain Operations:** Visuals for delivery performance by supplier, shipping mode, and product category with Region and Warehouse slicers
- **Page 2 — Business Performance:** Revenue, profit, and margin breakdowns by category, region, and supplier with interactive filtering

### 4. Data Limitation Handling
- ~50% of records had Ship Date earlier than Order Date — documented as source-data issue
- Affected rows excluded from shipping-time KPIs only; retained for revenue/profit analysis
- Column-swap tested and ruled out (implausible shipping windows)

## Key Findings
- **65.1%** late delivery rate — all suppliers and shipping modes underperform
- **Revenue down 73%** ($46M/mo → $12M/mo in 2024)
- **Profit margins stable** at 27–29% — pricing is not the issue
- **Inventory overstocked** — ~6x average order quantity across all categories

## Recommendations
- Investigate revenue decline
- Fix delivery operations
- Right-size inventory
- Maintain pricing
- Implement ongoing dashboard reporting
