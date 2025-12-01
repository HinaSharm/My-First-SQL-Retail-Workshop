# My-First-SQL-Retail-Workshop
This project contains the SQL schema for an Online Retail Management System named OnlineRetailHome. It includes all essential tables for managing customers, products, categories, orders, and order items.
📌 Project Overview
The database is designed to simulate a real-world e-commerce backend structure.
It helps store information related to:
Customers
Product categories
Products
Customer orders
Items in each order
This can be used for learning SQL, practicing queries, building backend applications, or creating dashboards.
📂 Database Structure
1️⃣ Customers Table
Stores customer information.
Columns:
CustomerID (Primary Key)
FirstName, LastName
Email, Phone
Address, City, State, Country
CreatedAt (Timestamp)
2️⃣ Categories Table
Stores product categories.
Columns:
CategoryID (Primary Key)
CategoryName
Description
3️⃣ Products Table
Stores product details.
Columns:
ProductID (Primary Key)
ProductName
CategoryID (Foreign Key → Categories)
Price
Stock
CreatedAt (Timestamp)
4️⃣ Orders Table
Stores customer order information.
Columns:
OrderID (Primary Key)
CustomerID (Foreign Key → Customers)
OrderDate
TotalAmount
5️⃣ OrderItems Table
Stores each product inside an order.
Columns:
OrderItemID (Primary Key)
OrderID (Foreign Key → Orders)
ProductID (Foreign Key → Products)
Quantity
Price
🔧 Schema Highlights
Proper usage of Primary Keys and Foreign Keys.
AUTO_INCREMENT IDs for unique identification.
Timestamps for tracking when entries were created.
Structured relational design suitable for analytics or app development.
Sample data added to the Categories table.

CREATE DATABASE OnlineRetailHome;
# use the database
USE OnlineRetailHome;
# create customer table
CREATE TABLE Customers(
CustomerID INT PRIMARY KEY AUTO_INCREMENT,
FirstName VARCHAR(50),
LastName VARCHAR(50),
Email VARCHAR(100),
Phone VARCHAR(50),
Address VARCHAR(255),
city VARCHAR(50),
state VARCHAR(50),
Country VARCHAR(50),
CreatedAt datetime default CURRENT_TIMESTAMP
);
# create table products
CREATE TABLE Products(
ProductID INT PRIMARY KEY auto_increment,
ProductNmae varchar(100),
CategoryID int,
Price Decimal(10, 2),
Stock int,
CreatedAt datetime default current_timestamp
);

# Create the categories table
CREATE TABLE Categories(
CategoryID INT PRIMARY KEY auto_increment,
CategoryName VARCHAR(100),
Description VARCHAR(255)
);

# Create the orders table
CREATE TABLE Orders(
OrderID INT PRIMARY KEY auto_increment,
CustomerID INT,
OrderDate datetime default current_timestamp,
TotalAmount Decimal(10, 2),
FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

# Create the order items table
CREATE TABLE OrderItems(
OrderItemID INT PRIMARY KEY auto_increment,
OrderID INT,
ProductID INT,
Quantity INT,
Price Decimal(10,2),
FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
# Alter or rename the column name 
alter table orders 
change CustomerID Customerid INT;
# Insert sample data into categories name 
INSERT INTO CATEGORIES (CategoryName, Description) values('Electronics', 'Devices and Gadgets');
INSERT INTO CATEGORIES (CategoryName, Description) values('Clothing', 'Apparels and accessories');
INSERT INTO CATEGORIES (CategoryName, Description) values('Books', 'Printed and Electronics Books');



















