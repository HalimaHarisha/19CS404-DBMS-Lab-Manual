# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Insert the below data into the Student_details table, allowing the Subject and MARKS columns to take their default values.

RollNo      Name          Gender      
----------  ------------  ----------  
204         Samuel Black  M          

Note: The Subject and MARKS columns will use their default values.
 
For example:

Test	Result
SELECT RollNo, Name, Gender 
FROM Student_details 
WHERE RollNo = 204;


RollNo      Name          Gender
----------  ------------  ----------
204         Samuel Black  M

```sql
INSERT INTO 
Student_details(RollNo,Name,Gender)
VALUES(204,'Samuel Black','M');
```

**Output:**

<img width="1107" height="349" alt="image" src="https://github.com/user-attachments/assets/9dc75398-0e86-48f9-8f89-36be46a5e529" />


**Question 2**
---
Write a SQL Query to add an attribute designation in the employee table with the data type VARCHAR(50).

For example:

Test	Result
pragma table_info('employee');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          integer     0                       0
1           salary      number      0                       0
2           designatio  varchar(50  0                       0

```sql
ALTER TABLE employee
ADD COLUMN designation varchar(50)
```

**Output:**
<img width="1306" height="245" alt="image" src="https://github.com/user-attachments/assets/380ab89c-df55-4e6b-b69e-540a055ca2ea" />



**Question 3**
---
Create a table named Reviews with the following columns:

ReviewID as INTEGER
ProductID as INTEGER
Rating as REAL
ReviewText as TEXT
For example:

Test	Result
pragma table_info('Reviews');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           ReviewID    INTEGER     0                       0
1           ProductID   INTEGER     0                       0
2           Rating      REAL        0                       0
3           ReviewText  TEXT        0                       0


```sql
CREATE TABLE Reviews(
ReviewID INTEGER,ProductID INTEGER, Rating REAL,ReviewText TEXT);
```

**Output:**

<img width="1306" height="335" alt="image" src="https://github.com/user-attachments/assets/0f003f3f-98ad-4f40-9404-70f2f4e1ad9e" />


**Question 4**
---
Create a new table named item with the following specifications and constraints:
item_id as TEXT and as primary key.
item_desc as TEXT.
rate as INTEGER.
icom_id as TEXT with a length of 4.
icom_id is a foreign key referencing com_id in the company table.
The foreign key should set NULL on updates and deletes.
item_desc and rate should not accept NULL.
For example:

Test	Result
INSERT INTO item VALUES("ITM5","Charlie Gold",700,"COM4");
UPDATE company SET com_id='COM5' WHERE com_id='COM4';
SELECT * FROM item;
item_id     item_desc     rate        icom_id
----------  ------------  ----------  ----------
ITM5        Charlie Gold  700


```sql
create table item( item_id TEXT PRIMARY KEY, item_desc TEXT NOT NULL,rate INTEGER NOT NULL, icom_id TEXT(4),FOREIGN KEY(icom_id) REFERENCES company(com_id) ON UPDATE SET NULL ON DELETE SET NULL);
```

**Output:**

<img width="1124" height="301" alt="image" src="https://github.com/user-attachments/assets/6ea61cf5-fdff-4b8a-8054-2683a72add75" />


**Question 5**
---
Create a table named Shipments with the following constraints:
ShipmentID as INTEGER should be the primary key.
ShipmentDate as DATE.
SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID).
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).
For example:

Test	Result
INSERT INTO Shipments (ShipmentID, ShipmentDate, SupplierID, OrderID) VALUES (2, '2024-08-03', 99, 1);
Error: FOREIGN KEY constraint failed


```sql
create table Shipments
 (ShipmentID INTEGER PRIMARY KEY, ShipmentDate DATE, SupplierID INTEGER, OrderID INTEGER,FOREIGN KEY(SupplierID)REFERENCES Suppliers(supplierID),
 FOREIGN KEY(OrderID)REFERENCES Orders(OrderID));
 
```

**Output:**

<img width="1229" height="201" alt="image" src="https://github.com/user-attachments/assets/f98cb38b-dd66-4958-a89c-71a6eec20e0f" />

**Question 6**
---
Create a table named Bonuses with the following constraints:
BonusID as INTEGER should be the primary key.
EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
BonusAmount as REAL should be greater than 0.
BonusDate as DATE.
Reason as TEXT should not be NULL.
For example:

