# Task 8 – SQL Window Functions

## Project Overview
This project is part of the Data Analyst Internship Task 8.
The goal of this task is to practice SQL window functions such as
ROW_NUMBER, RANK, DENSE_RANK, running totals, and Month-over-Month growth
using a sales dataset.

PostgreSQL is used to perform all SQL operations.

---

## Dataset
The dataset used is an e-commerce sales CSV file (Online Retail dataset).

Main columns used:
- InvoiceNo
- StockCode
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

Sales is calculated as:
Quantity × UnitPrice

---

## Tasks Performed

1. Imported CSV file into PostgreSQL with correct data types  
2. Calculated total sales per customer using GROUP BY  
3. Ranked customers by sales in each country using ROW_NUMBER  
4. Compared RANK and DENSE_RANK to understand tie handling  
5. Calculated running total sales using window functions  
6. Calculated Month-over-Month (MoM) sales growth using LAG  
7. Found top customers and exported results to CSV files  
8. Wrote business insights based on the analysis  

---

## Files in This Repository

- task8_window.sql  
  Contains all SQL queries used in this task

- ranked_customers.csv  
  Exported file showing customer ranking by country

- mom_growth.csv  
  Exported file showing Month-over-Month sales growth

- insights_task8.txt  
  Business insights written in simple words

- README.md  
  Project explanation file

---

## Tools Used
- PostgreSQL
- pgAdmin
- SQL Window Functions

---

## Key Learnings
- How to use window functions in SQL
- Difference between ROW_NUMBER, RANK, and DENSE_RANK
- How to calculate running totals
- How to calculate Month-over-Month growth using LAG
- How to export query results to CSV

This task helped me understand advanced SQL reporting techniques
and how window functions are used in real-world data analysis.
