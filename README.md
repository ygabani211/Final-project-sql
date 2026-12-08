# 📊 DataTransformer SQL Project

## 📝 Project Overview
The **DataTransformer** project demonstrates fundamental and advanced SQL techniques for database schema design, data insertion, querying, and data transformation. Using a relational database consisting of `Customers`, `Orders`, and `Employees` tables, this project explores various types of joins, subqueries, date/string manipulations, window functions, and conditional logic (`CASE` statements).

---

## 🗄️ Database Schema & Setup

The database `DataTransformer` contains three main tables:
1. **`Customers`**: Stores customer profiles and registration dates.
2. **`Orders`**: Tracks customer orders, dates, and total amounts (linked via `CustomerID` foreign key).
3. **`Employees`**: Maintains employee records, departments, hire dates, and salaries.

### Schema & Sample Data Insertion
```sql
create database DataTransformer;
use DataTransformer;

create table Customers (
    CustomerID int primary key,
    FirstName varchar(60),
    LastName varchar(50),
    Email varchar(100),
    RegistrationDate date
);

insert into Customers (CustomerID, FirstName, LastName, Email, RegistrationDate) values
(1, 'John', 'Doe', 'john.doe@email.com', '2022-03-15'),
(2, 'Jane', 'Smith', 'jane.smith@email.com', '2021-11-02'),
(3, 'Om', 'jani', '  om1012@email.com  ', '2024-11-19'); 

create table Orders (
    OrderID int primary key,
    CustomerID int,
    OrderDate date,
    TotalAmount decimal(10, 2),
    foreign key (CustomerID) references Customers(CustomerID)
);

insert into Orders (OrderID, CustomerID, OrderDate, TotalAmount) values
(101, 1, '2023-07-01', 150.50),
(102, 2, '2023-07-03', 200.75),
(103, 1, '2023-08-01', 1200.00), 
(104, 3, '2023-08-05', 600.00);  

create table Employees (
    EmployeeID int primary key,
    FirstName varchar(50),
    LastName varchar(50),
    Department varchar(50),
    HireDate date,
    Salary decimal(10, 2)
);

insert into Employees (EmployeeID, FirstName, LastName, Department, HireDate, Salary) values
(1, 'Mark', 'Johnson', 'Sales', '2020-01-15', 50000.00),
(2, 'Susan', 'Lee', 'HR', '2021-03-20', 55000.00),
(3, 'Rishit', 'Pandya', 'IT', '2022-05-15', 75000.00);
```

---

## 🔍 Queries & Outputs

### 1. SQL Joins

#### 1.1 INNER JOIN
Retrieves all orders along with the matching customer details.
```sql
select o.OrderID, o.OrderDate, o.TotalAmount, c.FirstName, c.LastName
from Orders o inner join Customers c 
on o.CustomerID = c.CustomerID;
```
**Output:**
![Inner Join Output](1.png)

---

#### 1.2 LEFT JOIN
Retrieves all customers and their corresponding orders (if any).
```sql
select c.CustomerID, c.FirstName, c.LastName, o.OrderID, o.TotalAmount
from Customers c left join Orders o 
on c.CustomerID = o.CustomerID;
```
**Output:**
![Left Join Output](2.png)

---

#### 1.3 RIGHT JOIN
Retrieves all orders and their associated customer details.
```sql
select o.OrderID, o.TotalAmount, c.FirstName, c.LastName
from Customers c right join Orders o 
on c.CustomerID = o.CustomerID;
```
**Output:**
![Right Join Output](3.png)

---

#### 1.4 FULL OUTER JOIN (Simulated via `UNION`)
Combines the results of both `LEFT JOIN` and `RIGHT JOIN` to return all records when there is a match in either table.
```sql
select c.CustomerID, c.FirstName, o.OrderID, o.TotalAmount
from Customers c left join Orders o 
on c.CustomerID = o.CustomerID
union
select c.CustomerID, c.FirstName, o.OrderID, o.TotalAmount
from Customers c right join Orders o
on c.CustomerID = o.CustomerID;
```
**Output:**
![Full Outer Join Output](4.png)

---

### 2. Subqueries

#### 2.1 Customers with Above-Average Order Amounts
Finds customers who have placed orders with a `TotalAmount` greater than the overall average order amount.
```sql
select CustomerID, FirstName, LastName 
from Customers 
where CustomerID in (
    select CustomerID from Orders 
    where TotalAmount > (select avg(TotalAmount) from Orders)
);
```
**Output:**
![Customers Above Average Order Output](5.png)

