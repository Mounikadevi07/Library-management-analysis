# Library-management-analysis
# LIBRARY MANAGEMENT ANALYSIS
### SQL Mini Project

**Project Name:** Library Management Analysis  
**Database:** SQLite  
**Tool Used:** DB Browser for SQLite  
**SQL Language:** SQL

---

## 1. Introduction

The Library Management Analysis project is designed to store and manage library information using SQL.

The project maintains details about authors, books, library members and book borrowing activities.

SQL queries are used to retrieve information, connect tables and analyse library records.

## 2. Project Objectives

- To create and manage a library database.
- To store author and book information.
- To maintain member details.
- To record book borrowing and return details.
- To retrieve information using SQL queries.
- To analyse library data using SQL functions.

## 3. Database Tables

Four tables were created for this project.

**1. Authors**

Stores author information.
- author_id
- author_name

**2. Books**

Stores book information.
- book_id
- book_title
- category
- published_year
- author_id

**3. Members**

Stores library member information.
- member_id
- member_name
- email
- join_date

**4. Borrowings**

Stores book borrowing information.
- borrowing_id
- member_id
- book_id
- borrow_date
- return_date

## 4. SQL Operations Performed

The following SQL operations were practised:

**CREATE TABLE:** Used to create the four database tables.

**INSERT INTO:** Used to insert sample records into the tables.

**SELECT:** Used to retrieve records from the database.

**INNER JOIN:** Used to combine information from related tables, such as book titles and author names, and member names and borrowed books.

**Aggregate Functions:** Practised functions such as COUNT(), SUM(), AVG(), MIN() and MAX() to analyse data.

## 5. Database Relationships

The project uses foreign keys to connect related tables.

- Books are connected to Authors using author_id.
- Borrowings are connected to Members using member_id.
- Borrowings are connected to Books using book_id.

These relationships help retrieve related information from multiple tables.

## 6. Tools Used

- DB Browser for SQLite
- SQLite Database
- SQL

## 7. Conclusion

Through this project, I gained practical knowledge of SQL and database management.

I learned how to create tables, insert records, retrieve data, connect multiple tables using JOIN and perform basic data analysis using aggregate functions.

This project helped me understand how relational databases work and how SQL can be used to manage library information efficiently.

---

**Project Status:** Completed practical database creation, data insertion and SQL query exercises.

