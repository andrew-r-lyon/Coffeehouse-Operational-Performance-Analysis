# Coffeehouse Operational Performance Analysis

## Executive Summary

This project uses historical point-of-sale (POS) data to explore and analyze coffeehouse performance using Power Query and Power BI. Transactional data from multiple POS platforms was cleaned, standardized, consolidated, and modeled to support analysis of sales trends, product performance, and operational KPIs. The resulting dashboards provide stakeholders with a centralized view of business performance and created a foundation for informed and data-driven decision making. One particular analysis revealed that, contrary to managers' beliefs, house specialty lattes outperform seasonal drink offerings. Recommendations were made to improve marketing and development of specialty drinks to establish the coffee shop's brand within the community, and focus less on seasonal food and drink offerings.

## Business Problem

The coffeehouse generated sales data across multiple POS platforms over the past year, but the information was not consolidated or structured for meaningful performance analysis. This limited visibility into customer demand, product performance, and operational trends.

The objective of this project was to transform fragmented transactional data into an interactive business intelligence solution that could help stakeholders better understand business performance and make informed operational decisions.

## Methodology
1. Imported POS exports into Power Query. Cleaned, standardized, and consolidated datasets to establish a consistent analytical structure.
2. Developed a relational data model with fact and dimension tables to support flexible analysis across products, dates, and sales transactions.
3. Created calculated measures using DAX to evaluate sales performance, transaction volume, product contribution, and operational KPIs.
4. Designed interactive Power BI dashboards with visuals that effectively communicate performance trends and provide non-technical stakeholders with accessible, actionable insights.

## Skills & Tools

Power BI: Power Query, M Language, ETL, DAX, data modeling, calculated columns, visualization

## Results & Business Recommendations

The analysis established a consolidated reporting framework for evaluating coffeehouse sales and product performance, customer demand, and operational/KPI performance. Results and recommendations included, but were not limited to:

1. **House specialties outperform seasonal drinks.**
Two of the top five products sold (based on units sold and revenue) were house specialties, and by category, they accounted for 20% of sales, while seasonals only accounted for 10%. Because of this and customer feedback, I choose drinks from the seasonal menu to market as specialties that earn a permanent spot on the menu.

<img width="338" height="209" alt="Product Rank Table" src="https://github.com/user-attachments/assets/7644e3aa-97d2-4377-84ae-f1d5437d18c3" />


2. **Annual sales are lowest in July, and highest in October.**
July only accounted for 6% of annual revenue for 2025, and 7% for 2026. October consistently accounted for over 10%. I implemented a summer schedule of reduced operating hours to accomodate (see [Operating Hour Optimization](link) for more details).

<img width="249" height="226" alt="Item sales by month" src="https://github.com/user-attachments/assets/eb77ba23-d0c0-4693-a7a0-5eceaed5f2e5" />


## Next Steps 

Because I was the general manager, I had full operational authority to execute my own recommendations and follow up for further analysis. If I were to continue this project, I would:
- Further investigate external factors such as holidays, promotions, and operating hour changes that may influence sales patterns
- Obtain accounting reports with higher granularity to factor in labor costs, COGS, etc
- Standardize & schedule POS data exports to avoid future data cleaning and ensure an up-to-date data model

I believe these ongoing updates will provide increased clarity and direction for executive stakeholders, and operational strategy for managerial staff within the organization.

## Limitations

The analysis relies on exported POS data rather than direct database integration. Differences in data structure between POS platforms required additional cleaning and standardization. Product-level profitability and labor efficiency were also limited by the availability of detailed cost and labor data from the organization's accounting department.
