🎨 Asian Paints — Executive, Regional, Product, Dealer & Trend Analytics Dashboard
Power BI-Based Sales Modelling, DAX KPI Analysis, Forecasting, Visualisation & Interactive Reporting Project

"Turn raw sales data into clear insights and smarter decisions."

Author: Gosai Kishal
Project File: pr_5.pbix

📋 Table of Contents
📌 Overview
🎯 Problem Statement
✨ Key Features
🏗️ Project Structure
🔄 Project Workflow
📥 Part A — Dataset & Preparation
📊 Part B — Analysis, Visualisation & Dashboard
🛠️ Tech Stack
📈 Results & Insights
🚀 How to Use
🏆 Advantages
👤 Author
🙏 Acknowledgements
🔗 Project Files
📸 Screenshots
📌 Overview

The Asian Paints Executive Dashboard is an interactive five-page Microsoft Power BI report built on a synthetic paint-industry sales dataset: 300,000 invoices, 500 products, 5,000 dealers and 4 years of data (2022–2025).

It covers executive KPIs against target, regional performance (Region → Zone → State → City), product analytics, dealer performance and trends with a six-month revenue forecast.

This project demonstrates how to:

Model sales, targets, inventory and dealer visits in a star schema.
Write DAX for revenue, profit, margin, target achievement, YoY growth, YTD and inventory value.
Create hierarchies and field-parameter-style slicers (Region hierarchy and Product hierarchy).
Build map, treemap, scatter, combo, line, donut and matrix visuals.
Add a forecast line to the revenue trend.
Build a consistent left-hand filter panel and navigation menu.
🎯 Problem Statement

Objective: Analyse a paint manufacturer's sales, profit, targets, products and dealers, and present performance in an interactive Power BI dashboard for executives.

