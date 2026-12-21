# Power BI Sales Performance Analysis

## Project Overview

This project presents an interactive Sales Performance Analysis dashboard developed using Microsoft Power BI. It analyses e commerce sales data to evaluate revenue performance, customer purchasing behaviour, product category performance, regional sales distribution and delivery efficiency.

The project demonstrates practical skills in data cleaning, data transformation, data modelling, DAX calculations, data visualisation and business intelligence reporting.

## Project Objectives

The main objectives are to:

1. Analyse overall sales performance and revenue trends.
2. Evaluate order volume and average order value.
3. Understand customer purchasing behaviour and repeat purchases.
4. Compare sales performance across product categories and regions.
5. Examine customer ratings and delivery performance.
6. Translate data findings into actionable business recommendations.

## Tools and Technologies

- **Microsoft Power BI Desktop:** Dashboard development and data visualisation.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Measures, calculated columns and customer segmentation.
- **Microsoft Excel:** Dataset inspection and preliminary analysis.
- **GitHub:** Project documentation and version control.

## Dataset Description

The dataset contains e commerce sales transaction records with the following fields:

| Field | Description |
|---|---|
| order_id | Unique order identifier |
| order_date | Date of the order |
| customer_id | Customer identifier |
| product_category | Product category |
| region | Sales region |
| quantity | Quantity purchased |
| unit_price | Price per unit |
| discount | Discount applied |
| payment_method | Payment method |
| delivery_days | Delivery duration |
| customer_rating | Customer satisfaction rating |
| revenue | Recorded sales revenue |

## Data Preparation and Modelling

The data preparation process included:

- Inspecting and validating the dataset.
- Checking for duplicate records and missing values.
- Correcting date formats and data types.
- Creating a dedicated date dimension table.
- Establishing relationships between the date dimension and sales fact table.
- Creating a customer summary table.
- Deriving customer segments based on recorded purchasing behaviour.

The data model uses a sales fact table supported by a date dimension and a customer summary table.

## Key Performance Indicators

The dashboard includes five primary KPIs:

1. **Total Sales:** Sum of recorded revenue.
2. **Total Orders:** Distinct count of order identifiers.
3. **Average Order Value:** Total sales divided by total orders.
4. **Total Customers:** Distinct count of customer identifiers.
5. **Average Customer Rating:** Average recorded customer rating.

Additional measures include total quantity, average discount and average delivery days.

## Dashboard Features

The interactive dashboard includes:

- Monthly Sales Trend
- Sales by Product Category
- Customer Rating by Category
- Sales by Region
- Customer Segmentation
- Average Delivery Days by Region

Interactive slicers allow users to filter the analysis by:

- Order Date
- Region
- Product Category
- Customer Segment

A separate Business Insights and Recommendations page presents the interpretation of findings and proposed management actions.

## Key Findings

The analysis produced the following headline results:

| Metric | Result |
|---|---:|
| Total Sales | Approximately $5.11M |
| Total Orders | Approximately 5,000 |
| Average Order Value | Approximately $1.02K |
| Unique Customers | 989 |
| Returning Customers | 950 |
| One Time Customers | 39 |
| Average Customer Rating | 2.98 / 5 |
| Average Delivery Days | 6.12 |

Approximately 96.1% of the customers in the analysed records are classified as returning customers, based on having multiple recorded orders.

The average customer rating also highlights an opportunity to investigate customer experience and improve service quality.

## Business Recommendations

Based on the analysis, the project proposes five management priorities:

1. Strengthen customer retention through loyalty initiatives and personalised promotions.
2. Investigate customer feedback and improve customer satisfaction.
3. Optimise delivery operations and investigate regional fulfilment delays.
4. Align inventory and promotional activities with product category demand.
5. Develop targeted sales and distribution strategies for individual regions.

## Data Limitations

The dataset does not contain cost of goods sold, operating expenses or an explicit profit field. Consequently, profit and profit margin cannot be calculated reliably.

It also contains product categories rather than individual product names, so individual product rankings are outside the scope of this analysis.

Customer segmentation is based on the purchasing records available in this dataset and should not be interpreted as verified lifetime customer retention.

## Repository Structure

```text
PowerBI-Sales-Performance-Analysis/
│
├── Dataset/
│   └── Raw/
│
├── Dashboard/
│   └── Sales_Performance_Analysis.pbix
│
├── Images/
│   └── dashboard-preview.png
│
├── Reports/
│   └── business-insights-report.pdf
│
└── README.md
```

## Project Deliverables

- Interactive Power BI dashboard.
- Dashboard preview image.
- Business insights and recommendations report.
- Project documentation.

## Conclusion

This project demonstrates how transactional sales data can be transformed into meaningful business intelligence. By combining data preparation, dimensional modelling, DAX and interactive visualisation, the analysis provides management with a structured view of sales performance, customer behaviour and operational efficiency.

The project also highlights the importance of data quality,