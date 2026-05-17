# Superstore-Analytics-Project
This repository contains my Superstore Analytics Project.
📊 Sales & Profit Analysis — Superstore
An end-to-end Power BI dashboard built on the Superstore retail dataset, covering the full BI workflow: data ingestion, Power Query cleaning, star schema modeling, DAX measures, and interactive visualizations.
Show Image

Overview
This project demonstrates a complete business intelligence workflow in Power BI. The dashboard gives a quick picture of retail sales performance across regions, product categories, and customer segments — with all metrics updating dynamically through slicers.
MetricValueDataset rows9,994Date range2014 – 2017Total Sales$2.30MTotal Profit$286.40KProfit Margin12.5%Unique Orders5,009

What's Inside
superstore-powerbi/
│
├── SuperstoreDashboard.pbix     # Power BI report file
├── Superstore.xlsx              # Source dataset (Superstore retail data)
└── README.md

Tech Stack

Power BI Desktop — report building and publishing
Power Query (M) — data cleaning and Date table generation
DAX — all KPI measures (CALCULATE, SUMX, FILTER, DIVIDE, IF, DISTINCTCOUNT)
Data model — star schema (Orders fact table + Date dimension)


Data Preparation
All cleaning was done in Power Query before loading data into the model.

Date columns (Order Date, Ship Date) parsed using English (UK) locale to correctly handle DD-MM-YYYY format
Postal Code kept as Text to preserve leading zeros
Order ID, Customer ID, Product ID kept as Text — alphanumeric identifiers, never aggregated
Numeric columns (Sales, Profit, Discount) set to Decimal Number
Zero nulls in the dataset — no missing value treatment required
A Date table was generated in Power Query using M code, covering 2011–2018, with columns for Year, Month Number, Month Name, Quarter, and Week Number. Marked as Date Table in Model view.


Data Model
Star schema with Orders as the central fact table.
Date (dimension)
  └── Date[Date]  →  Orders[Order Date]   (one-to-many)
The Date table relationship enables time intelligence DAX functions and correct month sorting on the line chart. Only one active relationship exists between Date and Orders — Ship Date analysis would use USERELATIONSHIP() in DAX if needed.

DAX Measures
All measures are stored in a dedicated Measures table to keep the model organized.
dax-- Core KPIs
Total Sales   = SUM(Orders[Sales])
Total Profit  = SUM(Orders[Profit])
Total Orders  = DISTINCTCOUNT(Orders[Order ID])
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
Avg Discount  = AVERAGE(Orders[Discount])

-- CALCULATE — filter context override
Technology Sales = CALCULATE([Total Sales], Orders[Category] = "Technology")
West Sales       = CALCULATE([Total Sales], Orders[Region] = "West")

-- FILTER — row-level condition
Profitable Sales = CALCULATE([Total Sales], FILTER(Orders, Orders[Profit] > 0))

-- SUMX — row-by-row calculation
Revenue After Discount = SUMX(Orders, Orders[Sales] * (1 - Orders[Discount]))

-- IF — classification
Profit Tier = IF([Profit Margin] >= 0.20, "High", IF([Profit Margin] >= 0.10, "Medium", "Low"))

DIVIDE is used instead of / throughout to handle divide-by-zero scenarios gracefully.
DISTINCTCOUNT on Order ID is used for order volume because one order contains multiple product rows — 5,009 unique orders from 9,994 rows.


Dashboard Visuals
VisualFieldsPurposeKPI Card × 4Total Sales, Total Profit, Total Orders, Profit MarginAt-a-glance business summaryClustered Bar ChartCategory / Sub-Category vs Total SalesCompare performance across product linesLine ChartMonth Name vs Total Sales + Total ProfitIdentify seasonality and trendsSlicer × 3Region, Segment, CategoryCross-filter all visuals simultaneously
Canvas size: 1280 × 720 (16:9). Theme: Executive.

Key Insights

Technology is the highest-grossing category and the most profitable
Furniture has strong sales volume but the weakest profit margin — driven by high discounting in Tables and Bookcases sub-categories
Q4 seasonality is visible in the trend line — November and December consistently spike across all years
Consumer segment accounts for the largest share of orders, but Corporate drives higher average order value


How to Run

Download and install Power BI Desktop (free)
Clone this repository
Open SuperstoreDashboard.pbix in Power BI Desktop
If prompted to refresh data, point the source to Superstore.xlsx in the repo root


Learning Outcomes
This project covers the core skills tested in data analyst interviews:

Power Query data cleaning and transformation
M code for custom table generation
Star schema data modeling
DAX time intelligence and filter context
Dashboard design and layout for stakeholder presentation
