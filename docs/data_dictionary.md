# Data dictionary

The dataset has three tables: **customers** (40,000 rows), **products** (2,000 rows) and **sales** (250,000 rows, one product per order).
Orders cover 1 Jun 2024 to 30 Jun 2026.

## customers
| Column | Description |
|---|---|
| Customer_ID | Unique customer key |
| Customer_Name, Email, Phone, Date_of_Birth, Pincode | Personal-style fields (not unique; not used in the analysis) |
| Gender, Age, Age_Group | Demographics |
| City, State | Customer location |
| Registration_Date | Date the customer registered |
| Customer_Tier | Silver (under 20K), Gold (20K to 50K) or Platinum (50K+) lifetime delivered spend |
| Total_Orders | Number of **delivered** orders (verified against the orders table) |
| Total_Spent | Spend on **delivered** orders (verified against the orders table) |

## products
| Column | Description |
|---|---|
| Product_ID | Unique product key |
| Product_Name, Category, Brand | Product attributes (7 categories, 33 brands) |
| Original_Price, Discount_Percent, Discount_Amount, Selling_Price | Price build-up (Selling_Price = Original_Price - Discount_Amount) |
| Stock_Quantity, Weight_kg | Inventory and weight |
| Avg_Rating, Total_Reviews | Catalogue-level rating information |

## sales
| Column | Description |
|---|---|
| Order_ID | Unique order key |
| Customer_ID, Product_ID | Keys to customers and products |
| Order_Date, Order_Time | When the order was placed |
| Delivery_Date | Filled for **every** order, including cancelled ones, so it is used for Delivered orders only |
| Quantity, Unit_Price, Order_Value | Order_Value = Quantity x Unit_Price |
| Shipping_Cost, Coupon_Code, Coupon_Discount | Shipping and coupon details (coupon on about 20% of orders) |
| Total_Amount | Order_Value + Shipping_Cost - Coupon_Discount (verified) |
| Payment_Mode | UPI, COD, Debit Card, Credit Card |
| Order_Status | Delivered, Cancelled, Returned, Shipped, Processing |
| Rating, Review_Text | Customer feedback, present on Delivered orders only |
| City, State, Customer_Age, Customer_Age_Group | Copied from customers (identical, so dropped in the SQL model) |

## Business rules used in every project
* **Net revenue = Total_Amount of Delivered orders only.**
* Delivery days are calculated for Delivered orders only.
* Customer-level columns (Total_Orders, Total_Spent) are never summed across order rows.
* Customer_ID is the only customer key (names and e-mails are not unique).
