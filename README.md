# Module_End_Assignment_2
# E-Commerce Customer Churn Analysis  (MySQL)

Module End Assignment 2 (MySQL Workbench) — Exploratory Data Analysis on `customer_churn`
```

--- Data Cleaning:
--- Handling Missing Values and Outliers:
-- 1: WarehouseToHome

select round (avg(warehouseToHome) ,0) as rounded_mean
from customer_churn
where warehouseToHome is not null ; 

update customer_churn
set warehouseToHome = (
select rounded_mean from (
select round (avg(warehouseToHome) ,0) as rounded_mean
from customer_churn
where warehouseToHome is not null) as T)
where warehouseToHome is null;
select*
from customer_churn ;

-- HourSpendOnApp
update customer_churn
set HourSpendOnApp = (select rounded_mean from(
select
round( avg(HourSpendOnApp),0)  as rounded_mean
from customer_churn 
where HourSpendOnApp is not null )as T)
where HourSpendOnApp  is null;

select CustomerID,HourSpendOnApp
from customer_churn ;

-- OrderAmountHikeFromlastYear

update customer_churn
set OrderAmountHikeFromlastYear = (select rounded_mean from(
select
round (avg (OrderAmountHikeFromlastYear),0) as rounded_mean
from customer_churn
where OrderAmountHikeFromlastYear is not null)as T)

where OrderAmountHikeFromlastYear is null;

select CustomerID,OrderAmountHikeFromlastYear
from customer_churn ;

-- DaySinceLastOrder.
update customer_churn
set DaySinceLastOrder= (select rounded_mean
from (
select
 round(avg(DaySinceLastOrder),0) as rounded_mean
 from customer_churn 
 where DaySinceLastOrder is not null )as T)
 where DaySinceLastOrder is  null;

select CustomerID,DaySinceLastOrder
from customer_churn ;

-- 2)mode Tenure
select  Tenure as mode_val,count(*) as freq
from customer_churn
where Tenure is not null
group by Tenure
order by freq desc
limit 1;

update customer_churn
set Tenure =(
select mode_valu from (
select Tenure as mode_valu
from customer_churn
where Tenure is not null
group by Tenure
order by count(*) desc
limit 1)as T )
where  Tenure is  null;
select Tenure
from customer_churn;

-- CouponUsed
select CouponUsed as mode_val
from customer_churn
where CouponUsed is not null
group by CouponUsed
order by count(*) desc
limit 1;

update customer_churn
set CouponUsed =(select mode_val from
(select CouponUsed as mode_val
from customer_churn
where CouponUsed is not null
group by CouponUsed
order by count(*)desc
limit 1) as T)
where CouponUsed is null;

select CouponUsed
from customer_churn;

-- OrderCount. 

select  OrderCount as  mode_val
from customer_churn
where OrderCount is not null
group by OrderCount
order by count(* ) desc
limit 1;

update customer_churn
set OrderCount =(select mode_val from (
select OrderCount as mode_val
from customer_churn
where OrderCount is not null
group by OrderCount
order by count(*)desc
limit 1)as T)
where OrderCount is null;
select OrderCount
from customer_churn;
-- 3:Handle outliers in the 'WarehouseToHome' column by deleting rows

select customerID,WarehouseToHome
from customer_churn
where WarehouseToHome>100;


delete from customer_churn

where WarehouseToHome>100;
select customerID,WarehouseToHome
from customer_churn
where WarehouseToHome>100;


--- Dealing with Inconsistencies: 
-- 1)Replace Phone & Mobile
-- PreferredLoginDevice

select PreferredLoginDevice,count(*)as total_count
from customer_churn
group by PreferredLoginDevice;
update customer_churn
set PreferredLoginDevice = 'Mobile Phone'
where  PreferredLoginDevice = 'Phone';

-- 'PreferedOrderCat' 
update  customer_churn
set PreferedOrderCat = 'Mobile Phone'
where  PreferedOrderCat = 'Mobile';

select*
from customer_churn ;

-- 2)PreferredPaymentMode column:
update customer_churn
set PreferredPaymentMode = case
when PreferredPaymentMode ='COD' then 'Cash on Delivery'
when PreferredPaymentMode ='CC' then 'Credit Card'
else PreferredPaymentMode 
end;

--- 3) Data Transformation: 
-- Rename the column "PreferedOrderCat" to "PreferredOrderCat". 
alter table customer_churn
rename column PreferedOrderCat to PreferredOrderCat ;

--  Rename the column "HourSpendOnApp" to "HoursSpentOnApp".

alter table customer_churn
rename column HourSpendOnApp to HoursSpentOnApp ; 

--- 4)Creating New Columns: 

-- ➢ Create a new column named ‘ComplaintReceived’ with values "Yes" if the 
-- corresponding value in the ‘Complain’ is 1, and "No" otherwise
alter table customer_churn
add column ComplaintReceived varchar(10);

update customer_churn
set ComplaintReceived =case 
 when Complain =1 then "Yes" else "No" end;
 
 select*
from customer_churn ;

-- ➢ Create a new column named 'ChurnStatus'. Set its value to “Churned” if the 
-- corresponding value in the 'Churn' column is 1, else assign “Active”. 
alter table customer_churn
add column  ChurnStatus varchar(20);




update customer_churn
set ChurnStatus   =case
when Churn = 1 then "Churned" else "Active"  end;



--- Column Dropping: 
-- ➢ Drop the columns

alter table customer_churn
drop column Churn ,
drop column Complain  ;


--- 5)Data Exploration and Analysis:  

-- Retrieve the count of churned and active customers from the dataset. 

select  churnStatus ,count( *) as customer_count
from customer_churn
 group by churnStatus;
 
 -- ➢ Display the average tenure and total cashback amount of customers who churned. 
 
 select avg (tenure) as avg_tenure
 from customer_churn;
 
 select sum(cashbackAmount) as Total_cashbackAmount
  from customer_churn;
  
  -- ➢ Determine the percentage of churned customers who complained.
  select
  count(*) as total_churned ,
  sum(case when ComplaintReceived ='Yes' then 1 else 0 end) as churned_complained
  from customer_churn
  where ChurnStatus ='churned';
  
  select
  round(
  (sum(case when ComplaintReceived ='Yes' then 1 else 0 end)) / count(*) *100.0 ,2)
  as churnedComplainedPercentage
  from customer_churn
  where ChurnStatus ='churned';
  
  -- ➢ Identify the city tier with the highest number of churned customers whose 
-- preferred order category is Laptop & Accessory. 
select CityTier,count(*) as churnedLaptopCustomer
from customer_churn
where ChurnStatus= 'Churned'
and PreferredOrderCat= 'Laptop & Accessory'
group by CityTier 
order by churnedLaptopCustomer desc
limit 1;

-- ➢ Identify the most preferred payment mode among active customers. 

select PreferredPaymentMode, count(*) ActiveCustomerCount

from customer_churn
where  ChurnStatus ='Active'
group by PreferredPaymentMode
order by ActiveCustomerCount desc
limit 1 ;

--  Calculate the total order amount hike from last year for customers who are single 
-- and prefer mobile phones for ordering. 

select   sum(OrderAmountHikeFromlastYear) as TotalOrderAmountHikeFromlastYear
from customer_churn
where MaritalStatus ='Single'
and PreferredOrderCat ='Mobile Phone';

--  Find the average number of devices registered among customers who used UPI as 
-- their preferred payment mode. 
select avg(NumberOfDeviceRegistered) as AvgNumberOfDeviceRegistered
from customer_churn
where PreferredPaymentMode = 'UPI';

-- Determine the city tier with the highest number of customers. 
select CityTier, count(*) as HighestNumberOfCustomers
from customer_churn
group by CityTier
order by HighestNumberOfCustomers desc 
limit 1;

-- ➢ Identify the gender that utilized the highest number of coupons. 
select *
from customer_churn;

select Gender, sum(CouponUsed) as TotalCouponUsed
 from customer_churn
 group by Gender
 order by TotalCouponUsed desc
 limit 1;
 
 -- ➢ List the number of customers and the maximum hours spent on the app in each 
-- preferred order category. 

select  PreferredOrderCat , 
max(HoursSpentOnApp) AS MaxHoursSpentOnApp
from customer_churn
group by PreferredOrderCat ;

-- ➢ Calculate the totalc for customers who prefer using credit cards and 
-- have the maximum satisfaction score. 
select sum(OrderCount ) as TotalOrderCount, 
max(SatisfactionScore) as maxSatisfactionScore

from customer_churn
where PreferredPaymentMode = 'Credit Card';

-- ➢ What is the average satisfaction score of customers who have complained? 
select avg(SatisfactionScore) as AvgSatisfactionScore
from customer_churn
where ComplaintReceived ='Yes' ;

-- ➢ List the preferred order category among customers who used more than 5 
-- coupons. 
select distinct PreferredOrderCat
from customer_churn
where CouponUsed >5;

-- ➢ List the top 3 preferred order categories with the highest average cashback 
-- amount. 
select  PreferredOrderCat,
avg(CashbackAmount) as AvgCashbackAmount
from customer_churn
group by PreferredOrderCat
order by AvgCashbackAmount desc
limit 3;

-- ➢ Find the preferred payment modes of customers whose average tenure is 10 
-- months and have placed more than 500 orders. 
select PreferredPaymentMode ,
round(avg(Tenure),2) as AvgTenure,
sum(OrderCount)AS SumOrderCount
from customer_churn
group by PreferredPaymentMode;

-- ➢ Categorize customers based on their distance from the warehouse to home such 
-- as 'Very Close Distance' for distances <=5km, 'Close Distance'  for <=10km, 
-- 'Moderate Distance' for <=15km, and 'Far Distance' for >15km. Then, display the 
-- churn status breakdown for each distance category. 
select 
case when warehouseToHome <=5 THEN 'Very Close Distance' 
when warehouseToHome   <=10 THEN   'Close Distance' 
when warehouseToHome  <=15 THEN  'Moderate Distance'
  ELSE 'Far Distance' END 
AS DistanceCategory,
ChurnStatus, count(*) as  customercount
from customer_churn  
group by DistanceCategory,ChurnStatus
order by DistanceCategory, ChurnStatus; 

-- ➢ List the customer’s order details who are married, live in City Tier-1, and their 
-- order counts are more than the average number of orders placed by all 
-- customers. 
select *
from customer_churn  
where MaritalStatus ='Married'
and CityTier =1
and OrderCount >(select avg(OrderCount)
from customer_churn  );

-- ➢ a) Create a ‘customer_returns’ table in the ‘ecomm’ database and insert the 
-- following data: 

USE ecomm;

create table customer_returns(
ReturnID  int primary key,
CustomerID int,
ReturnDate date ,
RefundAmount int);

insert into customer_returns(ReturnID  ,CustomerID ,ReturnDate ,RefundAmount )values
(1001, 50022, '2023-01-01', 2130),
(1002, 50316, '2023-01-23', 2000),
(1003, 51099, '2023-02-14', 2290),
(1004, 52321, '2023-03-08', 2510),
(1005, 52928, '2023-03-20', 3000),
(1006, 53749, '2023-04-17', 1740),
(1007, 54206, '2023-04-21', 3250),
(1008, 54838, '2023-04-30', 1990);

select *
from customer_returns;

-- b) Display the return details along with the customer details of those who have 
-- churned and have made complaints.

SELECT 
    cr.ReturnID,
    cr.ReturnDate,
    cr.RefundAmount,
    cc.*
FROM customer_returns cr
INNER JOIN customer_churn cc
    ON cr.CustomerID = cc.CustomerID
WHERE cc.ChurnStatus = 'Churned'
  AND cc.ComplaintReceived = 'Yes'; 

 


  
 
   
# Key SQL Notes & Data Exploration and Analysis
** -- Retrieve the count of churned and active customers from the dataset.
| churnStatus |customer_count|
| :---|---:   |
|Active | 4680 |
|Churned | 948 |

-------
** -- ➢ Display the average tenure and total cashback amount of customers who churned. 
| avg_tenure|
| :--------:|
 |9.7534'|

 -------

** -- ➢ Determine the percentage of churned customers who complained.
|total_churned| churned_complained|
|:---|----:|
|'948'| '508'|

|churnedComplainedPercentage|
|:---|---:|
|'53.59'|

-------
**   -- ➢ Identify the city tier with the highest number of churned customers whose 
-- preferred order category is Laptop & Accessory. 
| CityTier| churnedLaptopCustomer|
|3| '150'|
--------





 


