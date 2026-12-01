# Database Management Systems

**Class:** F.Y.B.C.A (Data Science) | **Semester:** II

---

## Table of Contents

- [Unit I: Fundamentals of DBMS](#unit-i-fundamentals-of-dbms)
- [Unit II: Advanced RDBMS Concepts](#unit-ii-advanced-rdbms-concepts)
- [Unit III: Introduction to NoSQL with MongoDB](#unit-iii-introduction-to-nosql-with-mongodb)
- [Unit IV: Advanced MongoDB and Fundamentals of Cassandra](#unit-iv-advanced-mongodb-and-fundamentals-of-cassandra)

---

# Unit I: Fundamentals of DBMS

## 1.1 Introduction to Databases

### Data, Information, Database
| Term | Meaning | Example |
|---|---|---|
| **Data** | Raw, unprocessed facts and figures | `85, Asha, 19` |
| **Information** | Processed, meaningful data | "Asha, aged 19, scored 85 marks" |
| **Database** | An organized collection of related data, stored electronically | Student database of a college |
| **DBMS** | Software that creates, stores, manages and controls access to a database | MySQL, PostgreSQL, Oracle, MongoDB |

### Advantages of DBMS over File Systems
| File System | DBMS |
|---|---|
| High **data redundancy** (same data in many files) | Redundancy is controlled |
| **Data inconsistency** (copies don't match) | Data stays consistent |
| Difficult to search and retrieve data | Easy querying with SQL |
| Poor security | Strong security (users, roles, permissions) |
| No proper concurrent access control | Supports multiple users safely |
| Data dependent on the application program | **Data independence** |
| No backup and recovery support | Built-in backup and recovery |
| No integrity constraints | Integrity constraints are enforced |

### Types of Databases

**1. Hierarchical Database**
- Data is organized in a **tree** structure (parent → children).
- Each child has **only one parent** (one-to-many relationships).
- Example: IBM IMS. Drawback: rigid, many-to-many is hard.

**2. Network Database**
- Data is organized as a **graph**; a record can have **multiple parents** (many-to-many).
- Records are connected using links/pointers.
- Example: IDS, IDMS. Drawback: complex structure.

**3. Relational Database (RDBMS)**
- Data is stored in **tables (relations)** made of rows and columns.
- Tables are linked using **keys**; queried with **SQL**.
- Examples: MySQL, PostgreSQL, Oracle, SQL Server. Most widely used.

**4. Object-Oriented Database**
- Data is stored as **objects** (data + methods), like in OOP (classes, inheritance).
- Suitable for complex data such as multimedia and CAD.
- Examples: db4o, ObjectDB.

---

## 1.2 Database Architecture and Models

### Three-Level Architecture (ANSI-SPARC)
```
   +----------------------------------------------+
   |   EXTERNAL LEVEL (View Level)                |  ← what each user sees
   |   View 1     View 2     View 3               |
   +----------------------+-----------------------+
                          |   External/Conceptual mapping
   +----------------------v-----------------------+
   |   CONCEPTUAL LEVEL (Logical Level)           |  ← what data is stored,
   |   Tables, relationships, constraints         |    and relationships
   +----------------------+-----------------------+
                          |   Conceptual/Internal mapping
   +----------------------v-----------------------+
   |   INTERNAL LEVEL (Physical Level)            |  ← how data is stored
   |   Files, indexes, storage structures         |    on disk
   +----------------------------------------------+
```
| Level | Description |
|---|---|
| **Internal (Physical)** | Describes **how** data is physically stored (files, indexes, blocks) |
| **Conceptual (Logical)** | Describes **what** data is stored and the relationships; one view for the whole database (designed by the DBA) |
| **External (View)** | Describes the part of the database relevant to **each user/application**; hides the rest |

### Data Independence
The ability to change the schema at one level **without affecting** the schema at the next higher level.
- **Physical Data Independence**: changing the internal level (storage, indexes) does not affect the conceptual level.
- **Logical Data Independence**: changing the conceptual level (adding a column/table) does not affect the external views or application programs. (Harder to achieve.)

### ER Model (Entity-Relationship Model)
A **high-level conceptual model** used to design a database using diagrams.

**Entity**: a real-world object that can be distinguished (Student, Course).
- **Strong entity**: has its own primary key.
- **Weak entity**: has no primary key of its own; depends on a strong entity (e.g., Dependent of Employee).
- **Entity set**: collection of similar entities.

**Attributes**: properties of an entity.
| Type | Meaning | Example |
|---|---|---|
| Simple | Cannot be divided | `age` |
| Composite | Can be divided into parts | `name` → first, last |
| Single-valued | One value | `roll_no` |
| Multi-valued | Many values | `phone_numbers` |
| Derived | Calculated from other attributes | `age` from `date_of_birth` |
| Key | Uniquely identifies an entity | `student_id` |

**Relationships**: association between entities (Student **enrolls in** Course).

**Cardinality (mapping constraints)**
| Type | Meaning | Example |
|---|---|---|
| One-to-One (1:1) | One entity ↔ one entity | Person – Passport |
| One-to-Many (1:N) | One entity ↔ many entities | Department – Employees |
| Many-to-One (N:1) | Many ↔ one | Employees – Department |
| Many-to-Many (M:N) | Many ↔ many | Student – Course |

**ER Diagram Symbols**
| Symbol | Represents |
|---|---|
| Rectangle | Entity |
| Double rectangle | Weak entity |
| Ellipse (oval) | Attribute |
| Double ellipse | Multi-valued attribute |
| Dashed ellipse | Derived attribute |
| Underlined text inside ellipse | Key attribute |
| Diamond | Relationship |
| Lines | Connect entities, attributes, relationships |

**Example ER Diagram (Student – Course)**
```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : "makes"
    COURSE  ||--o{ ENROLLMENT : "has"
    STUDENT {
        int student_id PK
        string name
        string city
        int age
    }
    COURSE {
        int course_id PK
        string course_name
        int credits
    }
    ENROLLMENT {
        int enroll_id PK
        int student_id FK
        int course_id FK
        string grade
    }
```
> Student and Course have a **many-to-many** relationship, which is converted into a separate `ENROLLMENT` table.

---

## 1.3 Relational Model Basics

### Structure of Relations
| Term | Meaning |
|---|---|
| **Relation** | A table |
| **Tuple** | A row (record) |
| **Attribute** | A column (field) |
| **Domain** | Set of allowed values for an attribute |
| **Degree** | Number of columns (attributes) |
| **Cardinality** | Number of rows (tuples) |
| **Schema** | Structure/design of a table |

**Properties of a relation:** each cell holds a single (atomic) value; column names are unique; rows are unique; the order of rows/columns does not matter.

**Example: `Student` table**
| student_id | name | city | age |
|---|---|---|---|
| 1 | Asha | Mumbai | 19 |
| 2 | Ravi | Pune | 20 |
| 3 | Neha | Delhi | 19 |

Here, Degree = 4, Cardinality = 3.

### Keys
| Key | Description | Example |
|---|---|---|
| **Super Key** | Any set of attributes that **uniquely identifies** a row (may contain extra attributes) | `{student_id}`, `{student_id, name}` |
| **Candidate Key** | A **minimal** super key (no unnecessary attribute) | `student_id`, `email` |
| **Primary Key** | The candidate key chosen to identify rows; **unique and NOT NULL**; only one per table | `student_id` |
| **Alternate Key** | Candidate keys that are not chosen as primary key | `email` |
| **Foreign Key** | An attribute that refers to the primary key of **another table**; links tables | `Enrollment.student_id` → `Student.student_id` |
| **Composite Key** | Primary key made of two or more attributes | `(student_id, course_id)` |

> Relationship: **Super keys ⊃ Candidate keys ⊃ Primary key**.

### Integrity Constraints
Rules that keep the data **accurate and consistent**.
| Constraint | Meaning |
|---|---|
| **Domain constraint** | Value must be of the correct data type/range |
| **Entity integrity** | Primary key cannot be NULL and must be unique |
| **Referential integrity** | A foreign key value must match an existing primary key value in the parent table (or be NULL) |
| **Key constraint** | Key values must be unique |
| `NOT NULL` | Column cannot be empty |
| `UNIQUE` | All values in the column must be different |
| `CHECK` | Value must satisfy a condition (e.g., `age >= 17`) |
| `DEFAULT` | Value used when none is given |

---

# Unit II: Advanced RDBMS Concepts

> **Sample tables used in the SQL examples (Units II):**
>
> **Student**: `(1, Asha, Mumbai, 19)`, `(2, Ravi, Pune, 20)`, `(3, Neha, Delhi, 19)`, `(4, Karan, Pune, 21)`
> **Course**: `(101, Python, 4)`, `(102, DBMS, 4)`, `(103, Maths, 3)`, `(104, Statistics, 3)`
> **Enrollment**: `(1, 1, 101, A)`, `(2, 1, 102, B)`, `(3, 2, 101, B)`, `(4, 3, 103, A)`  *(enroll_id, student_id, course_id, grade)*

## 2.1 SQL Fundamentals

**SQL (Structured Query Language)** is the standard language to create, manage and query relational databases.

| Category | Full form | Commands |
|---|---|---|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP` |
| **DML** | Data Manipulation Language | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **TCL** | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

## DDL: Data Definition Language

### CREATE
```sql
CREATE DATABASE college;
USE college;                      -- MySQL  (in PostgreSQL use: \c college)

CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name       VARCHAR(50) NOT NULL,
    city       VARCHAR(30),
    age        INT CHECK (age >= 17)
);

CREATE TABLE Course (
    course_id   INT PRIMARY KEY,
    course_name VARCHAR(50) UNIQUE NOT NULL,
    credits     INT DEFAULT 3
);

CREATE TABLE Enrollment (
    enroll_id  INT PRIMARY KEY,
    student_id INT,
    course_id  INT,
    grade      CHAR(1),
    FOREIGN KEY (student_id) REFERENCES Student(student_id),
    FOREIGN KEY (course_id)  REFERENCES Course(course_id)
);
```

### ALTER
Used to change the structure of an existing table.
```sql
ALTER TABLE Student ADD email VARCHAR(100);            -- add a column
ALTER TABLE Student DROP COLUMN email;                 -- delete a column

-- change a column's data type
ALTER TABLE Student MODIFY name VARCHAR(80);           -- MySQL
ALTER TABLE Student ALTER COLUMN name TYPE VARCHAR(80); -- PostgreSQL

ALTER TABLE Student RENAME TO Students;                -- rename table
```

### DROP
Deletes the whole table (structure + data) or database **permanently**.
```sql
DROP TABLE Enrollment;
DROP DATABASE college;
```

## DML: Data Manipulation Language

### INSERT
```sql
INSERT INTO Student VALUES (1, 'Asha', 'Mumbai', 19);
INSERT INTO Student (student_id, name, city, age) VALUES (2, 'Ravi', 'Pune', 20);

INSERT INTO Student VALUES
    (3, 'Neha', 'Delhi', 19),
    (4, 'Karan', 'Pune', 21);                 -- multiple rows
```

### SELECT
```sql
SELECT * FROM Student;                         -- all columns
SELECT name, city FROM Student;                -- selected columns
SELECT DISTINCT city FROM Student;             -- unique values
SELECT * FROM Student WHERE city = 'Pune';
SELECT * FROM Student WHERE age BETWEEN 19 AND 20;
SELECT * FROM Student WHERE city IN ('Pune', 'Delhi');
SELECT * FROM Student WHERE name LIKE 'A%';    -- starts with A
SELECT * FROM Student WHERE city = 'Pune' AND age > 20;
SELECT * FROM Student ORDER BY age DESC;       -- sorting
```

**Aggregate functions:** `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`
```sql
SELECT COUNT(*) FROM Student;                  -- 4
SELECT AVG(age) FROM Student;                  -- 19.75
```

**GROUP BY and HAVING**
```sql
SELECT city, COUNT(*) AS total
FROM Student
GROUP BY city
HAVING COUNT(*) > 1;
-- Result: Pune | 2
```
> `WHERE` filters **rows** before grouping; `HAVING` filters **groups** after grouping.

**Order of clauses:** `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY`

### UPDATE
```sql
UPDATE Student SET city = 'Nagpur' WHERE student_id = 4;
UPDATE Student SET age = age + 1;              -- no WHERE → updates ALL rows
```

### DELETE
```sql
DELETE FROM Student WHERE student_id = 4;
DELETE FROM Student;                           -- no WHERE → deletes ALL rows (table remains)
```
> Always use `WHERE` with `UPDATE` and `DELETE`, otherwise **every row** is affected.

| DELETE | DROP |
|---|---|
| DML command | DDL command |
| Removes rows (data) | Removes the whole table (structure + data) |
| Can use `WHERE` | Cannot use `WHERE` |

## Joins
A **join** combines rows from two or more tables based on a related column.

### INNER JOIN
Returns only the rows that **match in both** tables.
```sql
SELECT s.name, c.course_name
FROM Student s
INNER JOIN Enrollment e ON s.student_id = e.student_id
INNER JOIN Course c     ON e.course_id  = c.course_id;
```
| name | course_name |
|---|---|
| Asha | Python |
| Asha | DBMS |
| Ravi | Python |
| Neha | Maths |

*(Karan is not shown as he has no enrollment.)*

### OUTER JOINS

**LEFT JOIN (LEFT OUTER JOIN)**: all rows from the **left** table + matching rows from the right (NULL if no match).
```sql
SELECT s.name, e.course_id
FROM Student s
LEFT JOIN Enrollment e ON s.student_id = e.student_id;
```
| name | course_id |
|---|---|
| Asha | 101 |
| Asha | 102 |
| Ravi | 101 |
| Neha | 103 |
| Karan | NULL |

**RIGHT JOIN (RIGHT OUTER JOIN)**: all rows from the **right** table + matching rows from the left (NULL if no match).
```sql
SELECT e.student_id, c.course_name
FROM Enrollment e
RIGHT JOIN Course c ON e.course_id = c.course_id;
```
| student_id | course_name |
|---|---|
| 1 | Python |
| 2 | Python |
| 1 | DBMS |
| 3 | Maths |
| NULL | Statistics |

**FULL OUTER JOIN**: all rows from **both** tables; NULL where there is no match.
```sql
SELECT s.name, e.course_id
FROM Student s
FULL OUTER JOIN Enrollment e ON s.student_id = e.student_id;   -- PostgreSQL
```
> **MySQL does not support `FULL OUTER JOIN`.** Use `LEFT JOIN ... UNION ... RIGHT JOIN` instead.

### CROSS JOIN
Returns the **Cartesian product**: every row of the first table combined with every row of the second. No `ON` condition.
```sql
SELECT s.name, c.course_name
FROM Student s
CROSS JOIN Course c;          -- 4 students × 4 courses = 16 rows
```

| Join | Returns |
|---|---|
| INNER | Only matching rows |
| LEFT | All left rows + matching right |
| RIGHT | All right rows + matching left |
| FULL | All rows from both tables |
| CROSS | Every combination (m × n rows) |

---

## 2.2 Advanced SQL and Transactions

### Subqueries
A **subquery (nested query)** is a query inside another query, written in parentheses.

**Single-row subquery** (returns one value)
```sql
SELECT name FROM Student
WHERE age > (SELECT AVG(age) FROM Student);
-- Ravi, Karan   (average age = 19.75)
```

**Multi-row subquery** (`IN`, `ANY`, `ALL`, `EXISTS`)
```sql
SELECT name FROM Student
WHERE student_id IN (SELECT student_id FROM Enrollment);
-- Asha, Ravi, Neha

SELECT name FROM Student s
WHERE EXISTS (SELECT 1 FROM Enrollment e WHERE e.student_id = s.student_id);
```

**Correlated subquery**: the inner query depends on the outer query and runs once per outer row.
```sql
SELECT name FROM Student s
WHERE (SELECT COUNT(*) FROM Enrollment e
       WHERE e.student_id = s.student_id) >= 2;
-- Asha
```

**Subquery in FROM clause** (derived table)
```sql
SELECT AVG(age) FROM (SELECT age FROM Student WHERE city = 'Pune') AS p;   -- 20.5
```

### Views
A **view** is a **virtual table** based on a `SELECT` query. It stores the query, not the data.
```sql
CREATE VIEW pune_students AS
SELECT student_id, name FROM Student WHERE city = 'Pune';

SELECT * FROM pune_students;      -- use it like a table
DROP VIEW pune_students;
```
**Advantages:** simplifies complex queries, improves **security** (hides columns/rows), provides logical data independence.

### Indexes
An **index** is a data structure (usually a **B-Tree**) that makes searching **faster**, like the index of a book.
```sql
CREATE INDEX idx_student_city ON Student(city);
CREATE UNIQUE INDEX idx_email ON Student(email);       -- no duplicate values
CREATE INDEX idx_multi ON Student(city, age);          -- composite index

DROP INDEX idx_student_city ON Student;                -- MySQL
DROP INDEX idx_student_city;                           -- PostgreSQL
```
| Advantages | Disadvantages |
|---|---|
| Faster `SELECT`, `WHERE`, `JOIN`, `ORDER BY` | Uses extra storage |
| | Slows down `INSERT`, `UPDATE`, `DELETE` (index must be updated) |

> Primary key and unique columns get an index automatically.

### Transactions
A **transaction** is a group of SQL operations treated as **one single unit of work**: either **all succeed or none**.

**Example:** transferring ₹1000 from account A to account B involves two updates (debit A, credit B). Both must happen, or neither.

**TCL commands**
| Command | Purpose |
|---|---|
| `START TRANSACTION` / `BEGIN` | Starts a transaction |
| `COMMIT` | **Permanently saves** all changes of the transaction |
| `ROLLBACK` | **Undoes** all changes since the transaction began (or since a savepoint) |
| `SAVEPOINT name` | Sets a point inside a transaction to which you can roll back later |
| `ROLLBACK TO SAVEPOINT name` | Undoes changes only after that savepoint |
| `RELEASE SAVEPOINT name` | Removes a savepoint |

```sql
START TRANSACTION;                                  -- PostgreSQL: BEGIN;

UPDATE Account SET balance = balance - 1000 WHERE acc_no = 1;
SAVEPOINT sp1;
UPDATE Account SET balance = balance + 1000 WHERE acc_no = 2;

ROLLBACK TO SAVEPOINT sp1;      -- undoes only the second update
COMMIT;                          -- saves the first update (debit)
```
```sql
-- Full rollback
START TRANSACTION;
UPDATE Account SET balance = 0;
ROLLBACK;                        -- all changes undone
```
> By default MySQL runs in **auto-commit** mode (each statement is committed automatically). `START TRANSACTION` turns it off until `COMMIT`/`ROLLBACK`.

### ACID Properties
| Property | Meaning | Example |
|---|---|---|
| **A: Atomicity** | "All or nothing": the whole transaction completes or none of it | Debit and credit both happen, or neither |
| **C: Consistency** | Database moves from one **valid state to another**; all rules/constraints hold | Total money before = total after |
| **I: Isolation** | Concurrent transactions do not interfere with each other | Two users withdrawing at the same time don't corrupt data |
| **D: Durability** | Once committed, changes are **permanent**, even after a crash | Saved data survives a power failure |

---

## 2.3 Database Design and Optimization

### Normalization
**Normalization** is the process of organizing data into tables to **reduce redundancy** and avoid **anomalies**, by decomposing large tables into smaller related ones.

**Anomalies (problems of redundancy)**
- **Insertion anomaly**: cannot add data without other unrelated data.
- **Update anomaly**: changing one fact requires changing many rows (risk of inconsistency).
- **Deletion anomaly**: deleting a row accidentally removes other useful data.

**Functional Dependency (FD):** `X → Y` means the value of X **determines** the value of Y (e.g., `student_id → name`).
- **Partial dependency**: a non-key attribute depends on **part** of a composite key.
- **Transitive dependency**: non-key attribute depends on another non-key attribute (`A → B`, `B → C`, so `A → C`).

### First Normal Form (1NF)
**Rule:** every column holds **atomic (single) values**; no repeating groups or multi-valued columns.

*Before (not in 1NF):*
| roll_no | name | courses |
|---|---|---|
| 1 | Asha | Python, DBMS |
| 2 | Ravi | Python |

*After (1NF):*
| roll_no | name | course |
|---|---|---|
| 1 | Asha | Python |
| 1 | Asha | DBMS |
| 2 | Ravi | Python |

### Second Normal Form (2NF)
**Rule:** table is in 1NF **and** has **no partial dependency** (every non-key attribute depends on the **whole** primary key). Applies when the key is composite.

*Table:* `Enrollment(roll_no, course_id, student_name, course_name)` with key `(roll_no, course_id)`
- `roll_no → student_name` and `course_id → course_name` are **partial dependencies**.

*Decompose into (2NF):*
- `Student(roll_no, student_name)`
- `Course(course_id, course_name)`
- `Enrollment(roll_no, course_id)`

### Third Normal Form (3NF)
**Rule:** table is in 2NF **and** has **no transitive dependency**.

*Table:* `Student(roll_no, name, dept_id, dept_name)`
- `roll_no → dept_id` and `dept_id → dept_name`, so `roll_no → dept_name` is transitive.

*Decompose into (3NF):*
- `Student(roll_no, name, dept_id)`
- `Department(dept_id, dept_name)`

### Boyce-Codd Normal Form (BCNF)
**Rule:** for every functional dependency `X → Y`, **X must be a super key**. (A stricter version of 3NF.)

*Table:* `Teaching(student, subject, teacher)`; each teacher teaches only one subject.
- FDs: `(student, subject) → teacher` and `teacher → subject`.
- `teacher` is **not a super key**, but it determines `subject`. This violates BCNF.

*Decompose into (BCNF):*
- `TeacherSubject(teacher, subject)`
- `StudentTeacher(student, teacher)`

| Normal Form | Condition |
|---|---|
| 1NF | Atomic values, no repeating groups |
| 2NF | 1NF + no partial dependency |
| 3NF | 2NF + no transitive dependency |
| BCNF | Every determinant is a super key |

> **Note:** Over-normalization causes many joins and can slow queries. Sometimes data is intentionally **denormalized** for read performance.

### Concurrency Control
When many transactions run **at the same time**, problems may occur:
| Problem | Description |
|---|---|
| **Lost update** | Two transactions update the same data; one update is overwritten and lost |
| **Dirty read** | A transaction reads data written by another transaction that is **not yet committed** (and may roll back) |
| **Non-repeatable read** | Reading the same row twice in a transaction gives **different values** (another transaction changed it) |
| **Phantom read** | Running the same query twice returns **different sets of rows** (another transaction inserted/deleted rows) |

**Concurrency control techniques**
- **Lock-based protocols**
  - **Shared lock (S)**: for reading; many transactions can hold it together.
  - **Exclusive lock (X)**: for writing; only one transaction at a time.
  - **Two-Phase Locking (2PL)**: a *growing phase* (acquire locks) followed by a *shrinking phase* (release locks); guarantees serializability.
- **Timestamp-based protocols**: each transaction gets a timestamp; operations are ordered by it.
- **Optimistic concurrency control**: transactions run without locks and are validated before commit.
- **MVCC (Multi-Version Concurrency Control)**: keeps multiple versions of data so readers don't block writers (used by PostgreSQL, MySQL InnoDB).

**Deadlock:** two transactions wait for each other's locks forever. The DBMS detects it and **rolls back one** (the victim).

### Isolation Levels
Control how much one transaction is isolated from others (SQL standard).
| Isolation Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| **READ UNCOMMITTED** | Possible | Possible | Possible |
| **READ COMMITTED** | Prevented | Possible | Possible |
| **REPEATABLE READ** | Prevented | Prevented | Possible |
| **SERIALIZABLE** | Prevented | Prevented | Prevented |

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```
> Higher isolation = **more consistency** but **less concurrency/performance**. Defaults: MySQL (InnoDB) → REPEATABLE READ; PostgreSQL → READ COMMITTED.

### Query Processing and Optimization

**Steps of query processing**
```
SQL Query → Parsing & Translation → Optimization → Execution → Result
            (syntax check,           (choose best     (execute
             convert to relational    execution plan)   the plan)
             algebra)
```
1. **Parsing and translation**: checks syntax and semantics; converts SQL into relational algebra.
2. **Optimization**: the **query optimizer** generates different execution plans and picks the one with the **lowest cost** (disk I/O, CPU, memory).
3. **Execution**: the chosen plan is executed and results are returned.

**Optimization techniques**
- **Heuristic optimization**: apply **selection (WHERE) early** and **projection early** to reduce data; perform the most restrictive operations first.
- **Cost-based optimization**: estimates the cost of each plan using statistics (table size, index availability).
- Use **indexes** on columns used in `WHERE`, `JOIN`, `ORDER BY`.
- Avoid `SELECT *`; select only the required columns.
- Use joins properly instead of unnecessary subqueries.

**View the execution plan**
```sql
EXPLAIN SELECT * FROM Student WHERE city = 'Pune';
```

---

# Unit III: Introduction to NoSQL with MongoDB

## 3.1 NoSQL Basics

### Need for NoSQL
**NoSQL ("Not Only SQL")** databases store data in **non-tabular** formats. They were developed to handle the needs of modern applications:
- **Big Data**: huge **volume**, high **velocity**, wide **variety** of data (structured, semi-structured, unstructured).
- **Scalability**: easy **horizontal scaling** (adding more servers).
- **Flexible schema**: data structure can change frequently (e.g., products with different attributes).
- **High performance and availability** for real-time web and mobile apps, social media, IoT.

### Differences between RDBMS and NoSQL
| Feature | RDBMS (SQL) | NoSQL |
|---|---|---|
| Data model | Tables (rows, columns) | Document, key-value, column-family, graph |
| Schema | **Fixed**, predefined | **Flexible / schema-less** |
| Query language | SQL | Varies (MQL, CQL, Cypher, commands) |
| Scaling | Mostly **vertical** (bigger server) | **Horizontal** (more servers) |
| Relationships | Joins and foreign keys | Embedding / references, or graph links |
| Transactions | Strong **ACID** | Mostly **BASE** (some now support ACID) |
| Best for | Structured data, complex queries, strict consistency | Big data, rapidly changing data, high scale |
| Examples | MySQL, PostgreSQL, Oracle | MongoDB, Cassandra, Redis, Neo4j |

### CAP Theorem
A **distributed database** can guarantee **only two of the following three** properties at the same time:
| Property | Meaning |
|---|---|
| **C: Consistency** | Every read receives the **latest** write (all nodes show the same data) |
| **A: Availability** | Every request gets a **response** (even if not the latest data) |
| **P: Partition Tolerance** | The system keeps working even if **network communication between nodes fails** |

Because network partitions can't be avoided in distributed systems, the real choice is between **C and A** during a partition:
- **CP** systems: prefer consistency (e.g., MongoDB in its default configuration, HBase).
- **AP** systems: prefer availability (e.g., Cassandra, CouchDB).
- **CA** systems: only possible on a single node, such as a traditional RDBMS.

### BASE Properties
NoSQL's alternative to ACID, favouring availability and scalability:
| Property | Meaning |
|---|---|
| **B: Basically Available** | The system is available most of the time, even with partial failures |
| **S: Soft state** | The state of data may change over time, even without new input (due to replication) |
| **E: Eventual consistency** | If no new updates are made, all replicas **will eventually** become consistent |

| ACID | BASE |
|---|---|
| Strong consistency | Eventual consistency |
| Pessimistic, rigid | Optimistic, flexible |
| Used in RDBMS | Used in many NoSQL systems |

### Schema-less Design
- No fixed structure is required **before** inserting data.
- Documents in the same collection can have **different fields**.
- New fields can be added any time **without altering** the whole table/schema.
- Good for **agile development** and rapidly evolving data.
```js
{ name: "Laptop", price: 55000, ram: "16GB" }
{ name: "T-Shirt", price: 499, size: "M", color: "Blue" }   // different fields, same collection
```

---

## 3.2 Types of NoSQL Databases

| Type | Data model | Example DB | Best for |
|---|---|---|---|
| **Document-oriented** | JSON-like documents | **MongoDB** | Catalogs, CMS, user profiles |
| **Column-oriented (Column-family)** | Rows with dynamic columns grouped in column families | **Cassandra** | Time-series, big data, high write loads |
| **Key-value store** | Simple key → value pairs | **Redis** | Caching, sessions, real-time counters |
| **Graph database** | Nodes + relationships (edges) | **Neo4j** | Social networks, recommendations, fraud detection |

### 1. Document-Oriented (MongoDB)
Stores data as **documents** (JSON/BSON) grouped in **collections**.
```js
{ _id: 1, name: "Asha", age: 19, courses: ["Python", "DBMS"] }
```

### 2. Column-Oriented (Cassandra)
Data is stored in **tables with rows and columns**, but organized by **partitions** across many nodes; optimized for very high write throughput and horizontal scalability (see Unit IV).

### 3. Key-Value Stores (Redis)
The simplest NoSQL model: a **unique key** maps to a **value**. Extremely fast (stored in **memory**).

**Redis SET / GET example**
```
SET name "Asha"          → OK
GET name                 → "Asha"

SET session:101 "active"
EXPIRE session:101 60    → key auto-deletes after 60 seconds
TTL session:101          → remaining seconds
DEL name                 → deletes the key
```

### 4. Graph Databases (Neo4j)
Data is stored as **nodes** (entities), **relationships** (edges) and **properties**. Uses the **Cypher** query language.

**Neo4j CREATE and MATCH example**
```cypher
// Create two users and a relationship
CREATE (a:User {name: "Asha"})-[:FRIENDS_WITH]->(b:User {name: "Ravi"})

// MATCH: find all users
MATCH (u:User) RETURN u.name

// Find friends of Asha
MATCH (a:User {name: "Asha"})-[:FRIENDS_WITH]->(f:User)
RETURN f.name
```

---

## 3.3 MongoDB Basics

### Introduction to MongoDB
**MongoDB** is a popular **open-source, document-oriented NoSQL database**. It stores data in flexible, JSON-like documents, supports high performance, high availability and horizontal scaling.

### Collections and Documents
| SQL Term | MongoDB Term |
|---|---|
| Database | Database |
| Table | **Collection** |
| Row / Record | **Document** |
| Column | **Field** |
| Primary key | `_id` (automatically added, unique) |
| Join | Embedding / `$lookup` |

- **Document**: a set of **field : value** pairs (like a JSON object); can contain arrays and nested documents.
- **Collection**: a group of documents (no fixed schema).
```js
{
  _id: ObjectId("..."),
  name: "Asha",
  age: 19,
  address: { city: "Mumbai", pin: 400001 },    // embedded document
  courses: ["Python", "DBMS"]                   // array
}
```

### BSON Format
**BSON = Binary JSON.** MongoDB stores documents internally in BSON.
- **Binary** format, so it is **faster** to scan and parse than text JSON.
- Supports **more data types** than JSON: `Date`, `ObjectId`, `Int32`, `Int64`, `Decimal128`, `Binary`, etc.
- Documents can be up to **16 MB** each.

### CRUD Operations
Shell commands (`mongosh`):
```js
use college                      // switch to / create a database
show dbs                         // list databases
show collections                 // list collections
```

**Create: Insert**
```js
db.students.insertOne({ name: "Asha", age: 19, city: "Mumbai" })

db.students.insertMany([
  { name: "Ravi",  age: 20, city: "Pune" },
  { name: "Neha",  age: 19, city: "Delhi" }
])
```

**Read: Find**
```js
db.students.find()                                  // all documents
db.students.find({ city: "Pune" })                  // with condition
db.students.find({ age: { $gt: 19 } })              // age > 19
db.students.find({}, { name: 1, city: 1, _id: 0 })  // projection (select fields)
db.students.findOne({ name: "Asha" })               // first match
db.students.find().sort({ age: -1 }).limit(2)       // sort descending, first 2
```

**Update**
```js
db.students.updateOne({ name: "Asha" }, { $set: { age: 20 } })
db.students.updateMany({ city: "Pune" }, { $inc: { age: 1 } })
```

**Delete**
```js
db.students.deleteOne({ name: "Neha" })
db.students.deleteMany({ age: { $lt: 18 } })
```

**Common operators**
| Type | Operators |
|---|---|
| Comparison | `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin` |
| Logical | `$and`, `$or`, `$not`, `$nor` |
| Update | `$set`, `$unset`, `$inc`, `$push`, `$pull` |

### Comparison: MongoDB vs Cassandra vs Redis vs Neo4j
| Feature | MongoDB | Cassandra | Redis | Neo4j |
|---|---|---|---|---|
| **Type** | Document | Column-family | Key-value | Graph |
| **Data model** | JSON/BSON documents | Tables with partition & clustering keys | Key → value (strings, lists, sets, hashes) | Nodes + relationships |
| **Query language** | MQL (`find`, `aggregate`) | CQL (SQL-like) | Commands (`SET`, `GET`) | Cypher (`MATCH`) |
| **Storage** | Disk (memory-cached) | Disk | **In-memory** (optional persistence) | Disk |
| **Scalability** | Horizontal (sharding) | Excellent horizontal, masterless | Replication/clustering | Mainly vertical; clustering in enterprise edition |
| **Strength** | Flexible schema, rich queries | Huge write throughput, high availability | Very fast reads/writes | Relationship/traversal queries |
| **Typical use** | Product catalogs, CMS | IoT, logging, time-series | Caching, sessions | Social networks, recommendations |

---

# Unit IV: Advanced MongoDB and Fundamentals of Cassandra

## 4.1 Schema Design and Indexing

### Schema-less Design Principles
Although MongoDB is flexible, good design still matters:
1. **Design for your queries**: model data based on **how the application reads and writes it**.
2. **Data that is accessed together should be stored together.**
3. Avoid **unbounded growing arrays** and extremely large documents (16 MB limit).
4. Use **consistent field names and types** across documents in a collection.
5. Balance between **read performance** and **data duplication**.

### Embedding vs Referencing

**Embedding (denormalized)**: related data stored **inside** one document.
```js
{
  _id: 1,
  name: "Asha",
  address: { city: "Mumbai", pin: 400001 },
  orders: [ { item: "Book", qty: 2 }, { item: "Pen", qty: 5 } ]
}
```

**Referencing (normalized)**: store the `_id` of another document, like a foreign key.
```js
// customers
{ _id: 1, name: "Asha" }
// orders
{ _id: 101, customer_id: 1, item: "Book", qty: 2 }
```

| Embedding | Referencing |
|---|---|
| **One query** gets everything (fast reads) | Needs **multiple queries / `$lookup`** |
| Best for **one-to-one** and **one-to-few** | Best for **one-to-many (large)** and **many-to-many** |
| Data duplication possible | No duplication; easy to update in one place |
| Atomic update of a single document | Document size stays small |
| Risk of very large documents | Slower reads (joins) |

### Indexing Strategies in MongoDB
Indexes make queries faster by avoiding a full **collection scan**. MongoDB uses **B-Tree** indexes; `_id` is always indexed.
```js
db.students.createIndex({ name: 1 })                 // single-field (1 = ascending, -1 = descending)
db.students.createIndex({ city: 1, age: -1 })        // compound index
db.students.createIndex({ email: 1 }, { unique: true })      // unique index
db.articles.createIndex({ content: "text" })         // text index (text search)
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })  // TTL index

db.students.getIndexes()                             // list indexes
db.students.dropIndex({ name: 1 })                   // remove an index
db.students.find({ name: "Asha" }).explain("executionStats")   // see if index is used
```
| Index type | Use |
|---|---|
| Single field | Queries on one field |
| Compound | Queries on multiple fields (order of fields matters) |
| Multikey | Automatically created on **array** fields |
| Text | Full-text search |
| Unique | Prevent duplicate values |
| TTL | Auto-delete documents after a time |

**Strategy tips:** index fields used in `find`, `sort` and `$match`; avoid too many indexes (they slow writes and use memory); use `explain()` to check performance.

### Aggregation Framework Basics
Used to **process and analyze** data (like `GROUP BY` in SQL). It passes documents through a **pipeline of stages**; the output of one stage is the input to the next.
```js
db.products.aggregate([
  { $match: { stock: { $gt: 0 } } },                       // filter (WHERE)
  { $group: { _id: "$category",                              // group (GROUP BY)
              avgPrice: { $avg: "$price" },
              total: { $sum: 1 } } },
  { $sort: { avgPrice: -1 } }                               // sort (ORDER BY)
])
```
| Stage | Purpose | SQL equivalent |
|---|---|---|
| `$match` | Filter documents | `WHERE` |
| `$group` | Group and calculate | `GROUP BY` + aggregates |
| `$project` | Select/reshape fields | `SELECT` columns |
| `$sort` | Sort | `ORDER BY` |
| `$limit` / `$skip` | Limit / skip documents | `LIMIT` / `OFFSET` |

**Accumulators:** `$sum`, `$avg`, `$min`, `$max`, `$count`

### Note on Cassandra's Column-Family Design
- Cassandra uses **query-driven design**: first decide the **queries**, then design the tables (the opposite of RDBMS).
- **One table per query pattern**; **denormalization and data duplication are normal**.
- **No joins** and no foreign keys.
- Data in a **column family (table)** is stored by **partition key**; rows inside a partition are sorted by **clustering columns**.
- Good design = data for one query comes from **a single partition**.

---

## 4.2 Advanced MongoDB Concepts

### Replication
**Replication** keeps copies of data on **multiple servers** to provide **high availability** and **data redundancy**.
- A group of MongoDB servers holding the same data is called a **Replica Set**.
- **Primary**: the one node that receives **all writes** (and reads by default).
- **Secondaries**: copy data from the primary by replaying its **oplog** (operations log); can serve reads if configured.
- **Automatic failover**: if the primary fails, the remaining nodes hold an **election** and a secondary becomes the new primary.
- A replica set should have an **odd number of voting members** (typically 3) so that a majority can be reached; an **arbiter** can be added for voting only (no data).
```
          Writes
            ↓
       [ PRIMARY ] ──replicates──► [ SECONDARY 1 ]
            │                      [ SECONDARY 2 ]
     (fails) ✗  → election → a secondary becomes PRIMARY
```
```js
rs.initiate()                      // start a replica set
rs.add("host2:27017")              // add a member
rs.status()                        // view the state of members
```

### Sharding
**Sharding** distributes data **across multiple machines (horizontal scaling)** to handle very large datasets and high throughput.
| Component | Role |
|---|---|
| **Shard** | A server/replica set holding a **part** of the data |
| **mongos** | Query **router**: sends client requests to the correct shard(s) |
| **Config servers** | Store **metadata** and cluster configuration |
| **Shard key** | The field used to **decide how data is split** across shards |

- **Ranged sharding**: data split by ranges of the shard key values.
- **Hashed sharding**: shard key is hashed, giving an **even distribution** of data.
- A good shard key has **high cardinality**, even distribution and matches the query pattern.
```js
sh.enableSharding("shop")
sh.shardCollection("shop.orders", { customer_id: "hashed" })
```
| Replication | Sharding |
|---|---|
| **Copies** the same data to many servers | **Splits** different data across servers |
| Gives **high availability / redundancy** | Gives **scalability** (storage + throughput) |

### Aggregation Pipelines in Detail
More stages for complex analysis:
| Stage | Purpose |
|---|---|
| `$lookup` | **Left outer join** with another collection |
| `$unwind` | Deconstructs an **array** field into separate documents |
| `$addFields` / `$set` | Adds new computed fields |
| `$count` | Counts documents |
| `$facet` | Runs multiple pipelines on the same input |

```js
// Total amount spent by each customer (join orders with customers)
db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $lookup: {
      from: "customers",
      localField: "customer_id",
      foreignField: "_id",
      as: "customer" } },
  { $unwind: "$customer" },
  { $group: { _id: "$customer.name", totalSpent: { $sum: "$amount" } } },
  { $sort: { totalSpent: -1 } },
  { $limit: 5 }
])
```

### Transactions in MongoDB
- Operations on a **single document** are always **atomic**.
- Since **MongoDB 4.0**, **multi-document ACID transactions** are supported on replica sets (and on sharded clusters from **4.2**).
- Use them only where needed; they have a performance cost, and good schema design (embedding) reduces the need for them.
```js
const session = db.getMongo().startSession()
session.startTransaction()
const accounts = session.getDatabase("bank").accounts
try {
  accounts.updateOne({ _id: 1 }, { $inc: { balance: -500 } })
  accounts.updateOne({ _id: 2 }, { $inc: { balance:  500 } })
  session.commitTransaction()        // save both changes
} catch (e) {
  session.abortTransaction()         // undo both changes
}
session.endSession()
```

### Security Features
| Feature | Description |
|---|---|
| **Authentication** | Verifies **who** the user is: username/password (**SCRAM**, the default), x.509 certificates, LDAP, Kerberos |
| **Authorization** | Controls **what** the user can do: **Role-Based Access Control (RBAC)** with built-in roles such as `read`, `readWrite`, `dbAdmin`, `userAdmin`, `root` |
| **Encryption** | **TLS/SSL** for data in transit; encryption at rest |
| **Auditing** | Tracks who did what (Enterprise feature) |
| **Network security** | IP whitelisting / bind IP, firewalls |

```js
// Create a user with the readWrite role on the "shop" database
db.createUser({
  user: "appUser",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "shop" } ]
})
```
> Access control is turned on by starting MongoDB with authorization enabled (`--auth` or `security.authorization: enabled`).

### Brief Mention: Redis Caching
- Redis is often placed **in front of a main database** as a **cache** to serve frequent reads very quickly from memory.
- **Cache-aside pattern:** check Redis first → if found (*cache hit*), return it; if not (*cache miss*), read from the database, store in Redis with an **expiry**, and return.
```
SET product:101 "{...json...}"
EXPIRE product:101 300        → auto-deleted after 5 minutes
```

### Brief Mention: Neo4j Graph Traversal
**Traversal** means walking through nodes by following relationships. Neo4j does this very efficiently (no expensive joins).
```cypher
// Friends of friends (2 hops)
MATCH (a:User {name: "Asha"})-[:FRIENDS_WITH]->()-[:FRIENDS_WITH]->(fof:User)
RETURN DISTINCT fof.name

// Variable-length path: 1 to 3 hops
MATCH (a:User {name: "Asha"})-[:FRIENDS_WITH*1..3]->(x:User)
RETURN x.name

// Mutual friends of Asha and Ravi
MATCH (a:User {name: "Asha"})-[:FRIENDS_WITH]-(m:User)-[:FRIENDS_WITH]-(b:User {name: "Ravi"})
RETURN m.name
```

---

## 4.3 Cassandra Basics

### Introduction to Cassandra
**Apache Cassandra** is an open-source, **distributed, wide-column (column-family) NoSQL database** designed to handle **huge amounts of data across many servers** with **no single point of failure**.

**Key features**
- **Masterless (peer-to-peer) architecture**: every node is equal; no primary/secondary.
- **Linear horizontal scalability**: add nodes to increase capacity.
- **High availability**: data is replicated across nodes and data centers.
- **Very fast writes**.
- **Tunable consistency**: choose consistency level per query (e.g., `ONE`, `QUORUM`, `ALL`).
- Follows the **AP** side of the CAP theorem by default (**eventual consistency**).
- Uses **CQL (Cassandra Query Language)**, which looks like SQL.

### Use Cases in Big Data
- **IoT and sensor data**, time-series data
- **Messaging, activity feeds and logs** (e.g., Instagram, Netflix, Uber use Cassandra)
- **Recommendation and personalization** engines
- **E-commerce order and inventory** systems
- Applications that need **high write throughput and 24×7 availability**

### Keyspace, Tables, Partitions and Clustering Columns
| Concept | Meaning | RDBMS analogy |
|---|---|---|
| **Keyspace** | Top-level container; defines **replication** settings | Database |
| **Table (column family)** | Stores rows | Table |
| **Partition key** | Decides **which node** stores the data; rows with the same partition key are stored together | n/a |
| **Clustering column(s)** | Decide the **sort order of rows inside a partition** | n/a |
| **Primary key** | Partition key + clustering columns | Primary key |

```
PRIMARY KEY ( (partition_key), clustering_col1, clustering_col2 )
```

### CQL: Creating a Keyspace and Table
```sql
CREATE KEYSPACE shop
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 3};

USE shop;

CREATE TABLE orders_by_customer (
    customer_id int,
    order_date  date,
    order_id    uuid,
    amount      decimal,
    status      text,
    PRIMARY KEY ((customer_id), order_date, order_id)
) WITH CLUSTERING ORDER BY (order_date DESC, order_id ASC);
```
- `customer_id` = **partition key** (all orders of one customer are stored together).
- `order_date`, `order_id` = **clustering columns** (rows sorted by date, newest first).
- `replication_factor: 3` = three copies of each row. (`NetworkTopologyStrategy` is used in production with multiple data centers.)

### CRUD Operations in Cassandra (CQL)
**Create: Insert**
```sql
INSERT INTO orders_by_customer (customer_id, order_date, order_id, amount, status)
VALUES (1, '2025-01-10', uuid(), 1500.50, 'placed');
```

**Read: Select**
```sql
SELECT * FROM orders_by_customer WHERE customer_id = 1;

SELECT order_date, amount FROM orders_by_customer
WHERE customer_id = 1 AND order_date >= '2025-01-01';
```
> Queries should include the **partition key** in `WHERE`. Filtering on other columns needs an index or `ALLOW FILTERING`, which is slow and not recommended.

**Update**
```sql
UPDATE orders_by_customer SET status = 'shipped'
WHERE customer_id = 1 AND order_date = '2025-01-10' AND order_id = <order_id>;
```
> `UPDATE` needs the **full primary key** in `WHERE`.

**Delete**
```sql
DELETE FROM orders_by_customer
WHERE customer_id = 1 AND order_date = '2025-01-10' AND order_id = <order_id>;

DELETE status FROM orders_by_customer
WHERE customer_id = 1 AND order_date = '2025-01-10' AND order_id = <order_id>;   -- delete one column
```
> Insert and update in Cassandra are both **upserts** (insert replaces/creates; update creates a row if it doesn't exist).

### Comparison of Cassandra with MongoDB, Redis and Neo4j
| Feature | Cassandra | MongoDB | Redis | Neo4j |
|---|---|---|---|---|
| **Model** | Wide-column | Document | Key-value | Graph |
| **Language** | CQL | MQL | Commands | Cypher |
| **Architecture** | **Masterless** (peer-to-peer) | Primary–secondary replica sets | Primary–replica / cluster | Causal cluster (Enterprise) |
| **CAP** | AP (tunable) | CP (default) | Typically CP/AP depending on setup | CA (single instance) / CP in cluster |
| **Writes** | Extremely fast, high volume | Fast | Fastest (in-memory) | Moderate |
| **Joins** | **No** | Limited (`$lookup`) | No | **Relationships are first-class** (fast traversal) |
| **Schema** | Defined tables (flexible columns) | Schema-less | Schema-less | Schema-optional |
| **Best for** | Massive write-heavy, always-on systems | General-purpose, flexible app data | Caching, sessions, real-time | Connected data, recommendations |
