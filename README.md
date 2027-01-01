# E-Commerce Sales Dashboard (Excel)

An interactive Excel dashboard built on 250,000 e-commerce orders (Jun 2024 to Jun 2026), using Power Query, the Power Pivot data model and DAX. It tracks revenue, customers, products and delivery performance with slicer-driven KPI cards.

![Dashboard overview](images/dashboard_overview.png)

## Business questions
1. Which categories, brands and states drive revenue?
2. Is the business growing?
3. How do customers pay, and how healthy is fulfilment (cancellations, returns, delivery time)?

## Dataset
Three tables: customers (40,000), products (2,000) and sales (250,000 orders). See [docs/data_dictionary.md](docs/data_dictionary.md).
Source: [Indian E-Commerce Sales Analytics Dataset (Kaggle)](https://www.kaggle.com/datasets/jatinkhandelwal112/indian-e-commerce-sales-analytics-dataset)

## Approach
1. **Power Query:** merged the customers, products and sales tables, cleaned the data and removed personal columns.
2. **Data model:** loaded to the Data Model only (the workbook shrank from about 90 MB to about 20 MB) and added a `DimDate` date table.
3. **DAX measures:** 14+ measures (see [docs/kpi_definitions.md](docs/kpi_definitions.md)).
4. **Dashboard:** KPI cards using CUBEVALUE formulas that respond to slicers, 7 PivotCharts, a state map and slicers for category, state, payment mode, tier and month.

## Key findings
| Measure | Result |
|---|---|
| Orders / delivered orders | 250,000 / 200,139 |
| Net revenue | about 474.2 Cr (4,741,566,354) |
| Average order value | 23,691 |
| Customers with orders | 39,914 (of 40,000) |
| Cancellation rate / return rate | 5.0% / 5.0% |
| Electronics share of net revenue | 72.6% |
| Top 10 brands share of net revenue | 85.8% |
| Payment mix | UPI 51.4%, COD 32.8% |
| Revenue growth, last 12 months vs prior 12 months | +0.6% (228.2 Cr vs 226.9 Cr) |

Revenue is flat: monthly net revenue stays at about 19 Cr, so growth depends on categories other than Electronics.

![Data model](images/data_model.png)

*Data model: Power Query merged the customers, products and sales files into one table (`Overall_Ecom`), which is related to a date table (`DimDate`) on `Order_Date`.*

## Repository structure
```
dashboard/   Excel workbook (Ecom_Dashboard.xlsx)
docs/        data dictionary and KPI definitions
images/      screenshots used in this README
```

## How to use
Open `dashboard/Ecom_Dashboard.xlsx` in Excel 2019 or Microsoft 365, enable the Data Model if prompted, and use the slicers at the top of the Dashboard sheet.

## Skills demonstrated
Power Query, data modelling, DAX, KPI design, PivotTables and PivotCharts, dashboard layout.

## Author
Kirubhakaran G, [LinkedIn](https://www.linkedin.com/in/kirubha-karan-4709711b2), gkirubhakaran24@gmail.com

