# KPI definitions

All revenue KPIs use **Delivered orders only**. The workbook table is called `Overall_Ecom` and the date table `DimDate`.

| KPI | Definition | DAX |
|---|---|---|
| Total Orders | All orders | `DISTINCTCOUNT(Overall_Ecom[Order_ID])` |
| Net Revenue | Delivered orders amount | `CALCULATE(SUM(Overall_Ecom[Total_Amount]), Overall_Ecom[Order_Status] = "Delivered")` |
| Delivered Orders | Orders with status Delivered | `CALCULATE(DISTINCTCOUNT(Overall_Ecom[Order_ID]), Overall_Ecom[Order_Status] = "Delivered")` |
| Avg Order Value | Net revenue per delivered order | `DIVIDE([Net Revenue], [Delivered Orders])` |
| Units Sold | Units on delivered orders | `CALCULATE(SUM(Overall_Ecom[Quantity]), Overall_Ecom[Order_Status] = "Delivered")` |
| Unique Customers | Customers with at least one order | `DISTINCTCOUNT(Overall_Ecom[Customer_ID])` |
| Cancellation Rate | Cancelled orders / all orders | `DIVIDE(CALCULATE(COUNTROWS(Overall_Ecom), Overall_Ecom[Order_Status] = "Cancelled"), COUNTROWS(Overall_Ecom))` |
| Return Rate | Returned orders / all orders | same pattern with "Returned" |
| Avg Rating | Average rating (delivered orders) | `AVERAGE(Overall_Ecom[Rating])` |
| Avg Delivery Days | Order date to delivery date | `AVERAGE(Overall_Ecom[Delivery_Days])` |
| Coupon Usage % | Orders with a coupon / all orders | `DIVIDE(CALCULATE(COUNTROWS(Overall_Ecom), NOT(ISBLANK(Overall_Ecom[Coupon_Code]))), COUNTROWS(Overall_Ecom))` |
| Revenue L12M | Net revenue, last 12 months of data | `CALCULATE([Net Revenue], DATESINPERIOD(DimDate[Date], MAX(Overall_Ecom[Order_Date]), -12, MONTH))` |
| Revenue Prior 12M | Net revenue, the 12 months before that | `CALCULATE([Net Revenue], DATESINPERIOD(DimDate[Date], EDATE(MAX(Overall_Ecom[Order_Date]), -12), -12, MONTH))` |
| Growth L12M % | Last 12 months vs prior 12 months | `DIVIDE([Revenue L12M] - [Revenue Prior 12M], [Revenue Prior 12M])` |

**Why rolling 12 months?** The data starts in June 2024, so a calendar year-over-year comparison would compare a full year with a partial one.
