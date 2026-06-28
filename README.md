# SQL-Revise-Topic-
Crud Operation 
CRUD stands for the four basic operations performed on data in a database:

Operation	SQL Command	Description
Create	INSERT	Add new records
Read	SELECT	Retrieve records
Update	UPDATE	Modify existing records
Delete	DELETE	Remove records

-- CREATE
INSERT INTO employees VALUES (101, 'John', 50000);

-- READ
SELECT * FROM employees;

-- UPDATE
UPDATE employees
SET salary = 55000
WHERE emp_id = 101;

-- DELETE
DELETE FROM employees
WHERE emp_id = 101;

Aggregate Functions in SQL

Aggregate functions are SQL functions that perform calculations on multiple rows and return a single result. 
They are commonly used with the SELECT statement and often with the GROUP BY clause.

Common Aggregate Functions
Function	Description	Example
COUNT()	Counts the number of rows	COUNT(*)
SUM()	Calculates the total of a numeric column	SUM(salary)
AVG()	Calculates the average value	AVG(salary)
MIN()	Returns the smallest value	MIN(salary)
MAX()	Returns the largest value	MAX(salary)

SQL Joins

Joins are used to combine rows from two or more tables based on a related column.

Example Tables
employees
emp_id	emp_name	dept_id
101	John	1
102	Alice	2
103	Bob	3
104	David	NULL

| dept_id | dept_name |
| ------- | --------- |
| 1       | IT        |
| 2       | HR        |
| 4       | Sales     |

| Join            | Returns                                       |
| --------------- | --------------------------------------------- |
| INNER JOIN      | Only matching rows                            |
| LEFT JOIN       | All rows from the left table + matching rows  |
| RIGHT JOIN      | All rows from the right table + matching rows |
| FULL OUTER JOIN | All rows from both tables                     |
| CROSS JOIN      | Every combination of rows                     |
| SELF JOIN       | A table joined with itself                    |

SQL Constraints

Constraints are rules applied to table columns to ensure the accuracy, validity, and integrity of data in a database.

Types of SQL Constraints
NOT NULL
UNIQUE
PRIMARY KEY
FOREIGN KEY
CHECK
DEFAULT
1. NOT NULL Constraint

Ensures that a column cannot contain NULL values.

Example
CREATE TABLE employees (
    emp_id INT,
    emp_name VARCHAR(50) NOT NULL
);

Valid

INSERT INTO employees VALUES (101, 'John');

Invalid

INSERT INTO employees VALUES (102, NULL);
2. UNIQUE Constraint

Ensures that all values in a column are unique.

Example
CREATE TABLE employees (
    emp_id INT,
    email VARCHAR(100) UNIQUE
);

Valid

INSERT INTO employees VALUES (101, 'john@gmail.com');
INSERT INTO employees VALUES (102, 'alice@gmail.com');

Invalid

INSERT INTO employees VALUES (103, 'john@gmail.com');
3. PRIMARY KEY Constraint

A Primary Key uniquely identifies each row in a table.

Rules
Must be unique
Cannot be NULL
Only one primary key per table
Example
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50)
);

Valid

INSERT INTO employees VALUES (101, 'John');

Invalid

INSERT INTO employees VALUES (101, 'Alice');

(Duplicate primary key)

4. FOREIGN KEY Constraint

A Foreign Key creates a relationship between two tables.

Parent Table
CREATE TABLE departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);
Child Table
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    dept_id INT,
    FOREIGN KEY (dept_id)
    REFERENCES departments(dept_id)
);

Example

departments

dept_id	dept_name
1	IT
2	HR

employees

emp_id	emp_name	dept_id
101	John	1
102	Alice	2

If you try to insert:

INSERT INTO employees VALUES (103, 'Bob', 5);

It will fail because dept_id = 5 does not exist in the departments table.

5. CHECK Constraint

Ensures that values satisfy a specific condition.

Example
CREATE TABLE employees (
    emp_id INT,
    age INT CHECK (age >= 18)
);

Valid

INSERT INTO employees VALUES (101, 25);

Invalid

INSERT INTO employees VALUES (102, 16);
6. DEFAULT Constraint

Assigns a default value if no value is provided.

Example
CREATE TABLE employees (
    emp_id INT,
    city VARCHAR(30) DEFAULT 'Mumbai'
);
INSERT INTO employees (emp_id)
VALUES (101);

Output

emp_id	city
101	Mumbai

SQL Clauses

SQL Clauses are keywords used with SQL statements to filter, sort, group, and limit data.

Common SQL Clauses
WHERE
ORDER BY
GROUP BY
HAVING
DISTINCT
LIMIT (or TOP in SQL Server)
Example Table: employees
emp_id	emp_name	department	salary
101	John	IT	50000
102	Alice	HR	40000
103	Bob	IT	60000
104	David	Sales	45000
1. WHERE Clause

The WHERE clause filters records based on a condition.

Syntax
SELECT *
FROM employees
WHERE salary > 45000;
Output
emp_id	emp_name	department	salary
101	John	IT	50000
103	Bob	IT	60000
2. ORDER BY Clause

The ORDER BY clause sorts the result.

ASC → Ascending (default)
DESC → Descending
Ascending Order
SELECT *
FROM employees
ORDER BY salary ASC;
Descending Order
SELECT *
FROM employees
ORDER BY salary DESC;
3. GROUP BY Clause

The GROUP BY clause groups rows having the same values.

Syntax
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department;
Output
department	total_employees
IT	2
HR	1
Sales	1
4. HAVING Clause

The HAVING clause filters grouped data. It is used after GROUP BY.

Syntax
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 50000;
Output
department	total_salary
IT	110000
5. DISTINCT Clause

The DISTINCT clause removes duplicate values.

Syntax
SELECT DISTINCT department
FROM employees;
Output
department
IT
HR
Sales
6. LIMIT Clause (MySQL, PostgreSQL)

The LIMIT clause restricts the number of rows returned.

Syntax
SELECT *
FROM employees
LIMIT 2;
Output

Returns only the first 2 rows.

SQL Server Equivalent
SELECT TOP 2 *
FROM employees;












