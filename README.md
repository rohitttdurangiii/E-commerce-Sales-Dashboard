An interactive dashboard that tracks sales performance, customer behaviour and product trends for an e-commerce business.

📁 File: Ecommerce_dashboard.pbix

Business questions answered
How are sales, quantity and average unit price changing year over year?
Which stores, divisions and locations generate the most revenue?
Who are the active and returning customers, and how many new customers join each month?
Which products sell the most?
Report pages

Page 1: Year-wise Analysis

KPI cards: Total Sales, Total Quantity, Avg Unit Price, Customers, with YoY % for each
Monthly sales (column chart) and monthly quantity / avg price (line charts)
Customer-wise sales (donut), customers by month (stacked area)
Store location map and division-wise sales
Year slicer for interactive filtering

Page 2: Customer & Product Insights

Active Customers, Returning Customers %
Active customers by order bucket (pie)
Year-wise quantity sold (funnel)
Monthly new customers vs quantity sold (line)
Location-wise total sales (ribbon chart)
Product-wise description table (unit price, total price, quantity)
Key insights

🔧 Fill these from your dashboard:

Total Sales: [value], Total Quantity: [value], Customers: [value]
Sales grew [x]% year over year, peaking in [month]
Returning customers make up [x]% of the customer base
Top location: [location], top division: [division]
Data model

Star schema:

            time_dim
               |
customer_dim — fact_table — store_dim
               |
          DAX MEASURES

Key DAX measures: TOTAL SALES, TOTAL QTY, AVG UNIT PRICE, CUSTOMERS, ACTIVE CUSTOMERS, RETURNING CUSTOMERS %, MONTHLY NEW CUSTOMERS, % YOY SALES, % YOY QTY, % YOY AVG PRICE, % YOY CUSTOMER
🛠️ Skills demonstrated
Data cleaning and transformation (Power Query)
Data modelling (star schema, relationships)
DAX measures and KPIs
Interactive visuals: maps, treemaps, waterfall, funnel, ribbon, scatter, KPI cards
Slicers, filters and dashboard storytelling
▶️ How to open
Install Power BI Desktop (free, Windows only)
Clone or download this repository
Open the .pbix file of the project you want