---

#### 2.2 Employees Earning Above-Average Salary
Identifies employees whose salary exceeds the average company salary.
```sql
select EmployeeID, FirstName, LastName, Salary 
from Employees 
where Salary > (select avg(Salary) from Employees);
```
**Output:**
![Employees Above Average Salary Output](6.png)

---

### 3. Date & Time Functions

#### 3.1 Extract Year and Month from Order Date
Uses `YEAR()` and `MONTH()` functions to break down `OrderDate`.
```sql
select OrderID, OrderDate, 
       year(OrderDate) as OrderYear, 
       month(OrderDate) as OrderMonth 
from Orders;
```
**Output:**
![Extract Year and Month Output](7.png)

---

#### 3.2 Calculate Days Elapsed Since Order
Uses `DATEDIFF()` and `CURDATE()` to compute how many days have passed since each order was placed.
```sql
select OrderID, OrderDate, 
       datediff(curdate(), OrderDate) as DaysSinceOrder 
from Orders;
```
**Output:**
![Days Since Order Output](8.png)

---

#### 3.3 Format Order Date
Formats `OrderDate` into a readable `DD-Mon-YYYY` format using `DATE_FORMAT()`.
```sql
select OrderID, OrderDate, 
       date_format(OrderDate, '%d-%b-%Y') as FormattedDate 
from Orders;
```
**Output:**
![Formatted Date Output](9.png)

---

### 4. String Manipulation Functions

#### 4.1 Concatenate First and Last Name
```sql
select CustomerID, concat(FirstName, ' ', LastName) as FullName 
from Customers;
```
**Output:**
![Concatenate Full Name Output](10.png)

---

#### 4.2 Replace Substring in First Name
```sql
select CustomerID, FirstName, 
       replace(FirstName, 'John', 'Jonathan') as ReplacedName 
from Customers;
```
**Output:**
![Replace Substring Output](11.png)

---

#### 4.3 Convert Case (`UPPER` and `LOWER`)
```sql
select CustomerID, 
       upper(FirstName) as UpperFirstName, 
       lower(LastName) as LowerLastName 
from Customers;
```
**Output:**
![Upper and Lower Case Output](12.png)

---

#### 4.4 Trim Whitespace from Email
Removes leading and trailing spaces from customer email addresses.
```sql
select CustomerID, Email as OriginalEmail, 
       trim(Email) as TrimmedEmail 
from Customers;
```
**Output:**
![Trim Whitespace Output](13.png)

---

### 5. Window Functions

#### 5.1 Running Total of Orders
Calculates a cumulative sum of `TotalAmount` ordered chronologically.
```sql
select OrderID, OrderDate, TotalAmount, 
       sum(TotalAmount) over (order by OrderDate, OrderID) as RunningTotal 
from Orders;
```
**Output:**
![Running Total Output](14.png)

---

#### 5.2 Rank Orders by Total Amount
Ranks orders from highest to lowest `TotalAmount` using `RANK()`.
```sql
select OrderID, TotalAmount, 
       rank() over (order by TotalAmount desc) as OrderRank 
from Orders;
```
**Output:**
![Order Rank Output](15.png)

---

### 6. Conditional Logic (`CASE` Expressions)

#### 6.1 Categorize Order Discounts
Assigns discount tiers based on `TotalAmount`.
```sql
select OrderID, TotalAmount, 
       case 
           when TotalAmount > 1000 then '10% off'
           when TotalAmount > 500 then '5% off'
           else 'No discount'
       end as DiscountApplied
from Orders;
```
**Output:**
![Discount Applied Output](16.png)

---

#### 6.2 Categorize Employee Salaries
Classifies employee salaries into `High`, `Medium`, or `Low` brackets.
```sql
select EmployeeID, FirstName, Salary, 
       case 
           when Salary >= 70000 then 'High'
           when Salary >= 50000 then 'Medium'
           else 'Low'
       end as SalaryCategory
from Employees;
```
**Output:**
![Salary Category Output](17.png)

---

## 🚀 How to Run
1. Open your MySQL client (e.g., MySQL Workbench, DBeaver, or CLI).
2. Execute the script in `Project__2 SQL.sql`.
3. Keep all output screenshot files (`1.png` to `17.png`) in the root directory alongside `README.md` so all images render properly on GitHub.