Task	Skills Tested	Project Implementation
1. Dataset Import	Multi-file CSV loading	12 CSV tables loaded
2. Data Preparation	Power Query	Promoted headers, typed columns, built date helper columns
3. Data Modelling	Star schema	Facts linked to product, region, dealer, customer and date dimensions
4. Executive KPIs	DAX, formatting	Revenue, Profit, Margin, Orders, Target Achievement cards (₹ Cr)
5. Target Tracking	Achievement analysis	Revenue vs Target by month and by region; scorecard
6. Regional Analysis	Geography, hierarchy	Filled map, contribution %, margin heat map
7. Product Analytics	Ranking, inventory	Top 10 products, category contribution, inventory value, scatter
8. Dealer Analytics	Dealer KPIs	Dealer visits, revenue per dealer, top cities and dealers
9. Trends & Forecasting	Time intelligence	FY comparison, YTD, YoY growth, 6-month forecast
✨ Key Features
Feature	Description
💰 Total Revenue (₹ Cr)	Sum of NetSales
📈 Total Profit (₹ Cr)	Sum of ProfitAmount
💹 Profit Margin	Profit ÷ Revenue
🧾 Total Orders	Distinct invoices
🎯 Target Achievement	Revenue ÷ Revenue Target
🧮 Executive Scorecard (vs Target)	Margin, profit and revenue achievement, vs PY growth
🌳 Revenue by Category	Treemap
📉 Monthly Revenue Trend	Line chart
🆚 Revenue vs Target	Combo chart (monthly and by region)
🗺️ Regional Maps	Filled maps by state
🔥 Profit Margin Heat Map	Matrix by Region and State
📊 Revenue Contribution %	Share of total by region and state
🏆 Product Revenue / Profit (Top 10)	Bar charts
🔵 Revenue vs Profit Analysis	Scatter with trend line
📦 Average Inventory Stock & Value (Cr)	Opening/closing stock × cost
🏪 Dealer Visit Trends	Visits and orders booked over time
🥇 Top 10 Dealers / Top 5 Cities	Dealer rankings
🧩 Revenue by Dealer Type	Combo chart with margin and achievement
🔁 FY Comparison & YTD	Revenue and profit by month
🔮 Revenue Forecast (Next 6 Months)	Line chart with Power BI forecast
🎚️ Filters Panel	Date range, Region, Zone, State, City, Category, Sub Category, Product, Dealer Type
🏗️ Project Structure
📦 asian-paints-dashboard/
│
├── 📄 pr_5.pbix                          ← Main Power BI report
│   ├── Page 1 (Executive Overview)       ← KPIs, scorecard, revenue by category, trend, map
│   ├── Page 2 (Region Performance)       ← Region > Zone > State > City analysis
│   ├── Page 3 (Product Analytics)        ← Product > Subcategory > Product
│   ├── Page 4 (Dealer Performance)       ← Dealer visits, revenue per dealer, top dealers
│   └── Page 5 (Trends & Forecasting)     ← FY comparison, YoY, YTD, forecast
│
├── 📁 Dataset/                           ← Source CSV files (not embedded)
│
└── 📄 README.md                          ← Project documentation
Report Pages
Page	Title on Report	Contents
1	Executive Overview	Revenue, Profit, Margin, Orders, Target Achievement; Revenue by Category treemap; monthly trend; revenue vs target; map; executive scorecard
2	Region Performance	Region/State/Zone/City slicers; revenue vs target by region; revenue contribution tables; maps; profit margin heat map; Region/Zone/State/City hierarchy slicer
3	Product Analytics	Revenue and profit top 10 products; category contribution donut; top-product table; average inventory value by category; Revenue vs Profit scatter; Product/Sub Category hierarchy
4	Dealer Performance	Total Dealer Visits, Revenue per Dealer (Lakh); Top 10 Dealers; Revenue Per Dealer; dealer visit type donut; dealer visit trends; revenue by dealer type; Top 5 Cities; dealer map
5	Trends & Forecasting	Monthly revenue and profit FY comparison; YTD revenue; YoY growth trend; executive scorecard; 6-month revenue forecast
🔄 Project Workflow
 12 CSV Source Files
        │
        ▼
 Power Query (headers, types, date helpers)
        │
        ▼
 Star-Schema Data Model
 (FactSales · FactTargets · FactInventory · FactDealerVisits)
 (DimProduct · DimRegion · DimDealer · DimCustomer · DimDate)
        │
        ▼
 DAX Measures (Measure Table + Formatted Measure Table)
        │
        ├───────┬────────┬────────┬────────┐
        ▼       ▼        ▼        ▼        ▼
   Executive Region   Product   Dealer   Trends &
   Overview  Perform. Analytics Perform. Forecasting
        │       │        │        │        │
        └───────┴────────┼────────┴────────┘
                         ▼
             Interactive 5-Page Dashboard