Test	Result
INSERT INTO Bonuses (BonusID, EmployeeID, BonusAmount, BonusDate, Reason) VALUES (1, 6, 1000.0, '2024-08-01', 'Outstanding performance');
SELECT * FROM Bonuses;
BonusID     EmployeeID  BonusAmount  BonusDate   Reason
----------  ----------  -----------  ----------  -----------------------
1           6           1000.0       2024-08-01  Outstanding performance

```sql
create table Bonuses(
BonusID INTEGER PRIMARY KEY, EmployeeID INTEGER, BonusAmount REAL CHECK(BonusAmount > 0),BonusDate DATE,
Reason TEXT NOT NULL, FOREIGN KEY(EmployeeID)REFERENCES Employees(EmployeeID));
```

**Output:**

<img width="1359" height="161" alt="image" src="https://github.com/user-attachments/assets/3da3f954-c81d-4fae-8cbc-bbac0bec5065" />

**Question 7**
---
Write a SQL query to Add a new ParentsNumber column  as number and Adhar_Number as Number in the Student_details table.

For example:

Test	Result
pragma table_info('Student_details');
cid    name             type             notnu  dflt_value  pk
-----  ---------------  ---------------  -----  ----------  ----------
0      RollNo           int              0                  1
1      Name             VARCHAR(100)     1                  0
2      Gender           TEXT             1                  0
3      Subject          VARCHAR(30)      0                  0
4      MARKS            INT (3)          0                  0
5      ParentsNumber    number           0                  0
6      Adhar_Number     number           0                  0


```sql
alter table Student_details ADD COLUMN ParentsNumber number;
alter table Student_details ADD COLUMN Adhar_Number number;
```

**Output:**

<img width="1112" height="181" alt="image" src="https://github.com/user-attachments/assets/959aedea-f9d3-4a69-ad44-8489292408fb" />


**Question 8**
---
Insert all products from Discontinued_products into Products.

Table attributes are ProductID, ProductName, Price, Stock

For example:

Test	Result
select * from Products;
ProductID   ProductName     Price       Stock
----------  --------------  ----------  ----------
101         Old Smartphone  199.99      0
102         Vintage Laptop  399.99      10
103         Classic Tablet  149.99      5


```sql
insert into Products (ProductID, ProductName, Price, Stock)
Select ProductID, ProductName, Price, Stock
From Discontinued_products;
```

**Output:**

<img width="841" height="184" alt="image" src="https://github.com/user-attachments/assets/eba0343a-0ec9-4e83-acf5-f778d0924b51" />


**Question 9**
---
In the Books table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

ISBN             Title                      Author           Publisher   Year
---------------  -------------------------  ---------------  ----------  ----------
978-1234567890   Introduction to AI         John Doe
978-9876543210   Deep Learning              Jane Doe         TechPress   2022
978-1122334455   Cybersecurity Essentials   Alice Smith                  2021
For example:

Test	Result
SELECT * FROM Books;
ISBN             Title                      Author           Publisher   Year
---------------  -------------------------  ---------------  ----------  ----------
978-1234567890   Introduction to AI         John Doe
978-9876543210   Deep Learning              Jane Doe         TechPress   2022
978-1122334455   Cybersecurity Essentials   Alice Smith                  2021



```sql
insert into Books(ISBN ,Title,Author,Publisher,Year)
values('978-1234567890' ,  'Introduction to AI' ,'John Doe',NULL,NULL),('978-9876543210',   'Deep Learning', 'Jane Doe' ,  'TechPress', ' 2022'),
('978-1122334455'   ,'Cybersecurity Essentials',  'Alice Smith',Null, 2021 );
```

**Output:**


<img width="1302" height="201" alt="image" src="https://github.com/user-attachments/assets/380e4bb6-70cb-40ea-a924-acbe1de0c48c" />


**Question 10**
---
Create a table named Products with the following constraints:
ProductID as INTEGER should be the primary key.
ProductName as TEXT should be unique and not NULL.
Price as REAL should be greater than 0.
StockQuantity as INTEGER should be non-negative.
For example:

Test	Result
INSERT INTO Products (ProductID, ProductName, Price, StockQuantity) VALUES (1, 'Laptop', 999.99, 10);
select * from Products;
ProductID   ProductName  Price       StockQuantity
----------  -----------  ----------  -------------
1           Laptop       999.99      10

```sql
create table Products(
ProductID int primary key, ProductName text unique not null, Price real check(Price>0), StockQuantity integer check (StockQuantity >=0));
```

**Output:**


<img width="1235" height="169" alt="image" src="https://github.com/user-attachments/assets/b1298bee-546b-4182-b840-ffd2b9985506" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
