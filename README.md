UK Online Retail Sales Analysis Dashboard

An Excel and Power Query data-analysis project that explores historical sales, customers, products, countries, and cancellation activity for a UK-based online retailer.











Project overview

This project analyzes transaction data from an online retailer that sells gifts and household products to customers in multiple countries. The purpose is to transform raw transaction lines into business insights that support sales planning, customer analysis, product monitoring, and cancellation investigation.

The project was completed as a portfolio project for developing practical data-analyst skills.

Business questions

The analysis answers the following questions:


When does the company generate the most merchandise revenue?

•
Which countries contribute the most revenue?

•
Which customers generate the highest revenue?

•
Which products have the highest sales volume?

•
How many orders or transaction lines are cancelled?

•
Which records represent merchandise, postage, adjustments, exceptions, or unknown descriptions?

•
What actions could improve sales planning and customer value?

Dataset

The project uses the public 

Online Retail dataset from the UCI Machine Learning Repository.

•
Time period: 1 December 2010 to 9 December 2011

•
Rows: 541,909 transaction lines

•
Original columns: 8

•
Business area: Online retail

•
Source citation: Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. 

https://doi.org/10.24432/C5BW33

One row represents a transaction line. A single invoice can contain multiple rows, so distinct invoice counts are used when measuring orders.

Tools used

•
Microsoft Excel

•
Power Query

•
Excel Tables

•
PivotTables

•
PivotCharts

•
Slicers and timeline filters

•
Excel formulas

Data preparation

The following preparation steps were applied:

•
Checked missing descriptions and customer IDs.

•
Reviewed zero and unusual unit prices.

•
Checked negative quantities and cancellation records.

•
Preserved the raw source data.

•
Created a revenue field:

Plain Text


Revenue = Quantity × UnitPrice



•
Identified cancellations from invoice numbers beginning with C.

•
Classified transaction lines into business categories:

•
Merchandise

•
Cancellation

•
Postage/Shipping

•
Operational Adjustment

•
Operational Exception

•
Unknown



•
Excluded blank customer IDs from customer-level visuals while retaining them for transaction-level analysis.

Dashboard KPIs

The dashboard contains the following KPIs. Final values should be read from the default, unfiltered dashboard view.

KPI
Definition
Merchandise Revenue
Revenue from non-cancelled merchandise lines
Completed Orders
Distinct invoice numbers without cancellation
Active Customers
Distinct non-blank customer IDs
Units Sold
Sum of quantity for non-cancelled merchandise lines
Cancellation Rate
Cancelled distinct invoices divided by all distinct invoices




Dashboard visuals

The dashboard includes:

•Monthly revenue trend

•Revenue by country

•Top customers by revenue

•Top products by units sold

•Cancellation status by transaction lines or invoices

•Country, date, line-type, and cancellation slicers

The default dashboard view should have all slicers cleared. Slicers can then be used to explore a specific country, period, line type, or cancellation status.


Recommendations

1.Plan inventory and operating capacity before the highest-revenue months.

2.Create a retention strategy for high-value customers using revenue, repeat orders, and recency.

3.Monitor high-volume products and compare unit sales with revenue, product cost, and profit margin.

4.Investigate cancellation patterns by month, country, stock code, and transaction description.

Limitations

•The dataset does not contain product cost or profit margin.

•Inventory levels and stockout information are not available.

•Marketing campaigns cannot be tested because campaign data is not included.

•Delivery performance and customer satisfaction data are unavailable.

•Customer demographics are not provided.

•Some descriptions are blank or represent operational records rather than products.

•The data covers 2010–2011 and should not be presented as current company performance.

•The description classification rules are suitable for this portfolio project and should be validated with business owners before financial reporting.

Repository structure

Plain Text


uk-online-retail-analysis/
├── README.md
├── dashboard/
│   └── online-retail-dashboard.xlsx
├── report/
│   ├── analysis-report.docx
│   └── stakeholder-presentation.pptx
├── images/
│   └── dashboard-preview.png
└── data/
    └── README.md



The data/README.md file should contain the official UCI dataset link and citation. Do not upload confidential data, passwords, API keys, or private company information.
 
How to view the project

1.Download the Excel dashboard from the dashboard folder.

2.Open the Dashboard sheet.

3.Clear all slicers to view the full dataset baseline.

4.Use the country, date, line-type, and cancellation controls to explore the analysis.

5.Read the report for definitions, findings, recommendations, and limitations.

Author

Yogeshwaran R
B.Tech Artificial Intelligence and Data Science
linkedin URL (( for more information https://www.linkedin.com/in/yogesh-waran-r-a234753a6?utm_source=share_via&utm_content=profile&utm_medium=member_android)
