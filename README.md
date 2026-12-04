# Online Bookstore SQL Analysis

## Project Overview
An end-to-end PostgreSQL data analysis project exploring sales performance, customer behavior, and inventory health for an online bookstore. The analysis covers 500 books, 500 customers, and 500 orders spanning **December 2022 to December 2024**, progressing from foundational schema design and filtering to advanced analytical queries using CTEs, Window Functions, and business segmentation.

---

## Database Schema
The database (`OnlineBookstore`) consists of three relational tables:
* **`Books`**: Book metadata including `Book_ID` (PK), `Title`, `Author`, `Genre`, `Published_Year`, `Price`, and `Stock`.
* **`Customers`**: Customer details including `Customer_ID` (PK), `Name`, `Email`, `Phone`, `City`, and `Country`.
* **`Orders`**: Transactional records linking `Customer_ID` (FK) and `Book_ID` (FK) with `Order_Date`, `Quantity`, and `Total_Amount`.

---

## Tools & SQL Skills Demonstrated
* **Database:** PostgreSQL (`psql` / pgAdmin)
* **Data Modeling & ETL:** `CREATE TABLE`, Primary & Foreign Keys, `COPY` CSV data loading
* **Core Analysis:** `JOIN` (`INNER`, `LEFT`), `GROUP BY`, `HAVING`, `DISTINCT`, `COALESCE`
* **Advanced SQL:**
  * **Common Table Expressions (CTEs)** for readable, modular queries
  * **Window Functions:** `LAG()` for Month-over-Month revenue growth, `DENSE_RANK() OVER (PARTITION BY ...)` for top books per genre, and `SUM() OVER ()` for revenue share calculations
  * **Conditional Logic:** `CASE WHEN` for customer spending tiers and inventory risk classification

---

## Key Business Findings
* **Overall Performance:** Generated **$75,628.66** in total revenue across **500 orders** and **2,697 units sold**.
* **Top Revenue Genres:** **Romance** leads total revenue at **$13,086.98 (17.30% share)**, followed closely by **Mystery** at **$12,788.45 (16.91% share, highest unit volume at 504 books)** and **Science Fiction** at **$11,770.51 (15.56% share)**. **Fiction** contributed the lowest share at **9.61%**.
* **Peak Sales Period:** **May 2023** was the highest-grossing month (**$5,110.81**), followed by **January 2024** (**$4,904.57**).
* **Customer Segmentation & Retention:**
  * **VIP ($300+):** 95 customers — led by **Kim Turner** with **$1,398.90** across 4 orders.
  * **Regular ($100–$299.99):** 131 customers
