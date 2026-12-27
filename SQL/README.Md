# Day 07 – SQL Learning

## 1. SQL vs MySQL vs RDBMS vs MySQL Workbench

- **SQL:** SQL is a language used to communicate with databases and retrieve or manage data.
- **MySQL:** MySQL is a database management system used to store and manage data.
- **RDBMS:** RDBMS stores data in tables and connects related tables using keys.
- **MySQL Workbench:** It is a graphical tool used to create databases, manage tables, and execute SQL queries.

## 2. Client vs Server

A client is a device or application that requests information from a server. A server receives the request, processes it, and sends the required response.

**Example:** In a college library, a student requests a book from the librarian. The student acts as the client, and the librarian acts like the server by processing the request and providing the book.
3. Primary Key vs Foreign Key
1. Primary Key (PK)
A Primary Key is a column that uniquely identifies each record in a table.

Example – TrustBank Customer Table
CustomerID (PK)	CustomerName
C00001	Priya
C00002	Ravi
C00003	Kumar
Here, CustomerID is the Primary Key because every customer has a unique ID.
2. Foreign Key (FK)
A Foreign Key is a column that connects one table to another table. It refers to a Primary Key in another table.

Example – TrustBank Account Table
AccountID	CustomerID (FK)	AccountType
TB0001	C00001	Savings
TB0002	C00001	FD
TB0003	C00002	Current
Here, CustomerID is a Foreign Key because it connects the Account table with the Customer table.
Difference
Primary Key	Foreign Key
Uniquely identifies each record.	Connects two tables.
Cannot contain duplicate values.	Can contain duplicate values.
Identifies records in its own table.	References a key in another table.
