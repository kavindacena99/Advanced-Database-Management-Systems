# Advanced Database Management Systems - Complete Study Notes

These notes are written from the supplied lecture materials for **Advanced Database Management Systems / Advanced Database Systems**. They are intended for exam revision, tutorials, assignments, and practical Oracle SQL/PLSQL work.

> **How to study this README**
> 1. Read the concept sections first.
> 2. Practise the SQL and PL/SQL examples in Oracle SQL Developer or SQL*Plus.
> 3. Redraw the Mermaid diagrams on paper for exams.
> 4. Use the final cheat sheet for last-day revision.

## Contents

1. [Subject Overview](#1-subject-overview)
2. [Database and DBMS Fundamentals](#2-database-and-dbms-fundamentals)
3. [SQL Foundations and Advanced SQL](#3-sql-foundations-and-advanced-sql)
4. [SQL Tutorial Questions and Answers](#4-sql-tutorial-questions-and-answers)
5. [Relational Algebra and Relational Calculus](#5-relational-algebra-and-relational-calculus)
6. [Indexing Structures](#6-indexing-structures)
7. [Query Processing](#7-query-processing)
8. [Query Optimization](#8-query-optimization)
9. [Transaction Processing](#9-transaction-processing)
10. [Schedules, Recoverability, and Serializability](#10-schedules-recoverability-and-serializability)
11. [Transaction Support in SQL](#11-transaction-support-in-sql)
12. [Database Recovery](#12-database-recovery)
13. [Parallel Databases](#13-parallel-databases)
14. [NoSQL Databases](#14-nosql-databases)
15. [MongoDB](#15-mongodb)
16. [Oracle NoSQL Database Features](#16-oracle-nosql-database-features)
17. [PLSQL](#17-plsql)
18. [Important Comparisons](#18-important-comparisons)
19. [Exam-Focused Short Notes](#19-exam-focused-short-notes)
20. [Common Exam Mistakes](#20-common-exam-mistakes)
21. [Quick Revision Cheat Sheet](#21-quick-revision-cheat-sheet)
22. [Glossary](#22-glossary)

---

## 1. Subject Overview

Advanced Database Management Systems studies how modern database systems store, retrieve, optimize, protect, recover, and scale data. Basic database courses usually teach tables, SQL, ER modeling, normalization, and simple indexing. This subject goes further into **how the DBMS works internally** and how database professionals design reliable, high-performance systems.

**Main areas covered**

| Area | What You Must Understand |
|---|---|
| DBMS basics | Data, databases, DBMS software, tables, rows, columns, keys, relationships |
| Advanced SQL | DDL, DML, DCL, TCL, joins, subqueries, set operators, MERGE, views, sequences |
| Relational algebra | Formal operations behind SQL queries, such as selection, projection, join, union |
| Indexing | Primary, clustering, secondary, dense, sparse, multilevel, B-tree, B+ tree indexes |
| Query processing | How SQL is scanned, parsed, validated, optimized, planned, and executed |
| Query optimization | Choosing efficient query plans using rules, statistics, and cost estimates |
| Transactions | ACID properties, concurrent execution, schedules, serializability, recoverability |
| Database recovery | Logs, undo, redo, checkpoints, deferred update, immediate update, ARIES |
| Parallel databases | Partitioned data, parallel queries, parallel sort/join, speedup, scaleup |
| NoSQL and MongoDB | Document databases, BSON/JSON, collections, sharding, replication |
| Oracle NoSQL | Parent-child joins, aggregation, zone affinity, secure full text search |
| PL/SQL | Oracle procedural SQL blocks, variables, loops, cursors, exceptions, procedures, functions, triggers |

**Simple Meaning:** Advanced DBMS is about making databases **fast, correct, safe, and scalable**. [සරලව: database එක ඉක්මනට, නිවැරදිව, ආරක්ෂිතව, ලොකු data වලටත් වැඩ කරන විදිහ.]

**Exam Tip:** For theory questions, always connect a feature to its purpose: performance, correctness, concurrency, recovery, or scalability.

---

## 2. Database and DBMS Fundamentals

### What is data?

**Data** is raw facts that can be stored, processed, and interpreted. Examples:

- `101`, `"Kavinda"`, `50000`, `2026-05-30`
- A student's marks
- A bank account balance
- A product price

Data becomes **information** when it is organized and interpreted. For example, `50000` alone is data, but "Employee 101 earns Rs. 50,000 per month" is information.

### What is a database?

A **database** is an organized collection of related data. It normally models a real-world enterprise:

- University: students, courses, lecturers, enrollments
- Bank: customers, accounts, transactions
- Hospital: patients, doctors, appointments
- Streaming platform: users, movies, watch history
- Grocery store: customers, inventory, sales

### What is a DBMS?

A **Database Management System (DBMS)** is software used to define, store, retrieve, update, secure, and manage databases.

Examples:

- Oracle Database
- MySQL
- PostgreSQL
- Microsoft SQL Server
- MongoDB
- Oracle NoSQL Database

### Data vs Information vs Database vs DBMS

| Term | Meaning | Example |
|---|---|---|
| Data | Raw facts | `80`, `IT_PROG`, `Colombo` |
| Information | Processed meaningful data | "Department 80 has 34 employees" |
| Database | Organized collection of related data | HR database with employees and departments |
| DBMS | Software that manages databases | Oracle Database, MongoDB |

### DBMS advantages

- Reduces data duplication
- Improves data sharing
- Supports concurrent access by many users
- Provides security and access control
- Supports backup and recovery
- Enforces integrity constraints
- Provides query languages such as SQL
- Separates logical data view from physical storage

### Core relational terms

| Term | Meaning |
|---|---|
| Table / Relation | A set of rows and columns, such as `employees` |
| Row / Tuple | One record in a table |
| Column / Attribute | One property, such as `salary` |
| Domain | Allowed values for an attribute |
| Primary key | Column(s) that uniquely identify each row |
| Foreign key | Column(s) that reference a primary key in another table |
| Candidate key | Any column set that could uniquely identify rows |
| Composite key | A key made from more than one column |
| Relationship | Association between tables |
| Constraint | Rule enforced by the DBMS |

**Example relationship**

```text
departments.department_id 1 ---- many employees.department_id
```

One department can have many employees. Each employee belongs to one department.

**Exam Tip:** Do not confuse a **primary key** with a **primary index**. A primary key is a logical constraint. A primary index is a physical access structure.

---

## 3. SQL Foundations and Advanced SQL

SQL is the standard language for creating, querying, changing, and controlling relational databases.

### Main SQL command groups

| Group | Meaning | Commands |
|---|---|---|
| DDL | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| DML | Data Manipulation Language | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| DCL | Data Control Language | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

### DDL examples

Create a table:

```sql
CREATE TABLE students (
    student_id NUMBER(6) PRIMARY KEY,
    first_name VARCHAR2(50) NOT NULL,
    last_name  VARCHAR2(50),
    email      VARCHAR2(100) UNIQUE,
    created_at DATE DEFAULT SYSDATE
);
```

Alter a table:

```sql
ALTER TABLE students
ADD phone_number VARCHAR2(20);
```

Rename a table:

```sql
RENAME students TO msc_students;
```

Truncate a table:

```sql
TRUNCATE TABLE msc_students;
```

Drop a table:

```sql
DROP TABLE msc_students;
```

**Exam Tip:** In Oracle, most DDL statements perform an implicit commit. You normally cannot roll back a `CREATE TABLE` or `DROP TABLE`.

### DML examples

Insert:

```sql
INSERT INTO students (student_id, first_name, last_name, email)
VALUES (1, 'Kavinda', 'Perera', 'kavinda@example.com');
```

Update:

```sql
UPDATE students
SET email = 'newmail@example.com'
WHERE student_id = 1;
```

Delete:

```sql
DELETE FROM students
WHERE student_id = 1;
```

Merge:

```sql
MERGE INTO departments d
USING new_departments n
ON (d.department_id = n.department_id)
WHEN MATCHED THEN
    UPDATE SET d.department_name = n.department_name
WHEN NOT MATCHED THEN
    INSERT (department_id, department_name)
    VALUES (n.department_id, n.department_name);
```

`MERGE` is useful when data may need either update or insert. It avoids writing separate `INSERT` and `UPDATE` logic.

### TCL examples

```sql
SAVEPOINT before_salary_update;

UPDATE employees
SET salary = salary + 1000
WHERE department_id = 50;

ROLLBACK TO before_salary_update;

COMMIT;
```

| Command | Meaning |
|---|---|
| `COMMIT` | Permanently saves transaction changes |
| `ROLLBACK` | Undoes uncommitted transaction changes |
| `SAVEPOINT` | Creates a named point inside a transaction |

### DCL examples

```sql
GRANT SELECT, INSERT, UPDATE ON employees TO app_user;

REVOKE UPDATE ON employees FROM app_user;
```

### SELECT pattern

```sql
SELECT department_id, COUNT(*) AS employee_count, AVG(salary) AS avg_salary
FROM employees
WHERE salary > 3000
GROUP BY department_id
HAVING COUNT(*) > 5
ORDER BY avg_salary DESC;
```

Logical order:

1. `FROM`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `ORDER BY`

**Exam Tip:** Use `WHERE` to filter rows before grouping. Use `HAVING` to filter groups after aggregate calculation.

### Aggregate functions

```sql
SELECT
    COUNT(*) AS total_employees,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_salary,
    AVG(salary) AS avg_salary
FROM employees;
```

### Joins

Inner join:

```sql
SELECT e.employee_id, e.first_name, d.department_name
FROM employees e
JOIN departments d
  ON e.department_id = d.department_id;
```

Left outer join:

```sql
SELECT d.department_name, e.employee_id
FROM departments d
LEFT JOIN employees e
  ON d.department_id = e.department_id;
```

Self join:

```sql
SELECT e.first_name AS employee_name,
       m.first_name AS manager_name
FROM employees e
LEFT JOIN employees m
  ON e.manager_id = m.employee_id;
```

### Subqueries

Employees earning above average salary:

```sql
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

Employees earning more than all employees in department 80:

```sql
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department_id = 80
);
```

### Set operators

```sql
SELECT employee_id FROM full_time_employees
UNION
SELECT employee_id FROM contract_employees;
```

```sql
SELECT employee_id FROM employees_2025
INTERSECT
SELECT employee_id FROM employees_2026;
```

```sql
SELECT employee_id FROM employees
MINUS
SELECT manager_id FROM employees
WHERE manager_id IS NOT NULL;
```

| Operator | Meaning |
|---|---|
| `UNION` | Combines results and removes duplicates |
| `UNION ALL` | Combines results and keeps duplicates |
| `INTERSECT` | Rows common to both results |
| `MINUS` | Rows in first result but not second result |

---

## 4. SQL Tutorial Questions and Answers

The following answers use the common Oracle HR schema tables: `employees`, `departments`, and `jobs`.

### 1. Find the salary values of employees.

```sql
SELECT employee_id, first_name, last_name, salary
FROM employees;
```

Shows each employee and salary. Include employee names so the salary values are meaningful.

### 2. Find departments which are not assigned managers.

```sql
SELECT department_id, department_name
FROM departments
WHERE manager_id IS NULL;
```

`IS NULL` is used because null cannot be compared using `=`.

### 3. Find all employees in department 50 whose salary is between 2500 and 5000.

```sql
SELECT employee_id, first_name, last_name, salary, department_id
FROM employees
WHERE department_id = 50
  AND salary BETWEEN 2500 AND 5000;
```

`BETWEEN` includes both boundary values: 2500 and 5000.

### 4. Find the minimum and maximum salary values of Programmer or Accountant.

```sql
SELECT MIN(e.salary) AS min_salary,
       MAX(e.salary) AS max_salary
FROM employees e
JOIN jobs j
  ON e.job_id = j.job_id
WHERE j.job_title IN ('Programmer', 'Accountant');
```

Uses the `jobs` table because job names are stored there. If only `employees` is available, use `job_id IN ('IT_PROG', 'AC_ACCOUNT')`.

### 5. Find the names of employees whose first name begins with letter A.

```sql
SELECT first_name, last_name
FROM employees
WHERE first_name LIKE 'A%';
```

`%` means any sequence of characters.

### 6. Find all departments which are related to IT.

```sql
SELECT department_id, department_name
FROM departments
WHERE UPPER(department_name) LIKE '%IT%';
```

`UPPER` makes the search case-insensitive.

### 7. Find employees attached to department 80 in descending order of salary.

```sql
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE department_id = 80
ORDER BY salary DESC;
```

`DESC` displays highest salaries first.

### 8. Find maximum and minimum salary values of employees in department 50.

```sql
SELECT MIN(salary) AS min_salary,
       MAX(salary) AS max_salary
FROM employees
WHERE department_id = 50;
```

Aggregate functions return one summary row.

### 9. Find the number of Stock Clerks in each department making more than 3000.

```sql
SELECT department_id,
       COUNT(*) AS stock_clerk_count
FROM employees
WHERE job_id = 'ST_CLERK'
  AND salary > 3000
GROUP BY department_id;
```

`GROUP BY` is required because the question asks "in each department".

### 10. Find the average salary of employees attached to departments 50 and 80.

```sql
SELECT department_id,
       AVG(salary) AS average_salary
FROM employees
WHERE department_id IN (50, 80)
GROUP BY department_id;
```

This gives one average for department 50 and one average for department 80.

### 11. For each department where assigned employees are greater than 10, get department number and total salary.

```sql
SELECT department_id,
       COUNT(*) AS employee_count,
       SUM(salary) AS total_salary
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 10;
```

`HAVING` filters groups after counting employees.

### 12. Find employees assigned to the Finance department.

```sql
SELECT e.employee_id, e.first_name, e.last_name, d.department_name
FROM employees e
JOIN departments d
  ON e.department_id = d.department_id
WHERE d.department_name = 'Finance';
```

Use a join because the department name is in `departments`.

### 13. For each employee, retrieve the employee name and manager name.

```sql
SELECT e.first_name || ' ' || e.last_name AS employee_name,
       m.first_name || ' ' || m.last_name AS manager_name
FROM employees e
LEFT JOIN employees m
  ON e.manager_id = m.employee_id;
```

This is a self join because employees and managers are both rows in `employees`.

### 14. Get names of employees whose salaries are less than the current average salary.

```sql
SELECT first_name, last_name, salary
FROM employees
WHERE salary < (SELECT AVG(salary) FROM employees);
```

The subquery calculates the current average salary.

### 15. Retrieve employees whose salary is greater than all employees in department 80.

```sql
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department_id = 80
);
```

`> ALL` means greater than every value returned by the subquery. This is equivalent to being greater than the maximum salary in department 80.

### 16. Get employee details with the highest salary value.

```sql
SELECT *
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
```

This returns all employees tied for the highest salary.

### 17. Retrieve departments which have no managers.

```sql
SELECT department_id, department_name
FROM departments
WHERE manager_id IS NULL;
```

Same logic as question 2.

### 18. Retrieve names of employees who are not managers of a department.

```sql
SELECT e.employee_id, e.first_name, e.last_name
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.manager_id = e.employee_id
);
```

`NOT EXISTS` is safer than `NOT IN` when the subquery may contain nulls.

**Exam Tip:** When a question contains "each", "per", or "for every department", expect `GROUP BY`. When it contains "greater than average", expect a subquery.

---

## 5. Relational Algebra and Relational Calculus

Relational algebra is a formal language for relational database operations. It explains the logic behind SQL and provides a foundation for query processing and optimization.

**Simple Meaning:** Relational algebra is SQL's mathematical backbone. [සරලව: SQL query එක DBMS එක ඇතුළේ හිතන formal operations set එක.]

### Basic terms

| Term | Meaning |
|---|---|
| Relation | A table |
| Tuple | A row |
| Attribute | A column |
| Degree | Number of attributes in a relation |
| Cardinality | Number of tuples in a relation |

### Sample tables

`STUDENT`

| sid | name | city |
|---|---|---|
| 1 | Amal | Colombo |
| 2 | Bimal | Kandy |
| 3 | Chathura | Colombo |

`ENROLL`

| sid | course |
|---|---|
| 1 | DBMS |
| 1 | AI |
| 2 | DBMS |

### Selection

Selection chooses rows.

Notation:

```text
sigma city='Colombo'(STUDENT)
```

SQL:

```sql
SELECT *
FROM student
WHERE city = 'Colombo';
```

Result:

| sid | name | city |
|---|---|---|
| 1 | Amal | Colombo |
| 3 | Chathura | Colombo |

### Projection

Projection chooses columns and removes duplicate tuples.

Notation:

```text
pi name, city(STUDENT)
```

SQL:

```sql
SELECT DISTINCT name, city
FROM student;
```

### Union

`R union S` returns tuples in either relation. Relations must be union-compatible: same number of attributes and compatible domains.

```text
pi sid(STUDENT) union pi sid(ENROLL)
```

### Intersection

`R intersect S` returns tuples common to both relations.

```text
pi sid(STUDENT) intersect pi sid(ENROLL)
```

### Difference

`R - S` returns tuples in R but not in S.

```text
pi sid(STUDENT) - pi sid(ENROLL)
```

Meaning: students who are not enrolled in any course.

### Cartesian product

`R x S` combines every tuple in R with every tuple in S.

If R has 100 rows and S has 200 rows, `R x S` has 20,000 rows.

**Exam Tip:** Cartesian product is expensive because it creates many unnecessary combinations before filtering.

### Join

A join combines related tuples.

Theta join:

```text
STUDENT join STUDENT.sid = ENROLL.sid ENROLL
```

SQL:

```sql
SELECT s.sid, s.name, e.course
FROM student s
JOIN enroll e
  ON s.sid = e.sid;
```

### Natural join

Natural join automatically joins attributes with the same name and removes duplicate join columns.

```text
STUDENT natural join ENROLL
```

**Exam Warning:** Natural join can be dangerous in real SQL because it joins all same-named columns, even if you did not intend it.

### Division

Division is used for "for all" queries.

Example question: "Find students who enrolled in all required courses."

If:

- `ENROLL(sid, course)`
- `REQUIRED(course)`

Then:

```text
ENROLL ÷ REQUIRED
```

returns `sid` values that appear with every course in `REQUIRED`.

### Relational calculus

Relational calculus is declarative. It says **what** result is required, not **how** to compute it.

| Relational Algebra | Relational Calculus |
|---|---|
| Procedural | Declarative |
| Uses sequence of operations | Uses logical formulas |
| Basis for query execution plans | Basis for formal query meaning |

### SQL vs relational algebra

| SQL | Relational Algebra |
|---|---|
| Practical language used by programmers | Formal mathematical language |
| Declarative style | Procedural style |
| Supports duplicates unless `DISTINCT` is used | Relations are sets, so duplicates are removed |
| Has nulls, grouping, ordering | Basic algebra does not include all SQL features |

---

## 6. Indexing Structures

An **index** is an access structure that helps the DBMS find records faster without scanning the entire data file.

**Simple Meaning:** An index is like a book index. Instead of reading every page, you jump to the correct page quickly.

### Why indexes improve performance

Without an index:

```sql
SELECT *
FROM employees
WHERE employee_id = 100;
```

The DBMS may scan every row.

With an index on `employee_id`, the DBMS can use the index to locate the row quickly.

### Dense vs sparse index

| Type | Meaning | Example |
|---|---|---|
| Dense index | Index entry for every search key value or every record | Secondary index on `email` |
| Sparse index | Index entry for only some search key values, usually one per block | Primary index on ordered file |

### Primary index

A **primary index** is defined on an ordered data file whose ordering field is a key field.

Properties:

- Data file is ordered by the key field.
- One index entry exists for each data block.
- The index entry often stores the first key value in that block, called the block anchor.
- It is usually sparse.

### Clustering index

A **clustering index** is defined on an ordered data file whose ordering field is **not necessarily unique**.

Example: data file ordered by `department_id`. Many employees may have the same department.

Properties:

- One entry for each distinct clustering field value.
- Points to the first block containing that value.
- Usually sparse or non-dense.

### Secondary index

A **secondary index** provides another way to access a file whose primary access path already exists.

Properties:

- Can be defined on key or non-key fields.
- Data file does not need to be ordered on the secondary index field.
- Many secondary indexes can exist on one file.
- Usually dense.

### Primary vs clustering vs secondary index

| Feature | Primary Index | Clustering Index | Secondary Index |
|---|---|---|---|
| Data file ordering | Ordered on key field | Ordered on non-key field | Not necessarily ordered |
| Search field unique? | Yes | Usually no | May be yes or no |
| Number of indexes per file | Usually one | Usually one | Many possible |
| Dense or sparse | Sparse | Sparse/non-dense | Dense |
| Good for | Key lookup/range by ordering key | Grouped retrieval | Alternative search paths |

### Multilevel index

If an index file becomes large, the DBMS can build an index on the index. This creates a multilevel index.

```mermaid
flowchart TD
    L1["Top index<br/>key ranges"] --> L2A["Second-level index<br/>A-M"]
    L1 --> L2B["Second-level index<br/>N-Z"]
    L2A --> B1["Data block 1"]
    L2A --> B2["Data block 2"]
    L2B --> B3["Data block 3"]
    L2B --> B4["Data block 4"]
```

### B-tree and B+ tree

B-tree and B+ tree are dynamic multilevel indexes. They leave free space in nodes so insertions and deletions can happen without rebuilding the whole index.

| Feature | B-Tree | B+ Tree |
|---|---|---|
| Data pointers | Can exist at internal and leaf nodes | Exist only at leaf nodes |
| Internal nodes | Store keys and may point to records | Store keys only for navigation |
| Leaf nodes | Not always linked | Usually linked for range scans |
| Range queries | Good | Very good |
| Fan-out/capacity | Lower than B+ tree | Higher because internal nodes store fewer pointer types |
| Common DBMS use | Less common | Very common for database indexes |

```mermaid
flowchart TD
    R["Root<br/>30 | 60"] --> I1["Internal<br/>10 | 20"]
    R --> I2["Internal<br/>40 | 50"]
    R --> I3["Internal<br/>70 | 80"]
    I1 --> L1["Leaf<br/>5, 10, 15"]
    I1 --> L2["Leaf<br/>20, 25"]
    I2 --> L3["Leaf<br/>35, 40, 45"]
    I2 --> L4["Leaf<br/>50, 55"]
    I3 --> L5["Leaf<br/>65, 70, 75"]
    I3 --> L6["Leaf<br/>80, 85"]
    L1 -. linked leaves .-> L2 -.-> L3 -.-> L4 -.-> L5 -.-> L6
```

### Indexes on multiple keys

A composite or multi-column index uses more than one attribute.

```sql
CREATE INDEX idx_emp_dept_job
ON employees (department_id, job_id);
```

This helps queries such as:

```sql
SELECT *
FROM employees
WHERE department_id = 50
  AND job_id = 'ST_CLERK';
```

**Exam Tip:** Indexes speed up reads but add overhead to inserts, updates, and deletes because the index must also be maintained.

---

## 7. Query Processing

Query processing is the set of DBMS steps used to translate a high-level SQL query into low-level operations that retrieve the result.

### Full query processing flow

```mermaid
flowchart TD
    A["1. SQL query input"] --> B["2. Scanning / tokenizing"]
    B --> C["3. Parsing"]
    C --> D["4. Validation"]
    D --> E["5. Query tree or query graph"]
    E --> F["6. Query optimization"]
    F --> G["7. Execution plan generation"]
    G --> H["8. Code generation"]
    H --> I["9. Runtime database processor"]
    I --> J["10. Result generation"]
```

### Steps explained

| Step | Meaning |
|---|---|
| SQL query input | User submits a SQL statement |
| Scanning/tokenizing | DBMS identifies keywords, table names, column names, constants |
| Parsing | DBMS checks syntax according to SQL grammar |
| Validation | DBMS checks table names, column names, privileges, types |
| Query tree/query graph | Internal relational algebra representation is created |
| Query optimization | DBMS transforms the query and chooses efficient access methods |
| Execution plan generation | Physical operators and access paths are selected |
| Code generation | Plan is translated into executable operations |
| Runtime database processor | Executes the plan against storage and buffers |
| Result generation | Returns rows to the user/application |

### Query tree

A query tree represents relational algebra operations as internal nodes and base relations as leaf nodes.

Example SQL:

```sql
SELECT e.last_name
FROM employees e
JOIN departments d
  ON e.department_id = d.department_id
WHERE d.department_name = 'IT';
```

Simplified tree:

```mermaid
flowchart TD
    P["pi last_name"] --> J["join e.department_id = d.department_id"]
    J --> E["employees"]
    J --> S["sigma department_name='IT'"]
    S --> D["departments"]
```

### Query graph

A query graph shows relations as nodes and join/selection conditions as edges or labels. It is useful for understanding join relationships in multi-table queries.

### Execution plan

An execution plan combines:

- The query tree
- Access paths such as table scan, index scan, hash access
- Algorithms such as nested-loop join, sort-merge join, hash join
- Operator ordering

### Access path

An access path is the method used to retrieve rows:

- Full table scan
- Primary index lookup
- Secondary index lookup
- Hash lookup
- B+ tree range scan

### Intermediate results

Intermediate results are temporary outputs produced while evaluating query operations. Large intermediate results make queries slow.

**Exam Tip:** Query optimization tries to reduce intermediate result size as early as possible.

### Pipelining

Pipelining passes tuples directly from one operation to the next without writing every intermediate result to disk.

Example:

```text
select rows -> join rows -> project rows
```

If pipelined, the join can start receiving selected rows immediately.

**Simple Meaning:** Pipelining is like passing work station-to-station without storing every unfinished item in a warehouse.

---

## 8. Query Optimization

Query optimization is the process of choosing an efficient execution strategy for a query.

The same SQL query can often be executed in many equivalent ways. Some are fast; some are extremely slow.

### Why optimization is needed

Consider:

```sql
SELECT e.last_name, p.project_name
FROM employees e, works_on w, projects p
WHERE e.employee_id = w.employee_id
  AND w.project_id = p.project_id
  AND e.department_id = 5;
```

An unoptimized plan may first compute:

```text
employees x works_on x projects
```

Then apply filters. This can create millions of unnecessary combinations.

An optimized plan:

1. Select employees in department 5 first.
2. Join filtered employees with `works_on`.
3. Join the result with `projects`.
4. Project only required columns.

### Heuristic optimization

Heuristic optimization uses rule-based transformations that usually improve performance.

Important heuristic rules:

1. Perform `SELECT` operations as early as possible.
2. Perform `PROJECT` operations early to remove unnecessary columns.
3. Replace Cartesian product plus selection with `JOIN`.
4. Execute the most restrictive operations first.
5. Avoid large intermediate results.
6. Break complex selection conditions into cascaded simple selections.
7. Move selections down the query tree when possible.

**Simple Meaning:** Heuristic optimization uses "good rules of thumb". [සරලව: සාමාන්‍යයෙන් query එක fast කරන rules.]

### Cost-based optimization

Cost-based optimization estimates the cost of alternative plans and chooses the plan with the lowest estimated cost.

Cost components may include:

| Cost component | Meaning |
|---|---|
| Access cost | Disk block reads/writes |
| Storage cost | Temporary storage needed |
| Computation cost | CPU work |
| Memory usage cost | Buffer and memory needs |
| Communication cost | Network cost in distributed/parallel systems |

The optimizer uses catalog statistics:

- Number of rows
- Number of blocks
- Number of distinct values
- Index height
- Selectivity
- Join selectivity
- Available memory buffers

### Selectivity

Selectivity measures how many rows satisfy a condition.

```text
selectivity = selected rows / total rows
```

Low selectivity means the condition is very restrictive.

Example:

```sql
WHERE employee_id = 100
```

Very selective if `employee_id` is unique.

```sql
WHERE gender = 'F'
```

Less selective if many rows match.

### Selection operation algorithms

| Method | Use case |
|---|---|
| S1 Linear search | No useful access path; scan all records |
| S2 Binary search | Equality on ordered key field |
| S3 Primary index/hash key | Equality on key field |
| S4 Primary index range | Range comparison on ordered key field |
| S5 Clustering index | Equality on non-key clustering field |
| S6 Secondary B+ tree index | Equality or range using secondary index |
| S7 Conjunctive selection | Use best available access path, then test remaining conditions |
| S8 Composite index | Multiple equality conditions on indexed combined fields |

### Join algorithms

| Join algorithm | Idea | Good when |
|---|---|---|
| Nested-loop join | Compare each outer tuple with inner tuples | Small tables or no indexes |
| Single-loop/index join | Use index/hash on inner join attribute | Inner table has useful index |
| Sort-merge join | Sort both inputs by join attribute, then merge | Inputs already sorted or large equi-join |
| Hash join | Hash both inputs on join attribute | Large equi-joins |
| Partitioned hash join | Partition inputs first, then local hash joins | Very large inputs, parallel/distributed execution |

### Project and set operation algorithms

Projection:

- If projected attributes include a key, duplicates cannot occur.
- If not, sorting or hashing may be needed to remove duplicates.

Set operations:

| Operation | Common implementation |
|---|---|
| `UNION` | Sort/hash both inputs, remove duplicates |
| `INTERSECTION` | Sort/hash and keep common tuples |
| `SET DIFFERENCE` | Sort/hash and keep tuples only in first input |
| Cartesian product | Pair every tuple from first relation with every tuple from second |

### Aggregate operation implementation

Aggregates include:

- `MIN`
- `MAX`
- `SUM`
- `COUNT`
- `AVG`

Implementation choices:

- Full scan and compute
- Use index for `MIN`/`MAX`
- Sort or hash for `GROUP BY`
- Partial aggregation before final aggregation in parallel systems

### Outer join implementation

Outer join can be implemented by modifying join algorithms:

- First compute matching joined rows.
- Then add unmatched rows from the preserved side with nulls for missing attributes.

### Pipelining in optimization

Pipelining avoids writing intermediate relations to disk. Left-deep join trees are often preferred because they are suitable for pipelining and can use access paths on base relations.

### Inefficient and optimized query tree idea

Inefficient canonical tree:

```mermaid
flowchart TD
    P["pi last_name, project_name"] --> S["sigma join conditions AND department_id=5"]
    S --> X1["x"]
    X1 --> X2["x"]
    X2 --> E["EMPLOYEE"]
    X2 --> W["WORKS_ON"]
    X1 --> PR["PROJECT"]
```

Optimized tree:

```mermaid
flowchart TD
    P["pi last_name, project_name"] --> J2["join project_id"]
    J2 --> J1["join employee_id"]
    J1 --> S["sigma department_id=5"]
    S --> E["EMPLOYEE"]
    J1 --> W["WORKS_ON"]
    J2 --> PR["PROJECT"]
```

### Exam tips

- Cartesian product is expensive because it creates every possible tuple combination.
- Selection should be pushed down because it reduces rows early.
- Projection should be pushed down because it reduces columns early.
- Heuristic optimization uses rules.
- Cost-based optimization uses statistics and estimated cost.
- The chosen plan may change when table sizes, indexes, or statistics change.

---

## 9. Transaction Processing

A **transaction** is a logical unit of database work. It may contain one or many SQL operations, but it should be treated as one complete unit.

Example: bank transfer from account A to account B.

```text
T1:
read(A)
A := A - 1000
write(A)
read(B)
B := B + 1000
write(B)
commit
```

If only the debit happens and the credit fails, the database becomes inconsistent. Therefore the whole transfer must commit or roll back.

### Single-user vs multi-user system

| System | Meaning |
|---|---|
| Single-user | At most one user accesses the database at a time |
| Multi-user | Many users access the database concurrently |

### Read and write operations

| Operation | Meaning |
|---|---|
| `read_item(X)` | Reads database item X into memory |
| `write_item(X)` | Writes the value of X from memory back to database |

### Transaction states

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PartiallyCommitted: last statement executed
    PartiallyCommitted --> Committed: commit succeeds
    Active --> Failed: error / abort
    PartiallyCommitted --> Failed: failure before commit durable
    Failed --> Aborted: rollback complete
    Aborted --> [*]
    Committed --> [*]
```

| State | Meaning |
|---|---|
| Active | Transaction is executing |
| Partially committed | Final statement executed, but commit not fully completed |
| Committed | Changes permanently saved |
| Failed | Transaction cannot proceed |
| Aborted | Effects undone |
| Terminated | Transaction leaves the system |

### Commit, abort, rollback

| Term | Meaning |
|---|---|
| Commit | Successful completion; changes become permanent |
| Abort | Transaction fails and must be undone |
| Rollback | Undoing uncommitted changes |

### Concurrent execution

Concurrent execution allows multiple transactions to run interleaved. It improves:

- CPU utilization
- Disk utilization
- Response time
- Throughput

But it can also cause problems:

- Lost update
- Dirty read
- Non-repeatable read
- Phantom read
- Temporary update problem
- Incorrect summary problem

### ACID properties

| Property | Meaning | Bank transfer example |
|---|---|---|
| Atomicity | All operations happen or none happen | Debit and credit both happen, or neither happens |
| Consistency | Transaction moves DB from one valid state to another | Total money remains correct |
| Isolation | Concurrent transactions should not interfere | Other users do not see half-transfer state |
| Durability | Committed changes survive failure | Transfer remains after crash |

**Simple Meaning:** ACID means transactions are complete, correct, isolated, and permanent. [සරලව: transaction එක අඩක් වෙලා නවතින්නේ නැහැ.]

---

## 10. Schedules, Recoverability, and Serializability

### Schedule/history

A **schedule** or **history** is the order in which operations from concurrent transactions are executed.

Example:

```text
S: r1(X); r2(X); w1(X); r1(Y); w2(X); w1(Y);
```

### Serial and non-serial schedule

| Type | Meaning |
|---|---|
| Serial schedule | Each transaction completes fully before the next begins |
| Non-serial schedule | Operations of transactions are interleaved |

### Serializable schedule

A schedule is **serializable** if its effect is equivalent to some serial schedule.

**Exam Tip:** Serializable does not mean serial. It means the interleaved schedule is as correct as a serial schedule.

### Conflict

Two operations conflict if all three conditions are true:

1. They belong to different transactions.
2. They access the same data item.
3. At least one operation is a write.

### Conflict types

| Pair | Conflict? | Reason |
|---|---:|---|
| `r1(X)` and `r2(X)` | No | Both are reads |
| `r1(X)` and `w2(X)` | Yes | Same item, different transactions, one write |
| `w1(X)` and `r2(X)` | Yes | Same item, different transactions, one write |
| `w1(X)` and `w2(X)` | Yes | Same item, different transactions, both write |
| `r1(X)` and `w2(Y)` | No | Different data items |
| `r1(X)` and `w1(X)` | No conflict for serializability | Same transaction |

### Conflict serializability

Two schedules are conflict equivalent if the order of every conflicting operation pair is the same in both schedules.

A schedule is **conflict serializable** if it is conflict equivalent to some serial schedule.

### Precedence graph / serialization graph

Algorithm:

1. Create one node for each transaction.
2. For each conflicting pair, add edge `Ti -> Tj` if `Ti`'s operation occurs before `Tj`'s operation.
3. If the graph has no cycle, the schedule is conflict serializable.
4. If the graph has a cycle, the schedule is not conflict serializable.

### Worked example 1: not conflict serializable

Schedule:

```text
S1: r1(X); r2(X); w1(X); r1(Y); w2(X); w1(Y);
```

Conflicts:

| Earlier operation | Later operation | Edge |
|---|---|---|
| `r2(X)` | `w1(X)` | `T2 -> T1` |
| `r1(X)` | `w2(X)` | `T1 -> T2` |
| `w1(X)` | `w2(X)` | `T1 -> T2` |

```mermaid
graph LR
    T1 --> T2
    T2 --> T1
```

The graph has a cycle, so the schedule is **not conflict serializable**.

### Worked example 2: conflict serializable

Schedule:

```text
S2: r1(X); w1(X); r2(X); w2(X); r1(Y); w1(Y);
```

Conflicts on X produce only `T1 -> T2`.

```mermaid
graph LR
    T1 --> T2
```

No cycle exists. The schedule is conflict serializable and equivalent to serial order `T1, T2`.

### View serializability

View serializability is based on whether reads see the same values and final writes are done by the same transactions as in a serial schedule.

Important relationship:

- Every conflict-serializable schedule is view-serializable.
- Not every view-serializable schedule is conflict-serializable.
- Blind writes can create view-serializable schedules that are not conflict-serializable.

### Recoverable, cascadeless, and strict schedules

| Schedule type | Rule | Why important |
|---|---|---|
| Recoverable | A transaction commits only after transactions whose values it read have committed | Avoids committed transaction depending on aborted data |
| Cascadeless | Transactions read only committed values | Avoids cascading rollback |
| Strict | A transaction cannot read or write X until the last transaction that wrote X commits/aborts | Simplifies recovery |

Relationship:

```text
Strict => Cascadeless => Recoverable
```

**Exam Tip:** If a transaction reads uncommitted data and that writer aborts, cascading rollback may be needed.

---

## 11. Transaction Support in SQL

SQL supports transactions using transaction control statements.

### Transaction boundaries

A transaction begins when the first executable SQL statement starts after the previous transaction ends. It ends with:

- `COMMIT`
- `ROLLBACK`
- DDL implicit commit in Oracle
- Session termination depending on DBMS behavior

### COMMIT

```sql
UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 10;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 20;

COMMIT;
```

Permanently saves both updates.

### ROLLBACK

```sql
UPDATE employees
SET salary = salary * 2;

ROLLBACK;
```

Undoes the uncommitted salary update.

### SAVEPOINT

```sql
SAVEPOINT before_update;

UPDATE employees
SET salary = salary + 1000
WHERE department_id = 50;

ROLLBACK TO before_update;

COMMIT;
```

Rolls back only to the named point, not necessarily the whole transaction.

### AUTOCOMMIT

Autocommit means every individual statement is automatically committed after it succeeds. It is convenient for simple work but risky for transaction practice because you cannot easily roll back multi-step changes.

### Read consistency

Read consistency means a query sees a consistent view of data, not half-completed changes from another transaction.

### Isolation levels

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---:|---:|---:|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible |
| SERIALIZABLE | Prevented | Prevented | Prevented |

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

**Exam Tip:** Higher isolation improves correctness but may reduce concurrency.

---

## 12. Database Recovery

Database recovery restores the database to a consistent state after failure.

### Purpose of recovery

Recovery is needed to:

- Bring the database back to the last consistent state before failure.
- Preserve ACID properties.
- Undo incomplete transactions.
- Redo committed transactions whose updates were not safely written to disk.

### Types of failure

| Failure type | Meaning | Example |
|---|---|---|
| Transaction failure | One transaction fails | Constraint error, deadlock, invalid input |
| System failure | DBMS/OS/computer crashes but disk remains safe | Power failure, operating system crash |
| Media failure | Stable storage is damaged | Disk crash, corrupted storage |

### Transaction log

A transaction log records important actions before or during database changes.

Common log records:

```text
<start_transaction, T1>
<write_item, T1, X, old_value, new_value>
<commit, T1>
<abort, T1>
```

### Before image and after image

| Term | Meaning |
|---|---|
| BFIM / before image | Value before update |
| AFIM / after image | Value after update |

Example:

```text
T1 updates balance from 5000 to 4000
BFIM = 5000
AFIM = 4000
```

### Undo and redo

| Operation | Uses | Meaning |
|---|---|---|
| Undo | BFIM | Restore old values of uncommitted transactions |
| Redo | AFIM | Reapply new values of committed transactions |

**Simple Meaning:** Undo removes incomplete work. Redo repeats completed work if it was lost. [සරලව: Undo = ආපසු ගන්නවා, Redo = නැවත apply කරනවා.]

### Rollback and roll-forward

| Term | Meaning |
|---|---|
| Rollback | Undo operations of a transaction |
| Roll-forward | Redo committed operations from log |

### Write-ahead logging

Write-ahead logging (WAL) says the log must be written to stable storage before the corresponding database page is written.

Rules:

- For undo, BFIM must be in the log before AFIM overwrites it on disk.
- For redo, AFIM must be in the log before the transaction is considered committed.

### Checkpointing

A checkpoint is a point where the DBMS records recovery information and flushes important buffers to disk.

Why it helps:

- Reduces how far back the recovery manager must scan the log.
- Reduces recovery time after crash.
- Records active transactions and dirty pages.

### Recovery flow

```mermaid
flowchart LR
    A["Failure"] --> B["Analyze log"]
    B --> C["Identify committed and uncommitted transactions"]
    C --> D["Undo uncommitted transactions"]
    D --> E["Redo committed transactions if needed"]
    E --> F["Restore consistent database state"]
```

### Deferred update

In deferred update, database updates are not written to disk until after commit.

Recovery:

- No undo is needed because uncommitted changes were not written to disk.
- Redo may be needed for committed transactions.

### Immediate update

In immediate update, modified data may be written to disk before commit.

Recovery:

- Undo uncommitted transactions.
- Redo committed transactions if their changes were not fully written.

### Shadow paging

Shadow paging keeps a shadow copy and a current copy.

- BFIM is kept in shadow pages.
- AFIM is written to new pages.
- Commit switches the page table/directory to the new version.

Advantage: avoids some log-based undo.

Disadvantage: can cause fragmentation and is less flexible for high-concurrency systems.

### ARIES recovery scheme

ARIES stands for **Algorithm for Recovery and Isolation Exploiting Semantics**.

It is based on:

- Write-ahead logging
- Repeating history during redo
- Logging changes during undo
- Log sequence numbers (LSNs)
- Transaction table
- Dirty page table
- Fuzzy checkpointing

ARIES phases:

| Phase | Purpose |
|---|---|
| Analysis | Determine dirty pages and transactions active at crash time |
| Redo | Repeat history to reconstruct the database state at crash time |
| Undo | Undo transactions that were active/uncommitted at crash time |

### Recovery in multidatabase systems

A multidatabase system may combine different database systems at different sites. Recovery is harder because each site may use different DBMS software and transaction protocols. Coordinated commit protocols are needed to ensure global consistency.

### Exam-focused recovery points

- Logs are essential because memory contents are lost after crash.
- Undo preserves atomicity.
- Redo preserves durability.
- Checkpointing improves recovery speed.
- WAL ensures the log contains enough information before data pages change.
- Deferred update usually needs redo only.
- Immediate update may need both undo and redo.

---

## 13. Parallel Databases

A **parallel database** uses multiple processors, disks, or nodes to execute database operations faster.

### Why parallel databases are useful

- Large tables can be stored across many disks.
- Multiple processors can scan partitions at the same time.
- Expensive operations such as sorting, joining, and aggregation can be divided.
- More hardware can improve throughput and response time.

### Forms of parallelism

| Type | Meaning |
|---|---|
| I/O parallelism | Data is partitioned across multiple disks so reads/writes happen in parallel |
| Interquery parallelism | Different queries/transactions run in parallel |
| Intraquery parallelism | One query is split into parallel tasks |
| Intraoperation parallelism | One operation, such as sort or join, runs in parallel |
| Interoperation parallelism | Different operations in one query run in parallel |

### Horizontal partitioning

Horizontal partitioning divides rows across disks or processors.

```mermaid
flowchart LR
    R["EMPLOYEES table"] --> P1["Disk/Processor 1<br/>Rows 1-2500"]
    R --> P2["Disk/Processor 2<br/>Rows 2501-5000"]
    R --> P3["Disk/Processor 3<br/>Rows 5001-7500"]
    R --> P4["Disk/Processor 4<br/>Rows 7501-10000"]
```

### Partitioning methods

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| Round-robin | Distributes tuples cyclically across disks | Good load balance for full scans | Poor for point/range queries |
| Hash partitioning | Uses hash function on partition attribute | Good for equality lookup and equi-join | Poor for range queries |
| Range partitioning | Uses value ranges | Good for range queries and clustering | Can suffer from skew if ranges are badly chosen |

### Data skew

Skew happens when some partitions have much more data or work than others.

Types:

- Partition skew: uneven number of tuples per partition
- Execution skew: one processor has much more work

**Exam Tip:** Parallel execution is only as fast as the slowest heavily loaded partition.

### Parallel sort

Typical approach:

1. Partition data by sort key ranges.
2. Send each range to a processor.
3. Each processor sorts locally.
4. Concatenate sorted partitions.

### Parallel join

For equi-joins:

1. Partition both relations on join attributes using the same hash function or range vector.
2. Send matching partitions to the same processor.
3. Each processor computes a local join.
4. Combine local join results.

### Fragment-and-replicate join

If partitioning is not suitable, one relation can be partitioned and another replicated across processors. This works for many join conditions but may cost more communication.

### Speedup and scaleup

| Term | Meaning |
|---|---|
| Speedup | Same data, more processors, less time |
| Scaleup | More data and more processors, same response time |

```text
Speedup = old execution time / new execution time
```

**Exam Tip:** Perfect linear speedup is rare because of communication cost, skew, synchronization, and resource contention.

### Parallel DB vs distributed DB

| Parallel Database | Distributed Database |
|---|---|
| Designed mainly for performance | Designed mainly for data distribution and local autonomy |
| Nodes often tightly coupled | Nodes may be geographically separated |
| One DBMS controls parallel execution | Different sites may manage local data |
| Goal: speed and throughput | Goal: sharing distributed data reliably |

---

## 14. NoSQL Databases

NoSQL means **Not only SQL**. It refers to non-relational or distributed database systems that use data models other than traditional tables.

### Why NoSQL became popular

- Web and mobile applications generate massive data.
- Data may be semi-structured or rapidly changing.
- Horizontal scaling is often needed.
- Some applications need high availability more than strict consistency.
- Document and key-value models fit application objects naturally.

### BASE vs ACID

| ACID | BASE |
|---|---|
| Atomicity, Consistency, Isolation, Durability | Basically Available, Soft state, Eventually consistent |
| Strong consistency focus | Availability and partition tolerance focus |
| Common in RDBMS | Common in many NoSQL systems |

**Exam Tip:** NoSQL does not mean "no query language" or "no SQL ever". It means non-relational models and often flexible schemas.

### Types of NoSQL databases

| Type | Data model | Good use case |
|---|---|---|
| Document database | JSON/BSON documents | User profiles, catalog items, content management |
| Key-value store | Key maps to value | Sessions, cache, shopping cart |
| Column-family database | Rows with flexible columns grouped into families | Time-series, large-scale analytics |
| Graph database | Nodes and edges | Social networks, recommendations, fraud detection |

### SQL vs NoSQL

| Feature | SQL / RDBMS | NoSQL |
|---|---|---|
| Schema | Fixed/predefined | Dynamic/flexible |
| Data model | Tables and rows | Document, key-value, column-family, graph |
| Scalability | Often vertical scaling | Often horizontal scaling |
| Query support | Strong SQL, joins, aggregation | Depends on database type |
| Transactions | Strong ACID support | Often BASE/eventual consistency, though many support transactions now |
| Best use cases | Complex queries, strict consistency, normalized data | Large scale, flexible schema, high availability |

---

## 15. MongoDB

MongoDB is an open-source, document-oriented database designed for scalability and developer agility.

### Core MongoDB terms

| RDBMS | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | `_id` field |
| Join | Embedded document or `$lookup` |
| Partition | Shard |

### Document-oriented database

MongoDB stores data as JSON-like BSON documents.

Example document:

```javascript
{
  _id: ObjectId("..."),
  name: "Kavinda",
  age: 24,
  course: "MSc Computer Science",
  subjects: ["Advanced DBMS", "Advanced Algorithms"]
}
```

### JSON and BSON

| Term | Meaning |
|---|---|
| JSON | Human-readable document format |
| BSON | Binary JSON-like format used internally by MongoDB |

### Dynamic schema

Documents in the same collection do not need exactly the same fields.

```javascript
{ name: "Amal", course: "DBMS" }
{ name: "Bimal", course: "DBMS", phone: "0771234567" }
```

This is flexible, but the application must still manage data quality.

### Embedded documents

Instead of splitting related data into many tables, MongoDB can embed related data.

```javascript
{
  name: "Kavinda",
  address: {
    city: "Colombo",
    country: "Sri Lanka"
  }
}
```

### MongoDB examples

Insert one document:

```javascript
db.students.insertOne({
  name: "Kavinda",
  age: 24,
  course: "MSc Computer Science",
  subjects: ["Advanced DBMS", "Advanced Algorithms"]
});
```

Find documents:

```javascript
db.students.find({ course: "MSc Computer Science" });
```

Update:

```javascript
db.students.updateOne(
  { name: "Kavinda" },
  { $set: { age: 25 } }
);
```

Create index:

```javascript
db.students.createIndex({ course: 1 });
```

Aggregation:

```javascript
db.students.aggregate([
  { $unwind: "$subjects" },
  { $group: { _id: "$subjects", count: { $sum: 1 } } }
]);
```

### Replication and high availability

Replication keeps copies of data on multiple servers. If one server fails, another can take over.

Benefits:

- Fault tolerance
- Higher availability
- Read scaling in some configurations

### Sharding and scaling

Sharding distributes a large dataset across multiple machines.

```mermaid
flowchart LR
    App["Application"] --> Router["mongos router"]
    Router --> S1["Shard 1<br/>student_id 1-10000"]
    Router --> S2["Shard 2<br/>student_id 10001-20000"]
    Router --> S3["Shard 3<br/>student_id 20001-30000"]
```

**Exam Tip:** Replication copies data for availability. Sharding splits data for horizontal scaling.

---

## 16. Oracle NoSQL Database Features

The Oracle NoSQL 18.1 feature material highlights four important features.

### Parent-child join

Oracle NoSQL supports a special join among tables in the same table hierarchy.

Meaning:

- Parent table stores main entity data.
- Child table stores dependent data.
- The `NESTED TABLES` clause can query parent and child data together.
- Semantically similar to a left outer join.

Example use case:

```sql
SELECT c.id, cq.quotes
FROM NESTED TABLES (
    customer c DESCENDANTS
    (customer.quotes cq ON cq.quotes.charges > 16900)
);
```

Useful because:

- It can execute as parallel scans on shards.
- Parent and child predicates can be included.
- Indexes on target table predicates can improve retrieval.

### Aggregation

Oracle NoSQL supports aggregate functions:

- `SUM`
- `COUNT`
- `AVG`
- `MIN`
- `MAX`

Example:

```sql
SELECT MAX(cq.quotes.existingIns.premium)
FROM customer.quotes cq
WHERE id = 10101010;
```

Useful because it summarizes large datasets directly in the database.

### Zone affinity

Zone affinity lets administrators place master nodes close to user applications.

Useful because:

- Reduces write latency.
- Gives more predictable performance.
- Redistributes master nodes if a master affinity zone fails.

Simple use case:

```text
If application servers are in Zone 2 and Zone 3,
configure master affinity for Zone 2 and Zone 3
so write operations reach nearby master nodes.
```

### Secure full text search

Oracle NoSQL can integrate table data with Elasticsearch for full text search.

Useful because:

- Enables richer text search over NoSQL table data.
- Text indexes are maintained by a remote Elasticsearch service.
- Secure connections can use security plugins such as TLS/SSL, Kerberos/SPNEGO, Shield, or X-Pack depending on setup.

Simple use case:

```text
Search insurance quote descriptions for matching text,
return primary keys from Elasticsearch,
then fetch full records from Oracle NoSQL.
```

---

## 17. PLSQL

PL/SQL is Oracle's procedural extension to SQL. It combines SQL with programming constructs such as variables, conditions, loops, cursors, exceptions, procedures, functions, packages, and triggers.

### SQL vs PL/SQL

| SQL | PL/SQL |
|---|---|
| Declarative query language | Procedural block-structured language |
| Executes one statement at a time | Executes a block of statements |
| Used for data retrieval and manipulation | Used for application logic close to the database |
| No variables/loops in standard SQL queries | Supports variables, IF, loops, exceptions |

### Advantages of PL/SQL

- Groups multiple SQL statements into one block.
- Reduces network traffic.
- Supports procedural logic.
- Supports modular programming with procedures/functions/packages.
- Handles errors using exceptions.
- Can enforce business rules using triggers.

### PL/SQL block structure

```plsql
DECLARE
    -- optional declarations
BEGIN
    -- executable statements
EXCEPTION
    -- optional error handling
END;
/
```

| Section | Purpose |
|---|---|
| `DECLARE` | Variables, constants, cursors |
| `BEGIN` | Main executable code |
| `EXCEPTION` | Error handling |
| `END;` | End of block |

### Hello World

```plsql
SET SERVEROUTPUT ON;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Hello World');
END;
/
```

Explanation: `DBMS_OUTPUT.PUT_LINE` prints output to the console.

### Variable declaration

```plsql
SET SERVEROUTPUT ON;

DECLARE
    v_message VARCHAR2(50) := 'Hello World!';
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_message);
END;
/
```

### Selecting into variables

```plsql
SET SERVEROUTPUT ON;

DECLARE
    v_first_name employees.first_name%TYPE;
BEGIN
    SELECT first_name
    INTO v_first_name
    FROM employees
    WHERE employee_id = 100;

    DBMS_OUTPUT.PUT_LINE(v_first_name);
END;
/
```

`%TYPE` makes the variable use the same datatype as the table column.

### IF example

```plsql
SET SERVEROUTPUT ON;

DECLARE
    v_salary employees.salary%TYPE := 4500;
BEGIN
    IF v_salary >= 10000 THEN
        DBMS_OUTPUT.PUT_LINE('High salary');
    ELSIF v_salary >= 5000 THEN
        DBMS_OUTPUT.PUT_LINE('Medium salary');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Low salary');
    END IF;
END;
/
```

### LOOP example

```plsql
SET SERVEROUTPUT ON;

DECLARE
    v_counter NUMBER := 1;
BEGIN
    LOOP
        DBMS_OUTPUT.PUT_LINE('Counter = ' || v_counter);
        v_counter := v_counter + 1;
        EXIT WHEN v_counter > 5;
    END LOOP;
END;
/
```

### FOR loop example

```plsql
SET SERVEROUTPUT ON;

BEGIN
    FOR i IN 1..5 LOOP
        DBMS_OUTPUT.PUT_LINE('i = ' || i);
    END LOOP;
END;
/
```

### Cursor example

```plsql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR c_emp IS
        SELECT first_name, salary
        FROM employees
        WHERE department_id = 50;
BEGIN
    FOR r_emp IN c_emp LOOP
        DBMS_OUTPUT.PUT_LINE(r_emp.first_name || ' earns ' || r_emp.salary);
    END LOOP;
END;
/
```

A cursor processes multi-row query results row by row.

### Exception example

```plsql
SET SERVEROUTPUT ON;

DECLARE
    v_salary employees.salary%TYPE;
BEGIN
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE employee_id = -1;

    DBMS_OUTPUT.PUT_LINE(v_salary);
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee found.');
    WHEN TOO_MANY_ROWS THEN
        DBMS_OUTPUT.PUT_LINE('Query returned more than one row.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Unexpected error: ' || SQLERRM);
END;
/
```

### Procedure example

```plsql
CREATE OR REPLACE PROCEDURE raise_salary (
    p_employee_id IN employees.employee_id%TYPE,
    p_amount      IN NUMBER
) AS
BEGIN
    UPDATE employees
    SET salary = salary + p_amount
    WHERE employee_id = p_employee_id;
END;
/
```

Execute:

```plsql
BEGIN
    raise_salary(100, 1000);
END;
/
```

### Function example

```plsql
CREATE OR REPLACE FUNCTION get_annual_salary (
    p_employee_id IN employees.employee_id%TYPE
) RETURN NUMBER AS
    v_salary employees.salary%TYPE;
BEGIN
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE employee_id = p_employee_id;

    RETURN v_salary * 12;
END;
/
```

Use:

```sql
SELECT get_annual_salary(100) AS annual_salary
FROM dual;
```

### Package concept

A package groups related procedures, functions, variables, and cursors.

```plsql
CREATE OR REPLACE PACKAGE emp_pkg AS
    PROCEDURE raise_salary(p_employee_id NUMBER, p_amount NUMBER);
    FUNCTION annual_salary(p_employee_id NUMBER) RETURN NUMBER;
END emp_pkg;
/
```

### Trigger example

```plsql
CREATE OR REPLACE TRIGGER trg_emp_salary_check
BEFORE INSERT OR UPDATE OF salary ON employees
FOR EACH ROW
BEGIN
    IF :NEW.salary < 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Salary cannot be negative');
    END IF;
END;
/
```

A trigger runs automatically when a specified event occurs.

**Exam Tip:** A procedure performs an action. A function returns a value. A trigger fires automatically.

---

## 18. Important Comparisons

### SQL vs NoSQL

| SQL | NoSQL |
|---|---|
| Relational tables | Non-relational models |
| Fixed schema | Flexible schema |
| Strong SQL queries | Database-specific query APIs |
| ACID transactions | Often BASE/eventual consistency |
| Vertical scaling common | Horizontal scaling common |
| Good for complex joins | Good for flexible large-scale data |

### DBMS vs RDBMS

| DBMS | RDBMS |
|---|---|
| General database management system | DBMS based on relational model |
| May store data in many models | Stores data in tables |
| May not enforce relationships | Supports keys and relational constraints |
| Example: file-based DBMS, NoSQL DBMS | Oracle, MySQL, PostgreSQL |

### Relational Algebra vs SQL

| Relational Algebra | SQL |
|---|---|
| Formal | Practical |
| Procedural | Mostly declarative |
| Set-based, no duplicates | Bag-based by default, duplicates allowed |
| Used for query optimization theory | Used by users and applications |

### Heuristic optimization vs cost-based optimization

| Heuristic Optimization | Cost-Based Optimization |
|---|---|
| Uses transformation rules | Uses estimated costs |
| Faster to apply | More accurate when statistics are good |
| Example: push selections down | Example: compare hash join vs nested-loop join |
| Does not require detailed statistics | Requires catalog statistics |

### Query tree vs query graph

| Query Tree | Query Graph |
|---|---|
| Hierarchical representation | Graph representation |
| Operations are internal nodes | Relations often nodes, predicates edges |
| Shows execution structure clearly | Shows join relationships clearly |

### Primary index vs secondary index

| Primary Index | Secondary Index |
|---|---|
| Based on ordering key of data file | Alternative access path |
| Usually sparse | Usually dense |
| Usually one | Many possible |
| Good for ordered key lookups | Good for non-ordering search fields |

### B-Tree vs B+ Tree

| B-Tree | B+ Tree |
|---|---|
| Data pointers at multiple levels | Data pointers at leaves only |
| Less efficient for range scans | Very efficient for range scans |
| Internal nodes can store records | Internal nodes guide search only |
| Lower fan-out | Higher fan-out |

### Serial schedule vs serializable schedule

| Serial Schedule | Serializable Schedule |
|---|---|
| Transactions do not interleave | Transactions may interleave |
| Always correct if each transaction is correct | Correct if equivalent to a serial schedule |
| Less concurrency | More concurrency |

### Recoverable vs cascadeless vs strict schedule

| Recoverable | Cascadeless | Strict |
|---|---|---|
| Commit after transactions whose data was read | Read only committed data | Do not read/write item until previous writer commits/aborts |
| Avoids unrecoverable commits | Avoids cascading rollback | Simplifies recovery |
| Weakest of the three | Stronger | Strongest |

### Undo vs redo

| Undo | Redo |
|---|---|
| Uses before image | Uses after image |
| Removes uncommitted work | Reapplies committed work |
| Supports atomicity | Supports durability |

### Commit vs rollback

| Commit | Rollback |
|---|---|
| Saves changes permanently | Undoes uncommitted changes |
| Ends transaction successfully | Ends transaction unsuccessfully |
| Changes become durable | Database returns to earlier state |

### Transaction failure vs system failure vs media failure

| Transaction Failure | System Failure | Media Failure |
|---|---|---|
| One transaction fails | Computer/DBMS crashes | Disk/storage damaged |
| Undo may be enough | Undo/redo from log | Restore backup and redo logs |
| Example: deadlock victim | Example: power failure | Example: disk crash |

### Parallel DB vs distributed DB

| Parallel DB | Distributed DB |
|---|---|
| Main goal is faster execution | Main goal is distributed data management |
| Usually tightly coupled | Usually loosely coupled |
| Parallel query plans | Distributed transactions and replication |

---

## 19. Exam-Focused Short Notes

### What is a DBMS?

A DBMS is software that allows users and applications to define, store, query, update, secure, and recover databases. It provides data independence, concurrency control, transaction management, backup, recovery, and query processing.

### Explain ACID properties.

ACID properties ensure reliable transactions. Atomicity means all operations complete or none do. Consistency means a transaction preserves database rules. Isolation means concurrent transactions do not interfere. Durability means committed changes survive failures.

### What is query optimization?

Query optimization is the DBMS process of selecting an efficient execution plan for a query. It considers equivalent relational algebra expressions, access paths, join orders, available indexes, and cost estimates.

### Explain heuristic query optimization.

Heuristic optimization applies rule-based transformations that usually reduce execution cost. Examples include pushing selections and projections down the query tree, replacing Cartesian product plus selection with join, and executing restrictive operations early.

### Explain cost-based query optimization.

Cost-based optimization estimates the cost of alternative plans using statistics such as row counts, block counts, index levels, selectivity, and memory availability. The optimizer chooses the plan with the lowest estimated cost.

### What is a transaction schedule?

A schedule is the order of read, write, commit, and abort operations from multiple concurrent transactions. It shows how transactions are interleaved.

### What is conflict serializability?

A schedule is conflict serializable if it is conflict equivalent to a serial schedule. It can be tested by building a precedence graph. If the graph has no cycle, the schedule is conflict serializable.

### What is a precedence graph?

A precedence graph is a directed graph with transactions as nodes. An edge `Ti -> Tj` is added when an operation of `Ti` occurs before a conflicting operation of `Tj`. A cycle means the schedule is not conflict serializable.

### Explain database recovery.

Database recovery restores a database to a consistent state after transaction, system, or media failure. It uses logs, undo, redo, checkpoints, backups, and recovery algorithms such as ARIES.

### Explain checkpointing.

Checkpointing records recovery information and flushes selected buffers to disk. It reduces recovery time because the recovery manager does not need to scan the entire log from the beginning.

### Explain undo and redo.

Undo restores before images to remove uncommitted changes. Redo restores after images to ensure committed changes are reflected on disk.

### Explain B+ tree index.

A B+ tree is a dynamic multilevel index where internal nodes guide search and all data pointers are stored at leaf nodes. Leaf nodes are usually linked, making range queries efficient.

### Compare SQL and NoSQL.

SQL databases use relational tables, fixed schemas, joins, and strong ACID transactions. NoSQL databases use document, key-value, column-family, or graph models, often with flexible schemas and horizontal scaling.

### Explain MongoDB document model.

MongoDB stores data as BSON documents inside collections. Documents can contain nested fields and arrays, allowing related data to be embedded together instead of normalized into many tables.

### Explain parallel database systems.

A parallel database uses multiple disks/processors to execute database operations simultaneously. It supports I/O parallelism, interquery parallelism, intraquery parallelism, parallel sort, parallel join, speedup, and scaleup.

---

## 20. Common Exam Mistakes

- Confusing rollback with roll-forward.
- Confusing undo with redo.
- Confusing serial schedules with serializable schedules.
- Forgetting that two read operations do not conflict.
- Adding precedence graph edges for operations from the same transaction.
- Forgetting that conflict serializability requires an acyclic graph.
- Thinking NoSQL means "no SQL at all".
- Using `WHERE` instead of `HAVING` for aggregate filters.
- Forgetting `GROUP BY` when selecting non-aggregated columns with aggregates.
- Using `= NULL` instead of `IS NULL`.
- Using `NOT IN` when the subquery may return nulls.
- Confusing primary key with primary index.
- Confusing B-tree and B+ tree.
- Saying a secondary index is always sparse.
- Forgetting that projection in relational algebra removes duplicates.
- Treating Cartesian product as the same as join.
- Assuming indexes always improve every query.
- Forgetting that DDL may auto-commit in Oracle.
- Confusing replication with sharding in MongoDB.

---

## 21. Quick Revision Cheat Sheet

### Key definitions

| Term | Quick meaning |
|---|---|
| Data | Raw facts |
| Database | Organized collection of related data |
| DBMS | Software to manage databases |
| Transaction | Logical unit of work |
| Schedule | Interleaving order of transaction operations |
| Index | Access path for faster retrieval |
| Query optimizer | Component that chooses efficient execution plan |
| Checkpoint | Recovery marker that reduces log scanning |

### SQL patterns

```sql
-- Group filter
SELECT department_id, COUNT(*)
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 10;
```

```sql
-- Above average
SELECT *
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

```sql
-- Not a manager
SELECT e.*
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM employees m
    WHERE m.manager_id = e.employee_id
);
```

```sql
-- Self join
SELECT e.first_name employee, m.first_name manager
FROM employees e
LEFT JOIN employees m
  ON e.manager_id = m.employee_id;
```

### Transaction rules

- `COMMIT` saves.
- `ROLLBACK` undoes uncommitted work.
- `SAVEPOINT` marks a point inside a transaction.
- ACID = Atomicity, Consistency, Isolation, Durability.

### Conflict rules

Two operations conflict only if:

1. Different transactions
2. Same data item
3. At least one write

No conflict:

```text
r1(X), r2(X)
r1(X), w1(X)
r1(X), w2(Y)
```

Conflict:

```text
r1(X), w2(X)
w1(X), r2(X)
w1(X), w2(X)
```

### Serializability rule

```text
Precedence graph has no cycle => conflict serializable
Precedence graph has cycle => not conflict serializable
```

### Recovery rules

- Undo uncommitted transactions.
- Redo committed transactions if necessary.
- WAL writes log before database page.
- Checkpoint reduces recovery time.
- Strict schedules simplify recovery.

### Optimization rules

- Push `SELECT` down.
- Push `PROJECT` down.
- Replace `x + sigma` with join.
- Execute most restrictive operations first.
- Avoid Cartesian products.
- Use indexes only when selective enough.

### Indexing rules

- Primary index: ordered key, sparse.
- Clustering index: ordered non-key, one entry per distinct value.
- Secondary index: alternative access, usually dense.
- B+ tree: data pointers at leaves; excellent for range queries.

### MongoDB key terms

| MongoDB term | Meaning |
|---|---|
| Collection | Similar to table |
| Document | Similar to row, stored as BSON |
| Field | Similar to column |
| Embedded document | Nested object inside document |
| Replication | Copies data for availability |
| Sharding | Splits data for scaling |

---

## 22. Glossary

| Term | Meaning |
|---|---|
| DBMS | Software for creating, storing, querying, securing, and recovering databases |
| RDBMS | Relational DBMS that stores data in tables |
| SQL | Structured Query Language for relational databases |
| PL/SQL | Oracle procedural extension to SQL |
| Transaction | Logical unit of database work |
| Schedule | Order of operations from concurrent transactions |
| Serializability | Correctness property where a schedule is equivalent to a serial schedule |
| Recoverability | Property ensuring committed transactions do not depend on aborted transactions |
| Index | Data structure that improves retrieval speed |
| B+ Tree | Dynamic multilevel index with data pointers at leaf nodes |
| Query optimizer | DBMS component that selects an efficient execution plan |
| Execution plan | Physical strategy used to execute a query |
| Checkpoint | Log/recovery marker that reduces recovery work |
| Log | Sequential record of transaction actions used for recovery |
| Undo | Restore old values to remove uncommitted changes |
| Redo | Reapply new values of committed changes |
| NoSQL | Non-relational or not-only-SQL database approach |
| MongoDB | Document-oriented NoSQL database using BSON documents |
| Sharding | Horizontal partitioning across servers |
| Replication | Maintaining copies of data on multiple servers |
| Parallelism | Executing multiple database tasks at the same time |
| Selectivity | Fraction of rows satisfying a condition |
| Access path | Method used to retrieve records, such as table scan or index scan |
| Pipelining | Passing tuples between operators without materializing all intermediate results |
| Dirty read | Reading uncommitted data from another transaction |
| Phantom read | New rows appear when a query is repeated in the same transaction |
| ARIES | Log-based recovery algorithm using analysis, redo, and undo |

---

## Final Exam Strategy

For long theory answers, use this pattern:

```text
Definition -> Why it is needed -> Main rules/steps -> Example -> Exam warning
```

For problem-solving questions:

- SQL: identify tables, filters, joins, grouping, aggregate filters.
- Serializability: list conflicts, draw graph, check cycles.
- Recovery: identify committed/uncommitted transactions, decide undo/redo.
- Optimization: push selections/projections, replace Cartesian products with joins.
- Indexing: decide whether the search field is ordering/non-ordering, key/non-key, dense/sparse.
