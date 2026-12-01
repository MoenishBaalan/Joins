# Joins

# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
Write the SQL query that achieves the selection of the "cust_name" column from the "customer" table (aliased as "c"), with a left join on the "customer_id" column and a condition filtering for orders with a purchase amount less than 100.

'customer' Table: (customer_id, cust_name, city, grade, salesman_id)

'orders' Table: (ord_no, purch_amt, ord_date, customer_id, salesman_id)


```sql
SELECT c.cust_name
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
WHERE o.purch_amt < 100;
```

**Output:**

<img width="1312" height="494" alt="image" src="https://github.com/user-attachments/assets/d062fc2a-ec46-443a-b09d-9ff1a92ee4fa" />

**Question 2**
---
write a SQL query to find the salesperson and customer who reside in the same city. Return Salesman, cust_name and city.

```sql
SELECT
    s.name AS Salesman,
    c.cust_name,
    s.city
FROM salesman s
INNER JOIN customer c
    ON s.city = c.city
ORDER BY s.salesman_id, c.customer_id;

```

**Output:**

<img width="1333" height="689" alt="image" src="https://github.com/user-attachments/assets/8fb97520-ad4a-4cdd-a3db-47066f07e21a" />

**Question 3**
---
Write the SQL query that achieves the selection of the "nurse_id" from the "nurses" table (aliased as "n") and the "department_name" from the "departments" table, with an inner join on the "department_id" column and conditions filtering for a nurse with the first name 'David' and last name 'Moore'.

```sql
SELECT
    n.nurse_id,
    d.department_name
FROM nurses AS n
INNER JOIN departments AS d
    ON n.department_id = d.department_id
WHERE n.first_name = 'David'
  AND n.last_name = 'Moore';
```

**Output:**

<img width="1318" height="441" alt="image" src="https://github.com/user-attachments/assets/02337b18-3515-4cfb-9515-9077fba4b077" />

**Question 4**
---
Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "salesman_name") and the "cust_name" column from the "customer" table (aliased as "customer_name"), with a left join on the "salesman_id" column.

Customer Table: (customer_id, cust_name, city, grade, salesman_id)

Salesman Table: (salesman_id, name, city, commission)

```sql
SELECT
    s.name AS salesman_name,
    c.cust_name AS customer_name
FROM salesman AS s
LEFT JOIN customer AS c
    ON s.salesman_id = c.salesman_id;

```

**Output:**

<img width="1314" height="879" alt="image" src="https://github.com/user-attachments/assets/7ec1667e-1f41-4e4a-a2b5-ce4c429346aa" />

**Question 5**
---
Write a SQL statement to join the tables salesman, customer and orders so that the same column of each table appears once and only the relational rows are returned. 

```sql
SELECT
    ord_no,
    purch_amt,
    ord_date,
    cust_name,
    customer.city AS customer_city,
    grade,
    salesman.name AS salesman_name,
    salesman.city AS salesman_city,
    commission
FROM orders
INNER JOIN customer USING (customer_id)
INNER JOIN salesman USING (salesman_id);
```

**Output:**

<img width="1351" height="933" alt="image" src="https://github.com/user-attachments/assets/17cb51c4-e5e3-425a-b83a-334c001d7502" />

**Question 6**
---
 From the following tables write a SQL query to find salespeople who received commissions of more than 12 percent from the company. Return Customer Name, customer city, Salesman, commission.  


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS "Salesman",
    s.commission
FROM customer c
INNER JOIN salesman s
    ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**

<img width="1361" height="619" alt="image" src="https://github.com/user-attachments/assets/f1eafc94-6c63-4e11-a9be-6227660ff395" />


**Question 7**
---
Write the SQL query that achieves the selection of the first name from the "patients" table (aliased as "patient_name"), with an inner join on the "patient_id" column and a condition filtering for test results with the test name 'Blood Pressure'.

```sql
SELECT p.first_name AS patient_name
FROM patients AS p
INNER JOIN test_results AS t
    ON p.patient_id = t.patient_id
WHERE t.test_name = 'Blood Pressure';
```

**Output:**

<img width="937" height="346" alt="image" src="https://github.com/user-attachments/assets/545d01be-4945-47c3-a89e-445803075619" />

**Question 8**
---
Write the SQL query that accomplishes the selection of the first name from the "patients" table and all columns from the "surgeries" table, with an inner join on the "patient_id" column and a condition filtering for patients with the first name 'Alice'.

```sql
SELECT
    p.first_name,
    s.*
FROM patients AS p
INNER JOIN surgeries AS s
    ON p.patient_id = s.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**

<img width="1376" height="363" alt="image" src="https://github.com/user-attachments/assets/2af668cb-cbce-414b-86fa-026f8932554c" />

**Question 9**
---
Write a SQL statement to make a report with customer name, city, order number, order date, and order amount in ascending order according to the order date to determine whether any of the existing

```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS "Order Amount"
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1351" height="925" alt="image" src="https://github.com/user-attachments/assets/afc6f53b-6a11-4da5-8225-85888db2fd8a" />

**Question 10**
---
 From the following tables write a SQL query to find the salesperson(s) and the customer(s) he represents. Return Customer Name, city, Salesman, commission.


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS "Salesman",
    s.commission
FROM customer AS c
INNER JOIN salesman AS s
    ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1349" height="714" alt="image" src="https://github.com/user-attachments/assets/fbf96fdc-1349-4c48-b9c0-09e5ff70b7ca" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
