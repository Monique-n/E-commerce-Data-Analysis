# E-Commerce Transaction Data Analysis

##  Project Overview
This project demonstrates a complete data transformation pipeline and executive analytics dashboard built on an e-commerce transactional dataset containing over 500,000 retail records. Using **Power Query (ETL)** and **Excel**, raw, unstructured telemetry was cleaned, validated, and transformed into structured business intelligence.

---

##  Data Pipeline & Technical Workflows
* **ETL Engine (Power Query):**
  * Ingested raw transactional records (`OnlineRetail.csv`).
  * Removed duplicates and trimmed structural whitespace across categorical fields.
  * Tagged unregistered checkouts (`CustomerID` nulls) with placeholder ID `Unregistered`.
  * Filtered out non-operational zero-price records.
  * Built conditional logic (`Transaction_type`) to segregate standard **Sales** from **Cancellations**.
* **Exploratory Data Analysis (EDA):**
  * Calculated baseline parametric statistics (Mean, Standard Deviation) and non-parametric bounds (Min, Max, Quartiles).
  * Built relational Pivot Tables to analyze revenue concentration across products, geographic territories, and temporal cycles.

---

##  Executive Business Insights
1. **Geographic Revenue Concentration:** The **United Kingdom** represents **84.01%** of total net revenue (£8.19M out of £9.75M), highlighting domestic trade as the core business driver.
2. **Product Performance:** Top gift items such as the *Regency Cakestand 3 Tier* (£164.5k) and *White Hanging Heart T-Light Holder* (£99.6k) generate outsized gross margins.
3. **Operational Leakage:** Cancellation orders account for 3,836 invoices representing **~£894k in revenue adjustments**, indicating a need for checkout inventory validation.
4. **Seasonality Trajectory:** Transaction volumes peak significantly during Q4 (October–November) driven by holiday restocking cycles.

---

##  Repository Structure
```text
├── OnlineRetail.csv                       # Raw dataset
├── Online_Retail PowerQuery Cleaned.xlsx  # Full workbook (Power Query, EDA, Pivots, Dashboard)
├── Online_Retail_Dashboard.pdf            # Standalone executive dashboard export
└── README.md                              # Technical documentation
