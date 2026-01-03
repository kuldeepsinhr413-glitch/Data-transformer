# Data-transformer

-- PR. 2 Data Transformer
-- SQL Queries for Corporate Data Analysis

-- 1. INNER JOIN: Retrieve all orders and customer details where customers exist
SELECT 
    o.OrderID,
    o.CustomerID,
    o.OrderDate,
    o.TotalAmount,
    c.FirstName,
    c.LastName,
    c.Email
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID;

-- 2. LEFT JOIN: Retrieve all customers and their corresponding orders (if any)
SELECT 
    c.CustomerID,
    c.FirstName,
    c.LastName,
    c.Email,
    o.OrderID,
    o.OrderDate,
    o.TotalAmount
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 3. RIGHT JOIN: Retrieve all orders and their corresponding customers (if any)
SELECT 
    o.OrderID,
    o.CustomerID,
    o.OrderDate,
    o.TotalAmount,
    c.FirstName,
    c.LastName,
    c.Email
FROM Customers c
RIGHT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 4. FULL OUTER JOIN: Retrieve all customers and all orders with matching
SELECT 
    c.CustomerID,
    c.FirstName,
    c.LastName,
    o.OrderID,
    o.OrderDate,
    o.TotalAmount
FROM Customers c
FULL OUTER JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 5. Subquery to find customers who have placed orders worth more than the average order amount
SELECT 
    CustomerID,
    FirstName,
    LastName,
    Email
FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID
    FROM Orders
    WHERE TotalAmount > (SELECT AVG(TotalAmount) FROM Orders)
);

-- 6. Subquery to find employees with salaries greater than 50000
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    Department,
    Salary
FROM Employees
WHERE Salary > 50000;

-- 7. Extract the year and month from the OrderDate column
SELECT 
    OrderID,
    OrderDate,
    YEAR(OrderDate) AS OrderYear,
    MONTH(OrderDate) AS OrderMonth
FROM Orders;

-- 8. Calculate the difference in days between two dates (order date and current date)
SELECT 
    OrderID,
    OrderDate,
    DATEDIFF(DAY, OrderDate, GETDATE()) AS DaysSinceOrder
FROM Orders;

-- 9. Format the OrderDate to a more readable format (e.g., 'DD-MM-YYYY')
SELECT 
    OrderID,
    OrderDate,
    FORMAT(OrderDate, 'dd-MM-yyyy') AS FormattedDate
FROM Orders;

-- 10. Concatenate FirstName and LastName to form a FullName column
SELECT 
    CustomerID,
    FirstName,
    LastName,
    CONCAT(FirstName, ' ', LastName) AS FullName
FROM Customers;

-- 11. Replace part of a string (e.g., replace 'John' with 'Jonathan')
SELECT 
    CustomerID,
    FirstName,
    REPLACE(FirstName, 'John', 'Jonathan') AS UpdatedFirstName
FROM Customers;

-- 12. Convert FirstName to uppercase and LastName to lowercase
SELECT 
    CustomerID,
    UPPER(FirstName) AS FirstNameUpper,
    LOWER(LastName) AS LastNameLower
FROM Customers;

-- 13. Extract CustomerID from the Email field
SELECT 
    Email,
    SUBSTRING(Email, 1, CHARINDEX('@', Email) - 1) AS EmailUsername
FROM Customers;

-- 14. Use the RANK() function to rank orders by their total TotalAmount for each order
SELECT 
    OrderID,
    CustomerID,
    TotalAmount,
    RANK() OVER (ORDER BY TotalAmount DESC) AS OrderRank
FROM Orders;

-- 15. Use ROW_NUMBER() to assign a unique number to each order
SELECT 
    OrderID,
    CustomerID,
    OrderDate,
    TotalAmount,
    ROW_NUMBER() OVER (ORDER BY OrderDate) AS RowNum
FROM Orders;

-- 16. Use DENSE_RANK() for ranking based on TotalAmount with no gaps in ranking
SELECT 
    OrderID,
    CustomerID,
    TotalAmount,
    DENSE_RANK() OVER (ORDER BY TotalAmount DESC) AS DenseOrderRank
FROM Orders;

-- 17. Use NTILE() to divide employees into 4 groups based on their salaries (e.g., top 25%, next 25%)
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    Salary,
    NTILE(4) OVER (ORDER BY Salary DESC) AS SalaryQuartile
FROM Employees;

-- 18. Use a CASE expression to classify employees based on their salary:
-- Salary > 60000: 'High', 50000 - 60000: 'Medium', < 50000: 'Low'
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    Salary,
    CASE 
        WHEN Salary > 60000 THEN 'High'
        WHEN Salary BETWEEN 50000 AND 60000 THEN 'Medium'
        ELSE 'Low'
    END AS SalaryCategory
FROM Employees;
