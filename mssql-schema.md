# SQL Server Database Schemas - Complete Guide

## What is a Schema?

Think of a **schema** as a **folder** inside your database. Just like you organize files into folders on your computer, you organize tables, views, and procedures into schemas in SQL Server.

```
Database: MyCompany
├── 📁 dbo (default folder)
│   ├── Customers
│   ├── Products
│   └── Orders
├── 📁 Sales (custom folder)
│   ├── Invoices
│   └── Commissions
└── 📁 HR (custom folder)
    ├── Employees
    └── Payroll
```

## Why Use Schemas?

1. **Organization** - Keep related tables together (all Sales tables in Sales schema)
2. **Security** - Give Sales team access to Sales schema only, not HR data
3. **Avoid Conflicts** - Can have `Sales.Orders` and `Purchasing.Orders` in same database
4. **Easy Permissions** - Grant access to entire schema instead of each table individually

## MySQL vs SQL Server

### In MySQL
- Schema = Database (they're the same thing!)
- To organize, you create separate databases

```sql
-- MySQL
CREATE DATABASE sales_db;
CREATE DATABASE hr_db;
SELECT * FROM sales_db.orders;
SELECT * FROM hr_db.employees;
```

### In SQL Server
- Schema ≠ Database
- Schema is a namespace INSIDE a database
- One database can have many schemas

```sql
-- SQL Server
CREATE DATABASE CompanyDB;
USE CompanyDB;
CREATE SCHEMA Sales;
CREATE SCHEMA HR;
SELECT * FROM Sales.Orders;
SELECT * FROM HR.Employees;
```

## Default Schema

Every SQL Server database automatically gets a default schema called **`dbo`** (database owner).

If you don't specify a schema, objects go into `dbo`:

```sql
CREATE TABLE Products (...);      -- Goes to dbo.Products
CREATE TABLE dbo.Products (...);  -- Same thing (explicit)
```

## Creating Custom Schemas

### Basic Schema Creation

```sql
-- Simple schema
CREATE SCHEMA Sales;
CREATE SCHEMA HR;
CREATE SCHEMA Finance;
```

### Schema with Owner

```sql
-- Create schema owned by a user
CREATE SCHEMA Sales AUTHORIZATION SalesManager;
```

### Create Schema with Objects

```sql
-- Create schema and table together
CREATE SCHEMA Marketing
    CREATE TABLE Campaigns (
        CampaignID INT PRIMARY KEY,
        CampaignName VARCHAR(100)
    );
```

## Using Schemas

### Creating Tables in Schemas

```sql
-- Create table in Sales schema
CREATE TABLE Sales.Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE
);

-- Create table in HR schema
CREATE TABLE HR.Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50)
);
```

### Querying Tables

```sql
-- Always use schema prefix
SELECT * FROM Sales.Orders;
SELECT * FROM HR.Employees;
SELECT * FROM dbo.Products;
```

## Creating Users with Custom Schemas

### Step-by-Step Process

```sql
-- 1. Create LOGIN (server level - allows connection)
CREATE LOGIN Haider WITH PASSWORD = 'SecurePass123!';

-- 2. Switch to your database
USE CompanyDB;
GO

-- 3. Create USER (database level - allows access to this DB)
CREATE USER Haider FOR LOGIN Haider;

-- 4. Create custom schema for this user
CREATE SCHEMA HaiderSchema AUTHORIZATION Haider;

-- 5. Set default schema (optional but recommended)
ALTER USER Haider WITH DEFAULT_SCHEMA = HaiderSchema;

-- 6. Grant permissions
GRANT CONTROL ON SCHEMA::HaiderSchema TO Haider;
```

### Understanding Login vs User

- **LOGIN** = Key to enter the building (SQL Server)
- **USER** = Key to enter a specific room (Database)
- One login can have users in multiple databases

## Setting Default Schema

```sql
-- Set default schema for a user
ALTER USER SalesUser WITH DEFAULT_SCHEMA = Sales;

-- Now SalesUser can create tables without schema prefix
CREATE TABLE Orders (...);  -- Automatically goes to Sales.Orders
```

## "Switching" to a Schema

**Important:** SQL Server has NO "USE SCHEMA" command!

You have these options:

### Option 1: Use Schema Prefix (Best Practice)
```sql
SELECT * FROM Sales.Orders;
SELECT * FROM HR.Employees;
```

### Option 2: Set Your Default Schema
```sql
ALTER USER YourUsername WITH DEFAULT_SCHEMA = Sales;
-- Now queries without prefix use Sales schema
```

### Option 3: Create Synonyms
```sql
CREATE SYNONYM Orders FOR Sales.Orders;
SELECT * FROM Orders;  -- Actually queries Sales.Orders
```

## Managing Schemas

### View All Schemas
```sql
-- List all schemas in current database
SELECT * FROM sys.schemas;

-- See schema owners
SELECT s.name AS SchemaName, 
       u.name AS SchemaOwner
FROM sys.schemas s
JOIN sys.database_principals u ON s.principal_id = u.principal_id;
```

### Drop a Schema
```sql
-- Schema must be empty (no tables, views, etc.)
DROP SCHEMA Marketing;
```

## Common Permissions

```sql
-- Grant read access to schema
GRANT SELECT ON SCHEMA::Sales TO SalesReadUser;

-- Grant full access to schema
GRANT CONTROL ON SCHEMA::Sales TO SalesAdminUser;

-- Grant specific permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON SCHEMA::Sales TO SalesUser;

-- Make user database owner (full access)
ALTER ROLE db_owner ADD MEMBER PowerUser;
```

## Real-World Example

```sql
-- Setup a multi-department database
CREATE DATABASE CompanyDB;
GO

USE CompanyDB;
GO

-- Create schemas for departments
CREATE SCHEMA Sales;
CREATE SCHEMA HR;
CREATE SCHEMA Finance;
GO

-- Create logins and users
CREATE LOGIN JohnSales WITH PASSWORD = 'Pass123!';
CREATE LOGIN JaneHR WITH PASSWORD = 'Pass456!';
GO

CREATE USER JohnSales FOR LOGIN JohnSales WITH DEFAULT_SCHEMA = Sales;
CREATE USER JaneHR FOR LOGIN JaneHR WITH DEFAULT_SCHEMA = HR;
GO

-- Grant permissions
GRANT CONTROL ON SCHEMA::Sales TO JohnSales;
GRANT CONTROL ON SCHEMA::HR TO JaneHR;
GO

-- Create tables in schemas
CREATE TABLE Sales.Orders (
    OrderID INT PRIMARY KEY,
    CustomerName VARCHAR(100),
    Amount DECIMAL(10,2)
);

CREATE TABLE HR.Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Department VARCHAR(50)
);
GO

-- John can only access Sales data
-- Jane can only access HR data
```

## Best Practices

1. **Always use schema prefix** in production code: `Sales.Orders` not just `Orders`
2. **Create schemas by business function**: Sales, HR, Finance, not by developer names
3. **Grant permissions at schema level** instead of individual tables
4. **Use `dbo` for shared/common tables** that everyone needs
5. **Set default schemas for users** to prevent accidents
6. **Document your schema structure** so team knows where things belong

## Quick Reference

| Task | Command |
|------|---------|
| Create schema | `CREATE SCHEMA SchemaName;` |
| Create table in schema | `CREATE TABLE SchemaName.TableName (...);` |
| Query table | `SELECT * FROM SchemaName.TableName;` |
| Set default schema | `ALTER USER Username WITH DEFAULT_SCHEMA = SchemaName;` |
| Grant schema access | `GRANT CONTROL ON SCHEMA::SchemaName TO Username;` |
| View all schemas | `SELECT * FROM sys.schemas;` |
| Drop schema | `DROP SCHEMA SchemaName;` |

## Summary

- **Schema = Namespace/Folder** inside a database
- **Every database gets `dbo` schema** by default
- **Use schemas to organize** tables by department/function
- **No "USE SCHEMA" command** - just use prefix like `Sales.Orders`
- **Set default schemas for users** for convenience
- **Grant permissions at schema level** for easier management

---

**Remember:** In SQL Server, think of schemas as folders that help you organize your database objects, control security, and keep things clean!
