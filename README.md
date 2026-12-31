FreshCart Retail — Sales & Data Quality Audit (Excel / Google Sheets)

Business Problem

Audit raw Q1 order logs to clean data entry anomalies, identify top-performing categories and return bottlenecks, and compare Average Order Value (AOV) across four Indian metro hubs.

Data Cleaning & Preparation

• Removed 1 exact duplicate transaction (ORD-1002), preventing ₹2,250 in inflated net sales.
• Standardized inconsistent text casing/whitespace (TRIM, PROPER) and mixed date formats (YYYY-MM-DD).
• Imputed missing discount values (0%), corrected a negative unit entry on a returned item (ORD-1006), and excluded Returned and Cancelled orders from realized Net_Revenue.

Key Insights

• Total Realized Net Revenue: ₹80,162 across 7 delivered orders (out of 10 unique orders).
• Category Concentration: Electronics generated 85.2% (₹68,260) of total net revenue.
• High Apparel Returns: Apparel recorded a 66.7% return rate (2 of 3 orders returned), eroding ₹5,100 in gross sales.
• Regional AOV Gap: Bengaluru recorded the lowest delivered AOV at ₹2,250, driven by low-ticket grocery orders, compared to ₹18,500 in Pune and ₹15,790 in Chennai.

Actionable Recommendations

1. Audit Apparel Sizing & Descriptions: Investigate the 66.7% return rate in Apparel to reduce reverse-logistics losses.
2. Introduce Bengaluru Bundle Promotions: Pair high-frequency grocery items with household essentials to lift Bengaluru's ₹2,250 AOV.
3. Enforce Input Validation: Add dropdowns for City and Status and non-negative rules for Units in the order capture sheet.
