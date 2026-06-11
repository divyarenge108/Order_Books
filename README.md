##**📚 Online Book Store — SQL Project**

#**📖 Overview**
This project is a SQL-based data analysis of a simulated Online Book Store database. It demonstrates how to work with relational data using SQL queries from simple data retrieval to complex multi-table joins, aggregations, and business insights.
The dataset consists of 3 CSV files representing books, customers, and orders, which are loaded into SQL tables and analyzed using a variety of queries.

#**🗂️ Database Schema**

#The project uses 3 interrelated tables:
   1. Books.csv - Book_ID, Title, Author, Genre, Price, Stock, Published Year
   2. Customers.csv - Customer_ID, Name, City, Country
   3. Orders.csv - Book_ID, Customer_ID, Quantity, Total Amount, Order Date
      
#**🔍 SQL Queries**

#**🟢 Basic Queries**

#**Query Description**

  1. Retrieve all books in the "Fiction" genre
  2. Find books published after the year 1950
  3. List all customers from Canada
  4. Show orders placed in November 2023
  5. Retrieve the total stock of books available
  6. Find the details of the most expensive book
  7. Show all customers who ordered more than 1 quantity
  8. Retrieve all orders where total amount exceeds $20
  9. List all genres available in the Books table  
 10. Find the book with the lowest stock  
 11. Calculate the total revenue generated from all order

#**🔴 Advanced Queries**

#**Query Description**

  1. Retrieve the total number of books sold for each genre
  2. Find the average price of books in the "Fantasy" genre
  3. List customers who have placed at least 2 orders
  4. Find the most frequently ordered book
  5. Show the top 3 most expensive books in the 'Fantasy' genre
  6. Retrieve the total quantity sold by each author
  7. List the cities where customers who spent over $30 are located
  8. Find the customer who spent the most on orders
  9. Calculate the stock remaining after fulfilling all orders

#**🛠️ Tools & Technologies**

- Database: MySQL
- Language: SQL
- Data Format: CSV files
- Concepts Used:
     - SELECT, WHERE, ORDER BY, LIMIT
     - GROUP BY, HAVING
     - JOIN (INNER JOIN, LEFT JOIN)
     - Aggregate functions: SUM, AVG, COUNT, MAX, MIN
     - Subqueries
     - Date filtering

