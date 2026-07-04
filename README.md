Project – 1
SQL

CASE STUDY 1: 
1: Daily Active Users (DAU)
You have a table name – user_activity and you have columns user_id and activity_date
Table structure:
(1, '2024-01-01'),
(2, '2024-01-01'),
(1, '2024-01-02'),
(3, '2024-01-02'),
(2, '2024-01-02')
Problem -  Find number of active users per day

2: Retention (Next Day Login)
Problem – Find users who logged in on consecutive days


CASE STUDY 2: 
1: Top Product per Category
You have a table name is sales with column name category, product and revenue
Table structure:
('Electronics', 'Phone', 1000),
('Electronics', 'Laptop', 2000),
('Electronics', 'Tablet', 1500),
('Clothing', 'Shirt', 500),
('Clothing', 'Jacket', 800)
Problem – Find highest selling product in each category.

CASE STUDY 3: 
1: Latest Transaction per User
You have table transactions with column name – user_id(int), txn_date (date) and amount(int)
Table structure:
(1, '2024-01-01', 100),
(1, '2024-02-01', 200),
(2, '2024-01-05', 300)
Problem - Find latest transaction for each user

CASE STUDY 4: 
Funnel Analysis
You have table funnel with column names – user_id and step (e.g., view, cart and purchase)
Table structure:
(1, 'view'),
(1, 'cart'),
(1, 'purchase'),
(2, 'view'),
(2, 'cart')
Problem – Count users who completed all steps (view -> cart -> purchase)

