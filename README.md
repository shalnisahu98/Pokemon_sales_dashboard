🎮 Pokémon Sales Dashboard | Power BI
📊 Project Overview

The Pokémon Sales Dashboard is an interactive business intelligence project developed using Microsoft Power BI. The dashboard provides insights into sales performance, revenue, profit, product performance, regional sales, and store performance.

The main objective of this project is to analyze sales data and present meaningful business insights through interactive visualizations and KPI cards.

🎯 Project Objectives
Analyze overall sales and profit performance.
Track total orders and product quantities sold.
Compare sales across different regions.
Identify top-performing Pokémon products.
Analyze monthly sales trends.
Compare sales across product categories.
Evaluate profit performance across different stores.
📁 Dataset Information

The project uses a CSV file containing sales transaction data.

Dataset Details:

Total Rows: 2,740
Total Columns: 10
Data Format: CSV
Dataset Columns
Column Name	Description
OrderID	Unique order identification
Date	Date of transaction
Store	Store location
Region	Sales region
Product	Product name
Category	Product category
Quantity	Number of units sold
UnitPrice	Price per unit
Sales	Total sales amount
Cost	Total product cost

An additional Profit column was created using:

dax
Profit = Sales - Cost

🛠️ Tools & Technologies Used
Microsoft Power BI Desktop
Power Query Editor
DAX (Data Analysis Expressions)
CSV Dataset
Data Visualization
📈 Dashboard KPIs

The dashboard includes the following key performance indicators:

Total Sales: Overall revenue generated.
Total Orders: Total number of unique orders.
Total Quantity: Total units sold.
Total Cost: Overall cost of products sold.
Total Profit: Overall profit generated.
📊 Dashboard Visualizations

The dashboard contains the following visualizations:

Visualization	Purpose
Sales by Region	Compares sales across regions
Sales by Product	Displays product-wise sales
Monthly Sales Trend	Shows monthly sales performance
Sales by Category	Compares category-wise sales
Profit by Store	Analyzes store-wise profitability
Product Sales Table	Displays product, category, sales and profit
🧮 DAX Measures

The following DAX measures were used to calculate key business metrics.

Total Sales
dax
Total Sales = SUM(Sales[Sales])

Total Cost
dax
Total Cost = SUM(Sales[Cost])

Total Profit
dax
Total Profit = SUM(Sales[Profit])

Total Quantity
dax
Total Quantity = SUM(Sales[Quantity])

Total Orders
dax
Total Orders = DISTINCTCOUNT(Sales[OrderID])

Profit Margin
dax
Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)

🎛️ Interactive Features

The dashboard includes interactive slicers for:

Region
Store
Category
Product
Date

These filters help users explore sales performance based on different business dimensions.

🔍 Key Business Insights

The dashboard helps users:

Identify regions generating higher sales.
Discover top-selling products.
Understand monthly sales patterns.
Compare product category performance.
Identify stores generating higher profits.
Monitor overall business performance through KPIs.

Note: Actual business conclusions should be added after examining the underlying data and filter context.

📷 Dashboard Preview

!Pokémon Sales Dashboard

🚀 How to Use This Project
Download or clone this repository.
Open the .pbix file using Power BI Desktop.
If prompted, update the CSV data source path.
Refresh the dataset.
Explore the dashboard using the interactive slicers and charts.
📂 Project Structure
text
Pokemon-Sales-Dashboard/
│
├── README.md
│
├── Dataset/
│   └── Sales.csv
│
├── Dashboard/
│   └── Pokemon_Sales_Dashboard.pbix
│
└── Screenshots/
    └── dashboard.png

👨‍💻 Project Conclusion

This project demonstrates the use of Power BI for transforming raw sales data into an interactive and informative business dashboard.

It showcases data cleaning, data transformation, DAX calculations, KPI development, and interactive data visualization.

The dashboard makes it easier to understand sales performance and identify important business trends.

Project Name: Pokémon Sales Dashboard

Tool: Microsoft Power BI
<img width="974" height="556" alt="Screenshot 2026-12-31 150425" src="https://github.com/user-attachments/assets/478e9204-8e57-4a5c-8204-e6c233d462a7" />


Dataset: Sales CSV (2,740 Rows, 10 Columns)

Project Type: Data Analytics & Business Intelligence