📥 Part A — Dataset & Preparation
📝 1. Dataset
Table	Rows	Purpose
FactSales	300,000	Invoice-level sales: quantity, sales amount, discount, net sales, cost, profit
FactTargets	30,000	Revenue and profit targets by date, region and product
FactInventory	100,000	Opening and closing stock by product and region
FactDealerVisits	100,000	Visit type, sales rep, revenue generated
DimProduct	500	Product, category (7), sub category
DimRegion	150	Region, Zone, State, City
DimDealer	5,000	Dealer name, type, city, state
DimCustomer	100,000	Customer and type
DimDate	1,461	Calendar 01 Jan 2022 – 31 Dec 2025
ProductCostMaster	500	Manufacturing, packaging, transportation cost
MarketingCampaigns	1,000	Campaign budget and spend
Hierarchy, Product Hierarchy	–	Helper tables for the hierarchy slicers
🧹 2. Data Preparation (Power Query)
Promoted headers and set types on all tables.
On the fact tables, duplicated the date column, converted it using a locale, and renamed it, so there is a true date alongside DateKey.
Created Month Year and YearMonth in DimDate.
Created separate measure tables (Measure Table, Formatted Measure Table) to keep numeric measures and formatted display measures apart.
🔗 3. Data Model Relationships
From	To
FactSales[ProductID / DealerID / CustomerID / RegionID / DateKey]	DimProduct, DimDealer, DimCustomer, DimRegion, DimDate
FactTargets[ProductID / RegionID / DateKey]	DimProduct, DimRegion, DimDate
FactInventory[ProductID / RegionID / DateKey]	DimProduct, DimRegion, DimDate
FactDealerVisits[DealerID / DateKey]	DimDealer, DimDate
ProductCostMaster[ProductID]	DimProduct[ProductID] (one-to-one)
📊 Part B — Analysis, Visualisation & Dashboard
💳 4. DAX Measures
Measure	Logic
oTotal Revenue	SUM(FactSales[NetSales])
oTotal Profit	SUM(FactSales[ProfitAmount])
oProfit Margin	Profit ÷ Revenue
oTotal Orders	DISTINCTCOUNT(InvoiceID)
oTarget Achievement	Revenue ÷ SUM(RevenueTarget)
oProfit Achievement (%)	Profit ÷ SUM(ProfitTarget)
oRevenue Contribution (%)	Revenue ÷ revenue across all selected regions (ALLSELECTED)
oRevenue / Profit YoY Growth (%)	Current vs SAMEPERIODLASTYEAR
oYTD Revenue FY …	TOTALYTD with 31 March year end
oAvg Inventory Stock	Average of (opening + closing) ÷ 2
oAvg Inventory Value (Cr)	Average stock × product cost (manufacturing + packaging + transport)
oTotal Dealers, oAvg Revenue per Dealer (Lakh)	Dealer-level productivity
oTotal Dealer Visits, oOrders Booked	Dealer activity
Formatted Measure Table measures	Text versions with "₹ … Cr" and % formatting for cards
📉 5. Charts & Visuals
Page	Visuals
1	Treemap (revenue by category), Line (monthly trend), Combo (revenue vs target), Filled map (state), Table (executive scorecard)
2	Combo (revenue vs target by region), Filled maps, Matrix (revenue contribution), Matrix (margin heat map)
3	Bar (top 10 revenue, top 10 profit), Donut (category contribution), Table (top products), Column (inventory value), Scatter (revenue vs profit)
4	Bar (top 10 dealers), Column (revenue per dealer), Donut (visit type), Line (visit trends), Combo (revenue by dealer type), Bar (top 5 cities), Map
5	Line (monthly revenue FY comparison), Line (monthly profit FY comparison), Line (YTD revenue), Line (YoY growth), Line (6-month forecast), Matrix (scorecard)
🎚️ 6. Filters & Interactivity
Left filter panel: Category, Sub Category, Product, Dealer Type, Region, Zone, State, City.
Top filters: Date range (between slicer), Region, Region hierarchy, Product hierarchy.
Left navigation menu: Overview, Regional Performance, Product Analytics, Dealer Performance, Trends & Forecasting.
🛠️ Tech Stack
Tool / Feature	Purpose
📊 Microsoft Power BI Desktop	Report and dashboard
🧹 Power Query	Cleaning and typing data
🧮 DAX	KPIs, target achievement, time intelligence, inventory value
🔗 Star Schema	Facts and dimensions
🔮 Forecasting	6-month revenue forecast
🗺️ Maps, Treemap, Combo, Scatter, Matrix	Visual analysis
🎚️ Slicers & Buttons	Interactivity
📈 Results & Insights

Calculated from the loaded data (no filters applied):

Metric	Value
Total revenue (net sales)	₹701.66 Cr
Total profit	₹228.03 Cr
Profit margin	32.50%
Total orders (invoices)	300,000
Revenue target	₹7,549.67 Cr
Target achievement	9.29%
Dealers	5,000 across 28 states and 316 cities
Products	500 (7 categories)
Dealer visits	100,000

Revenue by year (₹ Cr): 2022 – 174.42 · 2023 – 175.27 · 2024 – 175.80 · 2025 – 176.17 (about +0.5% a year).

Revenue by category (₹ Cr): Putty 115.45 · Interior Emulsion 113.83 · Wood Finish 102.16 · Industrial Coating 102.04 · Primer 98.96 · Exterior Emulsion 89.11 · Waterproofing 80.12.

