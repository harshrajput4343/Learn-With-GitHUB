# SQL Reference Guide

## Table of Contents
- [Basic CRUD Operations](#basic-crud-operations)
- [Data Types & Table Creation](#data-types--table-creation)
- [Query Techniques](#query-techniques)
- [Aggregation Functions](#aggregation-functions)
- [Practice Queries](#practice-queries)
- [Table Modification (ALTER TABLE)](#table-modification-alter-table)
- [Conditional Logic (CASE Statements)](#conditional-logic-case-statements)
- [Relationships & Foreign Keys](#relationships--foreign-keys)
- [JOIN Operations](#join-operations)

---

## Basic CRUD Operations

### CREATE - Inserting Data
Insert single or multiple rows into a table:

```sql
INSERT INTO students (name, age, grade)
VALUES ('ankit', 22, 'A'),
       ('ankur', 22, 'A');

SELECT * FROM students;

SELECT name FROM students WHERE age = 22;
```

### UPDATE - Modifying Data
Update existing records in a table:

```sql
UPDATE students
SET age = 17
WHERE name = 'ankit';


SELECT * FROM students;
```

### DELETE - Removing Data
Delete specific records from a table:

```sql
DELETE FROM students
WHERE name = 'ankur';


SELECT * FROM students;
```

---

## Data Types & Table Creation

### Numeric Data Types
Creating a table with various numeric types:

```sql
CREATE TABLE numbers(
    id serial,
    age smallint,
    price numeric(6,2),
    rating real
);



INSERT INTO numbers(age, price, rating)
VALUES (23, 23.45, 43),
       (34, 54.65, 543);



SELECT * FROM numbers;
```

### String Data Types
Creating a table with character and text types:

```sql
CREATE TABLE strings(
    code char(5),
    email varchar(50),
    bio text
);



INSERT INTO strings
VALUES ('vbh45', 'harsh@gmail.com', 'i am best ai engineer');

SELECT * FROM strings;
```

### Constraints & Default Values
Creating a table with various constraints:

```sql
CREATE TABLE random(
    id serial PRIMARY KEY,
    name varchar(100) NOT NULL,
    email text UNIQUE,
    created_at date DEFAULT now(),
    age int CHECK (age >= 18)
);



INSERT INTO random (name, age)
VALUES ('akash', 24);

SELECT * FROM random;
```

### Complete Product Report Table
A comprehensive table with multiple constraints:

```sql
CREATE TABLE report(
    product_id serial PRIMARY KEY,
    name varchar(100) NOT NULL,
    sku_code char(8) UNIQUE NOT NULL CHECK (char_length(sku_code) = 8),
    price numeric(10,2) CHECK (price >= 0),
    stock_quantity int DEFAULT 0 CHECK (stock_quantity >= 0),
    is_available boolean DEFAULT TRUE,
    category varchar(50) NOT NULL,
    last_update timestamp DEFAULT now()
);
```

---

## Query Techniques

### Column Aliases (AS)
Rename columns in query results:

```sql
SELECT name AS item_name, price AS item_price 
FROM products;
```

### DISTINCT - Unique Values
Retrieve unique values from a column:

```sql
SELECT DISTINCT category 
FROM products;
```

### LIMIT - Restricting Results
Limit the number of rows returned:

```sql
SELECT * FROM products LIMIT 10;
```

---

## Aggregation Functions

### COUNT - Counting Rows
Count the number of records:

```sql
SELECT COUNT(product_id) 
FROM products;
```

### SUM - Total Values
Calculate the sum of numeric values:

```sql
SELECT SUM(price) 
FROM products 
WHERE category = 'Electronics' OR category = 'Fitness';
```

### AVG - Average Values
Calculate the average of numeric values:

```sql
SELECT ROUND(AVG(price), 2) 
FROM products 
WHERE category = 'Electronics' OR category = 'Fitness';
```

### MIN & MAX - Extreme Values
Find minimum and maximum values:

```sql
SELECT MIN(price) FROM products;
SELECT MAX(price) FROM products;
```

---

## Practice Queries

### Query 1: Find Cheapest Product
Two approaches to find the product with the lowest price:

```sql
-- Approach 1: Using ORDER BY and LIMIT
SELECT name, price 
FROM products 
ORDER BY price ASC 
LIMIT 1;



-- Approach 2: Using Subquery
SELECT name, price 
FROM products 
WHERE price = (SELECT MIN(price) FROM products);
```

### Query 2: Average Price by Categories
Calculate average price for specific categories:

```sql
SELECT ROUND(AVG(price), 2) 
FROM products 
WHERE category IN ('Home & Kitchen', 'Fitness');
```

### Query 3: Available Products with Stock
Find available products with specific conditions:

```sql
SELECT name, stock_quantity 
FROM products
WHERE is_available = TRUE 
  AND stock_quantity > 50 
  AND price != 299;
```

### Query 4: Maximum Price by Category
Group products by category and find max price:

```sql
SELECT category, MAX(price) 
FROM products 
GROUP BY category;
```

### Query 5: Uppercase Categories in Descending Order
Display unique categories in uppercase, sorted descending:

```sql
SELECT DISTINCT UPPER(category) 
FROM products 
ORDER BY category DESC;
```

### Query 6: String Replacement in SKU Codes
Replace first two characters of SKU code:

```sql
SELECT name, REPLACE(sku_code, LEFT(sku_code, 2), 'GG') 
FROM products;
```

---

## Table Modification (ALTER TABLE)

### Adding Data First
Insert sample data into the hostel table:

```sql
INSERT INTO hostel (name, email)
VALUES ('harsh', '123@gmail.com'),
       ('ankit', '1243@gmail.com');
```

### Adding a Column
Add a new column with a default value:

```sql
ALTER TABLE hostel 
ADD COLUMN floor_num varchar(100) NOT NULL DEFAULT '3rd';
```

### Dropping a Column
Remove a column from the table:

```sql
ALTER TABLE hostel
DROP COLUMN email;
```

### Renaming a Column
Change the name of an existing column:

```sql
ALTER TABLE hostel
RENAME COLUMN email TO email_id;
```

### Changing Column Data Type
Modify the data type of an existing column:

```sql
ALTER TABLE hostel 
ALTER COLUMN floor_num TYPE varchar(10);
```

### Setting Column Default Value
Add a default value to an existing column:

```sql
ALTER TABLE hostel 
ALTER COLUMN name SET DEFAULT 'student';
```

### Removing Column Default Value
Remove the default value from a column:

```sql
ALTER TABLE hostel 
ALTER COLUMN name DROP DEFAULT;
```

### Renaming a Table
Change the name of the entire table:

```sql
ALTER TABLE hostel
RENAME TO hstl;
```

---

## Conditional Logic (CASE Statements)

### Basic CASE Statement - Price Categories
Categorize products based on price ranges:

```sql
SELECT name, price,
    CASE 
        WHEN price > 1000 THEN 'Expensive'
        WHEN price BETWEEN 500 AND 1000 THEN 'Moderate'
        ELSE 'Cheaper'
    END AS price_tag 
FROM products;
```

### CASE with UPDATE - Availability Status
Add a new column and update based on a condition:

```sql
-- First, add the new column
ALTER TABLE products
ADD COLUMN availability_status text;



-- Update values using CASE statement
UPDATE products 
SET availability_status = 
    CASE 
        WHEN is_available THEN 'In Stock'
        ELSE 'Out Of Stock'
    END;
```

### CASE with Stock Levels
Categorize products by stock quantity:

```sql
SELECT name, stock_quantity,
    CASE 
        WHEN stock_quantity > 100 THEN 'High Quantity'
        WHEN stock_quantity BETWEEN 30 AND 100 THEN 'Medium Quantity'
        ELSE 'Low Quantity'
    END AS level
FROM products;
```

---

## Relationships & Foreign Keys

### Creating Parent Table (Students)
Create the main table with a primary key:

```sql
CREATE TABLE students (
    student_id serial PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

### Creating Child Table (Marks)
Create a related table with a foreign key reference:

```sql
CREATE TABLE marks(
    mark_id serial PRIMARY KEY,
    student_id int,
    subject VARCHAR(50),
    marks INT,
    FOREIGN KEY (student_id) REFERENCES students(student_id)
);
```

### Inserting Parent Records
Add student records first:

```sql
INSERT INTO students(name)
VALUES ('akash'), ('harsh'), ('anjali');




SELECT * FROM students;
```

### Inserting Child Records with Foreign Keys
Add marks records that reference existing students:

```sql
INSERT INTO marks (student_id, subject, marks)
VALUES 
    -- Student 1 marks
    (1, 'english', 69),
    (1, 'maths', 91),
    (1, 'hindi', 94),



    -- Student 2 marks
    (2, 'english', 59),
    (2, 'maths', 88),
    (2, 'hindi', 74),



    
    -- Student 3 marks
    (3, 'english', 59),
    (3, 'maths', 88),
    (3, 'hindi', 54);
```

---

## JOIN Operations

### INNER JOIN - Matching Records Only
Retrieve data where records exist in both tables:

```sql
SELECT s.name, m.subject, m.marks 
FROM students s 
JOIN marks m ON s.student_id = m.student_id
WHERE s.name = 'anjali';
```

### LEFT JOIN - All Left Table Records
Get all students, even those without marks:

```sql
-- First, add a student without marks
INSERT INTO students (name)
VALUES ('Harsh Kumar');



-- Left join shows all students
SELECT s.name, m.subject, m.marks 
FROM students s 
LEFT JOIN marks m ON s.student_id = m.student_id;
```

**Result**: All students appear, including 'Harsh Kumar' with NULL marks.

### RIGHT JOIN - All Right Table Records
Get all marks, even those without matching students:

```sql
-- First, add marks with invalid student reference (if allowed)
INSERT INTO marks (student_id, subject, marks)
VALUES (4, 'hindi', 54);



-- Right join shows all marks
SELECT s.name, m.subject, m.marks 
FROM students s 
RIGHT JOIN marks m ON s.student_id = m.student_id;
```

**Result**: All marks appear, including orphaned records with NULL student names.

### FULL OUTER JOIN - All Records from Both Tables
Get all students and all marks, regardless of matches:

```sql
-- Add another student without marks
INSERT INTO students (name)
VALUES ('Apurv Aryan');

-- Full join shows everything
SELECT s.name, m.subject, m.marks 
FROM students s 
FULL JOIN marks m ON s.student_id = m.student_id;
```

**Result**: Shows all students (even without marks) and all marks (even without matching students).

### JOIN Types Comparison

| JOIN Type | Description | Use Case |
|-----------|-------------|----------|
| **INNER JOIN** | Only matching records | Find students with marks |
| **LEFT JOIN** | All left + matching right | Find all students, show marks if available |
| **RIGHT JOIN** | All right + matching left | Find all marks, show students if available |
| **FULL OUTER JOIN** | All from both tables | Complete picture of students and marks |

###
---
