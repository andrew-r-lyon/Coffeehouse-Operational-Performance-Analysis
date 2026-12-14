# Coffeehouse Operational Performance Analysis

## Executive Summary

This project uses historical point-of-sale (POS) data to develop an interactive business intelligence solution for analyzing coffeehouse performance. Using Power Query and Power BI, transactional data from multiple POS platforms was cleaned, standardized, consolidated, and modeled to support analysis of sales trends, product performance, and operational KPIs. The resulting dashboards provide stakeholders with a centralized view of business performance and a foundation for more informed operational decision-making.

## Business Problem

The coffeehouse generated sales data across multiple POS platforms, but the information was not consolidated or structured for meaningful performance analysis. This limited visibility into customer demand, product performance, and operational trends.

The objective of this project was to transform fragmented transactional data into an interactive business intelligence solution that could help stakeholders better understand business performance and make informed operational decisions.

## Methodology

- **Data Extraction & Transformation:** Imported POS exports from Square and Dripos into Power Query. Cleaned, standardized, and consolidated datasets to establish a consistent analytical structure.
- **Data Modeling:** Developed a relational data model with fact and dimension tables to support flexible analysis across products, dates, and sales transactions.
- **DAX Development:** Created calculated measures to evaluate sales performance, transaction volume, product contribution, and operational KPIs.
- **Data Visualization:** Designed interactive Power BI dashboards to communicate performance trends and provide stakeholders with accessible, actionable insights.

## Skills & Tools

- Microsoft Power BI
- Power Query (ETL)
- DAX
- Data Modeling & Relationships
- Data Cleaning & Transformation
- KPI Development
- Exploratory Data Analysis
- Dashboard Design & Data Storytelling
- Business Performance Analysis

## Results & Business Recommendations

The analysis established a consolidated reporting framework for evaluating coffeehouse performance and identifying patterns in customer demand and product sales.

The resulting dashboards support stakeholder evaluation of:

- **Sales Performance:** Monitor revenue trends over time and compare performance across reporting periods.
- **Product Performance:** Identify high- and low-performing menu items to inform menu simplification, pricing, and product decisions.
- **Customer Demand:** Evaluate transaction patterns by day of the week and identify variations in purchasing activity.
- **Operational Performance:** Track key performance indicators to support labor planning and broader operational decisions.

The reporting framework provides a foundation for more consistent, data-informed management decisions rather than relying exclusively on anecdotal observations.

## Next Steps & Limitations

- Incorporate ingredient-level cost data to develop more accurate product profitability analysis.
- Integrate labor hours and payroll data to evaluate sales per labor hour and staffing efficiency.
- Develop automated data refresh processes to reduce manual preparation and reporting.
- Expand historical reporting to identify longer-term seasonal trends.
- Further investigate external factors such as holidays, promotions, and operating hour changes that may influence sales patterns.

**Limitations:** The analysis relies on exported POS data rather than direct database integration. Differences in data structure between POS platforms required additional cleaning and standardization. Product-level profitability and labor efficiency were also limited by the availability of detailed cost and labor data.
