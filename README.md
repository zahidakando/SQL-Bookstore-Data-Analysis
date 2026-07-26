# 📚 SQL Bookstore Data Analysis

## 🧾 Project Overview

A **SQL-based analysis project** exploring a bookstore's relational database — covering Books, Customers, and Orders. The project uses SQL queries to extract business insights around sales performance, customer behavior, inventory levels, and revenue.

**Business Problem:** Bookstores need to understand which genres/authors sell best, which customers are most valuable, and where inventory is running low — all of which requires querying across multiple related tables rather than looking at raw data in isolation.

## 🗂️ Database Schema

- **Books** — Book_ID, Title, Author, Genre, Published_Year, Price, Stock
- **Customers** — Customer_ID, Name, Email, Phone, City, Country
- **Orders** — Order_ID, Customer_ID, Book_ID, Order_Date, Quantity, Total_Amount

## 🔍 Queries & Insights Covered

**Basic Queries:**
- Filtering books by genre, publication year, and stock availability
- Identifying customers by country and orders by date range
- Finding the most expensive book and the lowest-stock book
- Calculating total stock and total revenue across all orders

**Advanced Queries (JOINs, Aggregates, Grouping):**
- Total books sold per genre (JOIN + GROUP BY)
- Average price of books within a specific genre
- Customers who placed 2+ orders (JOIN + HAVING)
- Most frequently ordered book (JOIN + ORDER BY + LIMIT)
- Top 3 most expensive books in a genre
- Total quantity of books sold by each author (JOIN + GROUP BY)
- Cities where high-spending customers (>$30) are located
- The single highest-spending customer overall

## 🛠️ Tools & Techniques Used

- **SQL** — JOINs (INNER), subqueries, aggregate functions (SUM, AVG, COUNT)
- **GROUP BY / HAVING** — for genre, author, and customer-level aggregation
- **ORDER BY / LIMIT** — for ranking and top-N analysis
- **Relational Database Design** — Primary/Foreign Key relationships across 3 tables

## 📁 Repository Contents

- `project.sql` — Full SQL script: table creation + all basic and advanced queries

## 💡 What I Learned

This project strengthened my understanding of how **JOINs connect real business questions across multiple tables** — for example, finding total sales per genre isn't possible from the Books table alone; it requires linking Orders and Books together. It also reinforced the importance of `GROUP BY` and `HAVING` for meaningful aggregation versus row-level filtering with `WHERE`.

## 🎯 Skills Demonstrated

This project demonstrates the ability to write **structured, multi-table SQL queries** to answer real business questions — spanning filtering, aggregation, and relational joins across a bookstore's sales database.

---

`#SQL` `#DataAnalysis` `#RelationalDatabase` `#JOINs` `#MIS`
