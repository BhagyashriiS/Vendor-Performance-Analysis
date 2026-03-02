📊 Vendor Performance & Purchase Contribution Dashboard
📌 Project Overview

This project presents an end-to-end Business Intelligence solution built using:

🐍 Python (Data Cleaning & Transformation)

📊 Power BI (Data Modeling & Dashboard Development)

The dashboard analyzes vendor performance, purchase contribution, stock turnover, profit margin, and sales metrics to help identify high-performing and low-performing vendors.

🎯 Business Objective

The goal of this project is to:

Identify top vendors by sales and purchase contribution

Analyze average profit margin by brand and vendor

Detect low stock turnover vendors

Track total sales quantity and revenue

Provide interactive filtering by Vendor and Brand

🧹 Data Cleaning (Python)

Data preprocessing was performed in Python before importing into Power BI.

Key Cleaning Steps:

Removed duplicate records

Handled missing values

Standardized vendor names

Created calculated columns

Aggregated vendor-level metrics

Exported cleaned datasets to CSV

This ensures:

Accurate KPI calculations

Proper relationships in Power BI

Reliable dashboard insights

🏗 Data Modeling (Power BI)

A star schema approach was implemented.

Dimension Table:

DimVendor

Unique Vendor Names

Used for slicers and filtering

Fact Tables:

PurchaseContribution

VendorSalesSummary

LowTurnOverVendor

BrandPerformance

Relationships:

DimVendor → All fact tables (1 → *)

This allows:

Proper filter propagation

No blank visuals

Consistent slicer behavior

📊 Dashboard Features
🔹 KPIs

Total Sales

Total Purchase Dollars

Average Profit Margin

Average Stock Turnover

🔹 Visualizations

Donut Chart (Purchase Contribution %)

Clustered Bar Chart (Top Vendors)

Brand vs Sales Analysis

Stock Turnover by Vendor

Sales Quantity by Vendor

Interactive slicers (Vendor & Brand)

📈 Key Insights Generated

Identified vendors contributing highest purchase percentage

Detected vendors with low stock turnover

Compared brand-level profitability

Evaluated vendor performance across multiple KPIs

🧠 DAX Measures Used

Example: Purchase Contribution %

Purchase Contribution % =
DIVIDE(
    SUM(PurchaseContribution[TotalPurchaseDollars]),
    CALCULATE(
        SUM(PurchaseContribution[TotalPurchaseDollars]),
        ALLSELECTED()
    )
)

This ensures contribution is calculated based on selected vendors.

🛠 Tools & Technologies

Python (Pandas, NumPy)

Jupyter Notebook

Power BI Desktop

DAX

GitHub

📷 Dashboard Preview

(Add screenshots of your dashboard here)

🚀 What I Learned

Importance of proper data modeling (Star Schema)

Difference between fact and dimension tables

Filter context & ALL vs ALLSELECTED

Relationship cardinality (1 → *)

How slicers propagate filters

Handling duplicate keys in relationships

