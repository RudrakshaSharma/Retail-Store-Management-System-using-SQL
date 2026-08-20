# 🛍️ Retail-Store-Management-System-using-SQL

A comprehensive SQL project that simulates the database operations of a retail store. The project demonstrates database design, data manipulation, and business analysis using SQL. It covers everything from basic queries to advanced concepts such as joins, subqueries, aggregations, and set operations.

## 📌 Project Overview

This project was developed to practice real-world SQL concepts by building and querying a relational database for a retail store. The database manages customers, products, orders, payments, and product reviews while answering business-related questions through SQL queries.

## 🎯 Objectives

- Design a relational retail store database.
- Perform CRUD operations using SQL.
- Retrieve meaningful business insights.
- Practice SQL concepts from beginner to advanced level.
- Solve real-world business scenarios using SQL queries.

---

## 🗂️ Database Schema

The project consists of the following tables:

- **Customers** – Customer information
- **Products** – Product details and inventory
- **Orders** – Customer orders
- **Order_Items** – Products included in each order
- **Payments** – Payment details
- **Product_Reviews** – Customer reviews

---

## 🛠️ SQL Concepts Covered

### Database Design
- CREATE DATABASE
- CREATE TABLE
- Primary Keys
- Foreign Keys
- Constraints

### Data Manipulation
- INSERT
- UPDATE
- DELETE

### Querying Data
- SELECT
- WHERE
- DISTINCT
- ORDER BY
- LIMIT
- LIKE
- IN
- BETWEEN

### Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MAX()
- MIN()
- GROUP BY
- HAVING

### Joins
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN

### Subqueries
- Correlated Subqueries
- Nested Queries

### Set Operations
- UNION

---

## 📊 Business Problems Solved

The project answers several real-world business questions, including:

- Retrieve customer and product information
- Filter products by category and price
- Identify premium-priced products
- Calculate total revenue
- Find average order value
- Count active customers
- Analyze sales by category
- Track daily order trends
- Compare payment methods
- Find highest-value orders
- Identify inactive customers
- Detect products never ordered
- Generate customer transaction reports

---

## 📁 Project Structure

```
SQL-Retail-Store/
│
├── Retail_Store_SQL_Project.sql
├── README.md
└── Retail_Store_SQL_Project_pdf.pdf
```

---

## 💻 Technologies Used

- MySQL
- SQL

---

## 🚀 Skills Demonstrated

- Relational Database Design
- SQL Query Writing
- Data Analysis
- Business Problem Solving
- Data Aggregation
- Multi-table Joins
- Subqueries
- Database Optimization

---

## 📈 Learning Outcomes

Through this project, I gained practical experience in:

- Designing relational databases
- Writing efficient SQL queries
- Solving business problems using SQL
- Working with multiple related tables
- Performing data analysis using SQL
- Applying aggregate functions and joins effectively

---

## 📸 Sample Queries

### Find Total Revenue

```sql
SELECT SUM(total_amount) AS Total_Revenue
FROM orders;
```

### Customer Orders

```sql
SELECT c.name,
       o.order_id,
       o.total_amount
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id;
```

### Products Above Average Price

```sql
SELECT *
FROM products
WHERE price >
(
    SELECT AVG(price)
    FROM products
);
```

---

## ⭐ Project Highlights

- Complete Retail Store Database
- 50+ SQL Queries
- Beginner to Advanced SQL Concepts
- Real-world Business Scenarios
- Relational Database Design
- Business-Oriented Data Analysis

---

## 📚 Future Improvements

- Add Stored Procedures
- Implement Views
- Add Triggers
- Create Indexes for Performance
- Develop Interactive Power BI Dashboard
- Integrate with Python for Data Analysis

---

## 👨‍💻 Author

**Rudraksha Sharma**

Aspiring Data Analyst passionate about SQL, Python, Power BI, Tableau, and solving business problems through data.

- **LinkedIn:** https://www.linkedin.com/in/rudrakshasharma99/
- **GitHub:** (https://github.com/RudrakshaSharma)
---

⭐ If you found this project useful, consider giving it a star!