Revenue by region (₹ Cr): West 171.98 (highest) · Central 135.86 · East 135.81 · North 131.92 · South 126.09.

Dealer mix: Distributor 1,020 · Retail 1,019 · Silver 1,002 · Premium 992 · Gold 967.

Things to check before submitting

Target achievement of 9.29% looks unrealistic. Revenue is ₹701.66 Cr but the summed target is ₹7,549.67 Cr (roughly 10× higher). Check the scale of RevenueTarget in the source, or explain that the targets are synthetic.
Financial-year measures: oRevenue FY 2023-24 and FY 2022-23 filter on the calendar year (DimDate[Year] = 2024 / 2023), while the YTD measures use a 31 March year end. A true April–March FY needs a fiscal-year column. Also, FY 2024-25 and 2025-26 are not shown even though data runs to Dec 2025.
Unused table: MarketingCampaigns (and its Budget/Spend data) is loaded but I could not find a measure or visual that uses it. Remove it or add a marketing ROI visual.
Forecast is Power BI's built-in line-chart forecast, so it is a statistical extrapolation, not a business plan. Mention this if asked.
Source paths are local. Update them if the CSVs move.
🚀 How to Use
Open pr_5.pbix in Microsoft Power BI Desktop.
If prompted, point Power Query to the CSV folder, then click Refresh.
Start on Executive Overview for KPIs, scorecard and category revenue.
Use the left menu to open Regional Performance, Product Analytics, Dealer Performance and Trends & Forecasting.
Use the date range, Region/Zone/State/City, Category and Dealer Type slicers to explore.
Use the Region or Product hierarchy slicers to switch the level of detail.
🏆 Advantages
Advantage	Detail
🎯 Executive-Ready	KPIs, scorecard and target tracking on one page
🧮 Advanced DAX	YoY, YTD, contribution %, inventory value
🗺️ Multi-Level Geography	Region → Zone → State → City
🏪 Dealer Insights	Visits, revenue per dealer, top cities and dealers
🔮 Forecasting	Six-month forward revenue view
🎚️ Interactive	Filter panel, hierarchy slicers, navigation
👤 Author

Gosai Kishal 🎓 Role: Student | Power BI & Data Analysis Enthusiast

🛠️ Skills Demonstrated:

Data Modelling (Star Schema)
Advanced DAX & Time Intelligence
Forecasting
Data Visualisation
Interactive Executive Dashboards

"Good dashboards don't just show data — they make the next question easier to ask."

🙏 Acknowledgements
Dataset: Synthetic paint-industry sales dataset (sales, targets, inventory, dealers, marketing). Add the exact source if provided by your institute.
Tool: Microsoft Power BI Desktop.
🔗 Project Files

Access the project explanation video:

📂 https://drive.google.com/file/d/1jFd2Uq9Q5MhKasFMhybjvzi61xxRndY9/view?usp=sharing

📸 Screenshots

Screenshot 1 — Executive Overview !

<img width="791" height="545" alt="page 1" src="https://github.com/user-attachments/assets/18aeb690-d2ef-4fc9-862c-15e2b0b7f94f" />


Screenshot 2 — Region Performance !

<img width="810" height="552" alt="page 2" src="https://github.com/user-attachments/assets/0c79e5ac-ba16-4983-b23e-07cfee3469eb" />


Screenshot 3 — Product Analytics !

<img width="868" height="541" alt="page 3" src="https://github.com/user-attachments/assets/14a87e84-1033-4eca-aac6-7a4d0ff1593d" />


Screenshot 4 — Dealer Performance !

<img width="827" height="605" alt="page 4" src="https://github.com/user-attachments/assets/3e620569-1b70-4204-b31a-b7277f2275b6" />


Screenshot 5 — Trends & Forecasting !

<img width="817" height="567" alt="page 5" src="https://github.com/user-attachments/assets/743ce3d1-72a3-4967-86db-4506b5b33c66" />


Made with ❤️ and ☕

Last updated: 30 November, 2026
