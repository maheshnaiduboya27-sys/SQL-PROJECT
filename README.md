# Project Title : Bike Store Sales Analysis Using SQL

Problem Statement : The bike store generates large volumes of data related to customers, products, orders, inventory, stores, and staff. Without a structured database and efficient SQL queries, it becomes difficult to analyze sales performance, monitor inventory, identify top-selling products, evaluate customer purchasing behavior, and make informed business decisions.

Project Objective : The objective of this project is to design a relational database, establish relationships between tables using primary and foreign keys, and perform SQL analysis to generate meaningful business insights that support better decision-making.

TOOLS AND TECHNOLOGY USED :
| Category        | Technology                   |
| --------------- | ---------------------------- |
| Database        | MySQL                        |
| SQL IDE         | MySQL Workbench              |
| Language        | SQL                          |
| Dataset         | Bike Store Sales CSV Dataset |
| Version Control | Git                          |
| Repository      | GitHub                       |

TABLES : Brand,Categories,Products,Customers,Orders,Order_Items,Stores,Staffs,Stocks

Sales Insights

  -Identified the top 10 most expensive bike products.
  
  -Analyzed products priced above and below specific price ranges.
  
  -Calculated the average, maximum, and minimum product prices.
  
  -Generated revenue by product using sales transaction data.
  
Customer Insights

  -Identified customers located in California.
  
  -Found customers who placed orders.
  
  -Identified customers who never placed any orders.
  
  -Analyzed customer distribution across different states.
  
Product Insights

  -Identified Trek brand products.
  
  -Counted the number of products available for each brand.
  
  -Counted products available in each category.
  
  -Calculated average product price by brand.
  
Inventory Insights

  -Calculated the total stock available across all stores.
  
  -Analyzed inventory using the Stocks table.
  
Business Performance Insights

  -Displayed complete order details by combining Customers, Orders, Stores, and Staff tables.
  
  -Generated revenue reports using SQL JOIN operations.
  
  -Ranked products based on price using Window Functions.
  
  -Compared current product prices with previous and next prices using LAG() and LEAD().
  
  -Created reusable database views for customer information.
  
  -Improved query performance using indexes.
