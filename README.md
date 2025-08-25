# -Bookstore-Sales-Customer-Analytics-End-to-End-SQL-Project-
This project is an end-to-end SQL case study designed for data analysts. It simulates a bookstore business where three main entities — Books, Customers, and Orders — are managed.
# 📚 Bookstore Sales & Customer Analytics (End-to-End SQL Project)

## 📌 Overview
This project simulates a **bookstore database** and demonstrates how SQL can be used to analyze **sales, customer behavior, and inventory**.  
It is designed as an **end-to-end portfolio project for data analysts**.

## 🗂 Database Schema
The project contains 3 main tables:

1. **Books**
   - Book_ID (PK)  
   - Title  
   - Author  
   - Genre  
   - Published_Year  
   - Price  
   - Stock  

2. **Customers**
   - Customer_ID (PK)  
   - Name  
   - Email  
   - Phone  
   - City  
   - Country  

3. **Orders**
   - Order_ID (PK)  
   - Customer_ID (FK → Customers)  
   - Book_ID (FK → Books)  
   - Order_Date  
   - Quantity  
   - Total_Amount  

---

## 🔍 Key SQL Queries

### Beginner Level
- Retrieve all books in a genre (e.g., *Fiction*).  
- Find books published after 1950.  
- Show customers from a specific country (e.g., *Canada*).  
- List orders placed in November 2023.  
- Find the most expensive book.  

### Intermediate Level
- Calculate **total stock** of books available.  
- List customers with **at least 2 orders**.  
- Retrieve **orders above $20**.  
- Find the **lowest stock book**.  
- Calculate **total revenue**.  

### Advanced Level
- Total number of books sold per genre.  
- Average price of books in *Fantasy*.  
- Most frequently ordered book.  
- Top 3 most expensive books in *Fantasy*.  
- Total quantity sold per author.  
- Cities of customers who spent more than $30.  
- Customer who spent the most.  
- Remaining stock after fulfilling all orders.  

---

## 🚀 How to Use
1. Run the SQL script (`Sql Project end to end for data analyst.sql`) in your PostgreSQL / MySQL environment.  
2. Populate tables with sample data (can be extended as needed).  
3. Execute queries step by step to practice different SQL concepts.  
4. Modify queries to explore more insights from the dataset.  

---

## 🎯 Skills Practiced
- SQL DDL (CREATE, DROP)  
- SQL DML (SELECT, INSERT, UPDATE, DELETE)  
- Filtering (WHERE, BETWEEN, DISTINCT)  
- Aggregations (SUM, COUNT, AVG, GROUP BY, HAVING)  
- Joins (INNER JOIN, LEFT JOIN)  
- Subqueries & advanced business insights  

---

## 📌 Target Audience
This project is best suited for:
- **Aspiring Data Analysts** building a portfolio.  
- **Students** practicing SQL for interviews.  
- **Professionals** refreshing SQL concepts through real-world examples.  

---

## 🏆 Outcome
By the end of this project, you will:
- Gain **hands-on SQL query writing experience**.  
- Learn to extract **business insights** from raw data.  
- Be able to **showcase this project** in your portfolio as a real-world case study.  

---
