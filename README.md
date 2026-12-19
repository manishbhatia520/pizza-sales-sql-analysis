# 🍕 Pizza Sales Analysis Using SQL

## 📌 Project Overview

This project focuses on analyzing pizza sales data using **Microsoft SQL Server Management Studio (SSMS)**. The objective is to extract meaningful business insights by performing SQL-based data analysis and calculating key performance indicators (KPIs).

The analysis covers overall revenue, average order value, total pizzas sold, total orders, pizza category performance, and identification of the top and bottom 5 selling pizzas.

## 🎯 Project Objectives

- Analyze overall pizza sales performance.
- Calculate important business KPIs.
- Evaluate total revenue and average order value.
- Analyze total pizzas sold and total orders placed.
- Calculate average pizzas per order.
- Analyze pizza sales by category.
- Identify the top 5 best-selling pizzas.
- Identify the bottom 5 least-selling pizzas.

## 🛠️ Tools & Technologies

- **Microsoft SQL Server** – Database management.
- **SQL Server Management Studio (SSMS)** – Writing and executing SQL queries.
- **SQL (T-SQL)** – Data analysis and KPI calculations.

## 📊 Key Performance Indicators (KPIs)

The following KPIs were calculated using SQL queries:

| KPI | Description |
|---|---|
| Total Revenue | Total revenue generated from pizza sales. |
| Average Order Value | Average revenue generated per order. |
| Total Pizzas Sold | Total quantity of pizzas sold. |
| Total Orders | Total number of unique orders placed. |
| Average Pizzas Per Order | Average number of pizzas sold per order. |

## 🔍 SQL Analysis Performed

### 1. Total Revenue
Calculated the overall revenue generated from pizza sales using the `SUM()` aggregate function.

### 2. Average Order Value
Calculated average revenue per order using `SUM()`, `COUNT()` and `DISTINCT`.

### 3. Total Pizzas Sold
Calculated the total quantity of pizzas sold using `SUM(quantity)`.

### 4. Total Orders Placed
Counted the unique customer orders using `COUNT(DISTINCT order_id)`.

### 5. Average Pizzas Per Order
Calculated the average number of pizzas sold per order using SQL mathematical calculations and `CAST()` functions.

### 6. Pizza Sales by Category
Analyzed total pizza quantities across different pizza categories using `GROUP BY`.

### 7. Top 5 Best-Selling Pizzas
Identified the top 5 pizzas based on sales quantity using `TOP`, `GROUP BY`, and `ORDER BY DESC`.

### 8. Bottom 5 Least-Selling Pizzas
Identified the bottom 5 pizzas based on sales quantity using `TOP`, `GROUP BY`, and `ORDER BY ASC`.

## 💻 SQL Concepts & Functions Used

- SELECT Statements
- Aggregate Functions: `SUM()`, `COUNT()`
- `GROUP BY`
- `ORDER BY`
- `DISTINCT`
- `TOP`
- `CAST()`
- `DECIMAL`
- Mathematical Calculations
- KPI Analysis
- Data Aggregation

## 📈 Key Business Insights

The SQL analysis helps to:

- Understand overall pizza sales and revenue performance.
- Evaluate average customer order value.
- Measure total orders and pizza quantities sold.
- Compare sales performance across pizza categories.
- Identify the most popular pizza products.
- Identify the least popular pizza products.

## 📂 Project Structure

```text
pizza-sales-analysis-sql/
│
├── README.md
├── Pizza_Sales_Queries.sql
│
└── Screenshots/
    ├── KPI_Analysis.png
    ├── Category_Analysis.png
    └── Top_Bottom_5_Pizzas.png
```

## 🚀 Conclusion

This project demonstrates practical SQL skills using Microsoft SQL Server Management Studio (SSMS) to analyze pizza sales data and generate meaningful business insights.

Through this project, I gained hands-on experience in SQL querying, KPI calculations, data aggregation, and sales performance analysis.

## 👨‍💻 Author

**ER.Manish**

**Technical Skills:** SQL | Microsoft SQL Server Management | SSMS | T-SQL | Data Analysis | KPI Analysis

---

⭐ If you find this project useful, feel free to star this repository!
