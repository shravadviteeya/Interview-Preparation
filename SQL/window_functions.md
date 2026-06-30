## CREATE DATABASE

create database salesDB;
use salesDB;

## CREATE TABLE
create table Sales(
SaleID int,
CustomerID INT,
ProductID Int, 
Quantity INT,
SaleAmount Decimal(10,2),
Region Varchar(50),
SaleDate Date
);

## INSERT INTO TABLE
INSERT INTO Sales (SaleID,CustomerID, ProductID, Quantity, SaleAmount, Region, SaleDate)
VALUES
    (1001,1, 101, 2, 200.00, 'North', '2025-01-01'),
    (1002,2, 102, 1, 150.00, 'South', '2025-01-02'),
    (1003,3, 101, 3, 300.00, 'East', '2025-01-03'),
    (1004,4, 103, 1, 250.00, 'West', '2025-01-04'),
    (1005,5, 104, 5, 500.00, 'North', '2025-01-05');
INSERT INTO Sales (SaleID,CustomerID, ProductID, Quantity, SaleAmount, Region, SaleDate)
VALUES
    (1001,1, 101, 2, 200.00, 'North', '2025-01-01');

## DATA OUTPUT
select * from Sales;

![alt text](image.png)

## FIND THE Nth HIGHEST SALARY
select * from (
select SaleID,CustomerID,SaleAmount, dense_rank() over(order by SaleAmount DESC) as Sales_Rank from Sales)
t where Sales_Rank =1;


-- FIND DUPLICATE SALEAMOUNT 
select * from(
select *  , dense_rank() over( order by SaleAmount) as Sale_Rank FROM Sales) t
where Sales_Rank>1;

select * from(
select *  , count(*) over( partition by SaleAmount) as Sale_Rank FROM Sales) t
where Sale_Rank>1;

