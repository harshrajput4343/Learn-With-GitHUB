# SQL Reference Guide

## Table of Contents
- [Basic CRUD Operations](#basic-crud-operations)
- [Data Types & Table Creation](#data-types--table-creation)
- [Query Techniques](#query-techniques)
- [Aggregation Functions](#aggregation-functions)
- [Practice Queries](#practice-queries)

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

### Using CASE Statement
```sql
select name, price,
CASE when (price >1000) then 'Expensive'
	 when (price between 500 and 1000) then 'moderate'
ELSE 'cheaper'
END As price_tag from products
```

### 