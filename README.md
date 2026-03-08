# Overview

This project demonstrates a comprehensive database design for an e-commerce system, implementing core SQL concepts including schema design, data modeling, foreign key relationships, and complex queries. The assignment showcases proficiency in database design, data integrity, and analytical SQL techniques.


Database System: **PostgreSQL**

Schema Name: **assignment**

Total Tables: **4**

Total Records: **95**

## Project Objectives

This assignment fulfills the following learning outcomes:

- Database Design: Create a normalized relational schema with proper table structures and constraints
- Data Integrity: Implement primary keys, foreign keys, and referential integrity
- Data Manipulation: Insert, retrieve, and manage data across multiple related tables
- Query Optimization: Write efficient SQL queries for business intelligence and reporting
- Advanced SQL: Apply window functions, CTEs, aggregations, and complex joins


## Table Specifications

1. Customers Table - Stores customer information and membership details.
   
Records: 50 customers

*Key Insight: Membership status enables customer segmentation for targeted marketing and loyalty programs.*

2. Products Table - Product catalog with pricing and supplier information.
   
Records: 15 products

*Key Insight: Supports inventory management, pricing analysis, and supplier performance tracking.*

3. Sales Table - Transaction records linking customers and products.
   
Records: 15 sales transactions

*Key Insight: Central fact table enabling revenue analysis, customer purchase patterns, and product performance metrics.*

4. Inventory Table - Stock level tracking for each product.
   
Records: 15 inventory entries

*Key Insight: Enables real-time inventory monitoring and stock-out prevention*


## Query Examples Included

The SQL file includes 50 pre-written queries demonstrating:

1. Basic Retrieval: SELECT all records from each table
2. Aggregation: COUNT, SUM, AVG, MAX, MIN operations
3. Filtering: WHERE clauses with various conditions
4. Sorting: ORDER BY for result organization
5. Grouping: GROUP BY with HAVING clauses
6. Joins: INNER, LEFT, and complex multi-table joins
7. String Operations: CONCAT, SUBSTRING, UPPER/LOWER
8. Date Functions: EXTRACT, date arithmetic
9. Subqueries: Nested SELECT statements
10. Window Functions: ROW_NUMBER, RANK, DENSE_RANK

## Best Practices Implemented
1. Referential Integrity: Foreign keys enforce data consistency
2. Meaningful Names: Clear, descriptive table and column names
3. Data Types: Appropriate types for each field (INT, VARCHAR, DECIMAL, DATE)
4. Documentation: Comments throughout the SQL file
5. Sample Data: Realistic test data for immediate querying
6. Scalability: Design supports growth without restructuring
7. Query Optimization


