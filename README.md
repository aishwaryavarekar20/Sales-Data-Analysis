# Sales-Data-Analysis
## Description

Sales Data Analysis is an interactive Power BI dashboard that tracks sales performance across products, customers, promotions, and time. It turns raw transaction data into clear charts and tables, so you can see what sells, what earns profit, and how results change over time.

## Motivation

Sales data is only useful when people can read it quickly. Spreadsheets with thousands of rows make it hard to spot which products lead, which discounts pay off, or how one period compares to another. This project puts those answers on a few interactive pages, so decisions can be based on the numbers rather than guesswork.

## Overview

The report is organized into five pages:

| Page | What it shows |
|---|---|
| **Overview** | Main totals, profit vs. sales, sales trends, discounts by promotion, and sales by city |
| **Table visuals** | A detailed table of every sale, with filters for customer, promotion, date, and product |
| **Top/Bottom 5 Analysis** | The 5 best and 5 worst products by sales, profit, and quantity sold |
| **Comparison** | Sales, profit, and quantity side by side for two time periods |
| **Edit interactions** | A test page for checking how charts filter each other |

![Overview page](<img width="1282" height="727" alt="Sales Dashboard 1" src="https://github.com/user-attachments/assets/cbcae621-fb4b-40a7-a6c5-4087743193a5" />)

![Top and bottom 5 analysis page](<img width="1300" height="726" alt="Sales dashboard 2" src="https://github.com/user-attachments/assets/82f60e86-b022-4e32-8c93-061922302704" />)

![Comparison page](<img width="1290" height="728" alt="Sales dashboard 3" src="https://github.com/user-attachments/assets/66a103d2-5195-4cc9-96ac-2c6ef2bd1bf7" />)


## Data Model

The data is organized as one main table of sales transactions, linked to smaller tables that describe customers, products, promotions, and dates.

| Table | What it holds | Main fields |
|---|---|---|
| Fact Table | One row per sale | Order ID, Date, Net Sales, Profit, Units Sold, Discount, Product ID, CustomerID, PromotionID |
| Dim Customers | Customer details | Customer Name, City |
| Dim Product | Product details | Product Name |
| Dim Promotion | Promotion details | Promotion Name |
| Date Table 1 / Date Table 2 | Calendar for date filters | Date |
| Measures Table | Calculations used in the charts | Sum of net sales, Total Profit, Quantity Sold |

The Fact Table connects to the other tables using Product ID, CustomerID, and PromotionID.

## Key Metrics

| Metric | Meaning |
|---|---|
| Net Sales | Revenue after discounts |
| Profit | Profit earned on each sale |
| Units Sold | Number of products sold |
| Discount | Discount given on a sale, as an amount or a percentage |
| Order Count | Number of orders in the current filter |

## Features

- **Interactive filters**: slice by date, customer, product, or promotion.
- **Cross-filtering**: click any chart to filter the others on the page.
- **Top and bottom rankings**: find the strongest and weakest products quickly.
- **Period comparison**: compare two date ranges side by side.
- **Geographic view**: see sales by city on a map.
- **Discount analysis**: compare average discounts across promotions.

## Tools

| Tool | Used for |
|---|---|
| Power BI Desktop | Building the report, data model, and charts |
| DAX | Writing the calculations (measures) |
| Power BI Service | Optional: sharing the report online |
