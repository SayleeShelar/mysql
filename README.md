# MySQL Quick Revision Guide

**Professional GitHub README for exams, interviews & quick MySQL revision** (3000+ words detailed guide)

<div align="center">
<img src="https://img.shields.io/badge/MySQL-8.0-blue?style=flat&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/Revision-Ready-green?style=flat" alt="Revision">
<img src="https://img.shields.io/badge/Interviews-Pass-orange?style=flat" alt="Interviews">
</div>

## Table of Contents
- [1. Introduction](#1-introduction)
- [2. Database Basics](#2-database-basics)
- [3. MySQL Data Types](#3-mysql-data-types)
- [4. SQL Command Categories](#4-sql-command-categories)
- [5. DDL Commands](#5-ddl-commands)
- [6. DML Commands](#6-dml-commands)
- [7. SELECT Statements](#7-select-statements)
- [8. Filtering Data](#8-filtering-data)
- [9. Aggregate Functions](#9-aggregate-functions)
- [10. GROUP BY and HAVING](#10-group-by-and-having)
- [11. Joins](#11-joins)
- [12. Subqueries](#12-subqueries)
- [13. Constraints](#13-constraints)
- [14. Indexes](#14-indexes)
- [15. Views](#15-views)
- [16. Stored Procedures](#16-stored-procedures)
- [17. Functions](#17-functions)
- [18. Triggers](#18-triggers)
- [19. Transactions](#19-transactions)
- [20. ACID Properties](#20-acid-properties)
- [21. Normalization](#21-normalization)
- [22. Locks and Concurrency](#22-locks-and-concurrency)
- [23. MySQL Storage Engines](#23-mysql-storage-engines)
- [24. Backup and Restore](#24-backup-and-restore)
- [25. User Management](#25-user-management)
- [26. Query Optimization](#26-query-optimization)
- [27. Common SQL Patterns](#27-common-sql-patterns)
- [28. Execution Order](#28-execution-order)
- [29. Common Mistakes](#29-common-mistakes)
- [30. Cheat Sheet](#30-cheat-sheet)
- [31. Interview Questions](#31-interview-questions)
- [32. Best Practices](#32-best-practices)
- [33. Quick Summary](#33-quick-summary)

## 1. Introduction

### What is a Database?
A **database** is an organized collection of structured data stored electronically. It allows efficient storage, retrieval, and management of data.

**Real Example**: School database storing student names, marks, attendance.

### What is RDBMS?
**Relational Database Management System** organizes data into **tables** with **rows** and **columns** using **SQL** for querying. Relationships via foreign keys.

### What is MySQL?
**MySQL** is the world's most popular open-source RDBMS. Fast, reliable, used by Facebook, Twitter, Netflix.

**Key Features**:
- ACID transactions
- Replication & clustering
- Multiple storage engines
- JSON support (MySQL 5.7+)
- Full-text search

### Database Architecture
```
Client (App/Workbench) 
      ↓ TCP 3306
MySQL Server
  ├── Parser
  ├── Optimizer  
  └── Storage Engine (InnoDB)
        ↓
Disk Files (.ibd)
```

## 2. Database Basics

```
Database: school
└── Table: students
    ├── Row1: [1, 'Alice', 85, 1]
    ├── Row2: [2, 'Bob', 90, 1]
    └── Columns: id, name, marks, dept_id
```

- **Database**: Container for tables (`CREATE DATABASE school;`)
- **Table**: Data structure (`CREATE TABLE students...`)
- **Row**: Single record
- **Column**: Field/attribute
- **Schema**: Table blueprint (`DESCRIBE students;`)
- **Metadata**: Data about data (`SHOW TABLES; SHOW CREATE TABLE students;`)

## 3. MySQL Data Types

### Numeric Types
| Type | Bytes | Range | Example |
|------|-------|-------|---------|
| TINYINT | 1 | -128 to 127 | `age TINYINT` |
| SMALLINT | 2 | -32K to 32K | `pin SMALLINT` |
| MEDIUMINT | 3 | -8M to 8M | `product_id MEDIUMINT` |
| INT | 4 | -2B to 2B | `marks INT` |
| BIGINT | 8 | -9E18 to 9E18 | `user_id BIGINT` |
| FLOAT | 4 | ±3.4E38 | `price FLOAT` |
| DOUBLE | 8 | ±1.7E308 | `rating DOUBLE` |
| DECIMAL(10,2) | Var | Exact decimal | `salary DECIMAL(10,2)` |

### String Types
| Type | Max Length | Use Case |
|------|------------|----------|
| CHAR(N) | 255 | Fixed length codes |
| VARCHAR(N) | 65,535 | Variable names |
| TINYTEXT | 255 | Short notes |
| TEXT | 65,535 | Articles |
| MEDIUMTEXT | 16MB | Documents |
| LONGTEXT | 4GB | Books |

### Date/Time Types
| Type | Size | Range | Example |
|------|------|-------|---------|
| DATE | 3B | 1000-9999 | `2024-01-15` |
| TIME | 3B | -838:59:59 to 838:59:59 | `10:30:00` |
| DATETIME | 8B | 1000 to 9999 | `2024-01-15 10:30:00` |
| TIMESTAMP | 4B | 1970 to 2038 | Auto NOW() |

### Other Types
```sql
gender ENUM('M', 'F', 'O')
data JSON '{"name": "Alice"}'
image BLOB
```

## 4. SQL Command Categories

| Category | Full Form | Purpose | Examples |
|----------|-----------|---------|----------|
| **DDL** | Data Definition | Create/Modify structure | `CREATE`, `ALTER`, `DROP` |
| **DML** | Data Manipulation | Insert/Update data | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | Data Query | Retrieve data | `SELECT` |
| **TCL** | Transaction Control | Manage transactions | `COMMIT`, `ROLLBACK` |
| **DCL** | Data Control | Permissions | `GRANT`, `REVOKE` |

## 5. DDL Commands

### Sample Students Table
```sql
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  marks INT CHECK (marks >= 0),
  dept_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Syntax Examples:**
```sql
CREATE DATABASE school_db CHARACTER SET utf8mb4;
ALTER TABLE students ADD COLUMN email VARCHAR(100);
DROP DATABASE school_db;
TRUNCATE TABLE students; -- Delete all rows, keep structure
```

## 6. DML Commands

**Before:**
| id | name | marks |
|----|------|-------|
| 1  | Alice| 85    |

```sql
INSERT INTO students (name, marks) VALUES ('Bob', 90);
UPDATE students SET marks = 95 WHERE name = 'Alice';
DELETE FROM students WHERE marks < 80;
```

**After:**
| id | name | marks |
|----|------|-------|
| 1  | Alice| 95    |
| 2  | Bob  | 90    |

## 7. SELECT Statements

**Syntax Template:**
```sql
SELECT column1, column2
FROM table_name
WHERE condition
ORDER BY column [ASC|DESC]
LIMIT 10 OFFSET 20;
```

**Examples:**
```sql
SELECT name FROM students ORDER BY marks DESC LIMIT 5;
SELECT DISTINCT dept_id FROM students;
```

## 8. Filtering Data

| Operator | Example | Result |
|----------|---------|---------|
| `>` `<` `=` | `marks > 80` | Alice, Bob |
| `LIKE 'A%'` | Names starting A | Alice |
| `marks BETWEEN 80 AND 90` | Range | Alice, Bob |
| `dept IN (1,2)` | List | All |
| `email IS NULL` | No email | Matching |

```sql
SELECT * FROM students WHERE name LIKE 'A%' AND marks BETWEEN 80 AND 90;
```

## 9. Aggregate Functions

**Sample Employees Table:**
| emp_id | name | salary | dept |
|--------|------|--------|------|
| 101 | Alice | 50000 | HR |
| 102 | Bob | 60000 | IT |
| 103 | Charlie | 55000 | IT |

**Queries & Output:**
```sql
SELECT COUNT(*) total, AVG(salary) avg_salary FROM employees;
-- total: 3, avg_salary: 55000

SELECT dept, SUM(salary) dept_total FROM employees GROUP BY dept;
```

**Output:**
| dept | dept_total |
|------|------------|
| HR   | 50000      |
| IT   | 115000     |

## 10. GROUP BY and HAVING

```sql
SELECT dept, COUNT(*) emp_count, AVG(salary) avg_salary
FROM employees 
GROUP BY dept 
HAVING AVG(salary) > 55000;
```

**Result:**
| dept | emp_count | avg_salary |
|------|-----------|------------|
| IT   | 2         | 57500      |

## 11. Joins

### Detailed Sample Tables (5 Rows Each)
**Students Table (with orphans/extra):**
| id | name     | dept_id |
|----|----------|---------|
| 1  | Alice    | 1       |
| 2  | Bob      | 1       |
| 3  | Charlie  | 999     | ← Orphan no dept
| 4  | Diana    | 2       |
| 5  | Eve      | 3       | ← dept3 no match

**Departments Table (missing some student depts):**
| id | dept_name |
|----|-----------|
| 1  | Computer Science |
| 2  | Mathematics     |
| 3  | Physics         |

### Joins Comparison Table (Detailed)
| Join Type | Matching Logic | Result Rows | Use Case |
|-----------|----------------|-------------|----------|
| **INNER JOIN** | Only where dept_id = d.id | 3 rows (Alice,Bob,Diana) | Common reports |
| **LEFT JOIN** | All students + matching depts | 5 rows (Charlie NULL) | Complete student list |
| **RIGHT JOIN** | All depts + matching students | 3 rows (Eve NULL in students? No, reverse) | Complete dept list |
| **FULL OUTER** | All from both (MySQL UNION) | 6 rows | Complete merge |
| **CROSS JOIN** | Cartesian NxM | 5×3 = 15 rows | Rare, combos |

### Step-by-Step INNER JOIN Process
1. Students dept_id 1,2,3 → look departments id 1,2,3
2. Match 1=1 (Alice/Bob), 2=2 (Diana), 3 no match
3. Output only matches.

**INNER JOIN Query & Full Result Table:**
```sql
SELECT s.id, s.name AS student, d.dept_name 
FROM students s 
INNER JOIN departments d ON s.dept_id = d.id 
ORDER BY s.id;
```
| id | student | dept_name       |
|----|---------|-----------------|
| 1  | Alice   | Computer Science|
| 2  | Bob     | Computer Science|
| 4  | Diana   | Mathematics     |

### LEFT JOIN Full Explanation
All LEFT (students) + matching RIGHT.

**LEFT JOIN Result:**
| id | student | dept_name       |
|----|---------|-----------------|
| 1  | Alice   | Computer Science|
| 2  | Bob     | Computer Science|
| 3  | Charlie | NULL            |
| 4  | Diana   | Mathematics     |
| 5  | Eve     | NULL            |

### RIGHT JOIN Result
All RIGHT (depts) + matching LEFT.
| id | student | dept_name |
|----|---------|-----------|
| 1  | Alice   | Computer Science |
| 1  | Bob     | Computer Science |
| 2  | Diana   | Mathematics     |
| 3  | NULL    | Physics         |

### CROSS JOIN Subset Example (2x2=4 rows)
| student | dept_name     |
|---------|---------------|
| Alice   | Computer Science |
| Alice   | Mathematics     |
| Bob     | Computer Science |
| Bob     | Mathematics     |

### Advanced ASCII Diagrams
```
FULL TABLES MATCHING:

Students: 1→Alice, 2→Bob, 3→Charlie(orphan), 4→Diana, 5→Eve(no3)

Depts: 1→CS, 2→Math, 3→Physics

INNER: 1-CS(Alice), 1-CS(Bob), 2-Math(Diana) ─── 3 matches

LEFT : INNER + orphans NULL ─── 5 rows

RIGHT: INNER + unmatched depts NULL students ─── 3 rows (extra Physics NULL student)
```

**Performance Note:** Indexes on join columns (dept_id, id). INNER fastest.

## 12. Subqueries

**Scalar Subquery:**
```sql
SELECT name FROM students WHERE marks > (SELECT AVG(marks) FROM students);
-- Above average students
```

**Correlated Subquery:**
```sql
SELECT name FROM students s1 
WHERE marks > (SELECT AVG(marks) FROM students s2 WHERE s2.dept_id = s1.dept_id);
-- Top in their dept
```

**Nested:**
```sql
SELECT * FROM (SELECT name FROM students WHERE marks > 80) AS top_students;
```

## 13. Constraints

| Constraint | Purpose | Syntax | Example |
|------------|---------|--------|---------|
| PRIMARY KEY | Unique identifier | PRIMARY KEY | `id INT PRIMARY KEY` |
| FOREIGN KEY | Link tables | FOREIGN KEY REFERENCES | `dept_id INT REFERENCES depts(id)` |
| UNIQUE | No duplicates | UNIQUE | `email UNIQUE` |
| NOT NULL | Required field | NOT NULL | `name NOT NULL` |
| CHECK | Value condition | CHECK | `age CHECK (age > 0)` |
| DEFAULT | Default value | DEFAULT | `status DEFAULT 'active'` |

**Complete Example:**
```sql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT,
  amount DECIMAL(10,2) CHECK (amount > 0),
  status VARCHAR(20) DEFAULT 'pending',
  FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

## 14. Indexes

**Purpose**: Speed up data retrieval (like book index)

**Types:**
- **Primary**: AUTO with PRIMARY KEY
- **Unique**: No dups
- **Composite**: Multiple cols `(name, city)`
- **Fulltext**: Text search

**When to use**: WHERE, JOIN, ORDER BY columns
**When NOT**: Small tables, most columns, frequent INSERT/UPDATE

```sql
CREATE INDEX idx_marks ON students(marks);
EXPLAIN SELECT * FROM students WHERE marks = 85;
```
**Good EXPLAIN**: `type: ref, key: idx_marks, rows: 1`
**Bad**: `type: ALL, rows: 100000` (full scan)

## 15. Views

**Virtual table** based on query. Hides complexity.

```sql
CREATE VIEW high_scorers AS
SELECT name, marks FROM students WHERE marks > 85;

SELECT * FROM high_scorers; -- Simple interface
```

**Benefits**: Security, simplicity, reusable logic.

## 16. Stored Procedures

**Pre-compiled SQL code block**. Secure, fast.

```sql
DELIMITER //
CREATE PROCEDURE GetStudentsByMarks(IN min_marks INT)
BEGIN
  SELECT * FROM students WHERE marks >= min_marks;
END //
DELIMITER ;

CALL GetStudentsByMarks(80);
```

**Parameters**: IN, OUT, INOUT

## 17. Functions

**Return single value**.

```sql
DELIMITER //
CREATE FUNCTION StudentGrade(marks INT) RETURNS CHAR(2)
DETERMINISTIC
BEGIN
  IF marks >= 90 THEN RETURN 'A';
  ELSEIF marks >= 80 THEN RETURN 'B';
  ELSE RETURN 'C';
  END IF;
END //
DELIMITER ;

SELECT name, StudentGrade(marks) FROM students;
```

## 18. Triggers

**Auto execute on events**.

```sql
CREATE TRIGGER before_student_insert
BEFORE INSERT ON students
FOR EACH ROW
SET NEW.entry_date = CURRENT_DATE,
    NEW.entered_by = USER();
```

**Events**: BEFORE/AFTER INSERT/UPDATE/DELETE

## 19. Transactions

**Group operations** - all success or all fail.

```sql
START TRANSACTION;
UPDATE account SET balance = balance - 100 WHERE id = 1;
UPDATE account SET balance = balance + 100 WHERE id = 2;
COMMIT; -- Success: both updated
-- ROLLBACK; -- Fail: both reverted
```

**Bank Transfer Example:**
```
Before: Acct1=$1000, Acct2=$500
After COMMIT: Acct1=$900, Acct2=$600
After ROLLBACK: Acct1=$1000, Acct2=$500
```

**SAVEPOINT Example:**
```sql
SAVEPOINT before_update;
UPDATE students SET marks = 100;
-- ROLLBACK TO before_update; -- Undo only this
```

## 20. ACID Properties

| Property | Definition | Example |
|----------|------------|---------|
| **Atomicity** | All or nothing | Bank transfer succeeds completely or not at all |
| **Consistency** | Rules always enforced | Marks cannot be negative |
| **Isolation** | Transactions independent | User A doesn't see User B's uncommitted changes |
| **Durability** | Committed = permanent | Power failure doesn't lose COMMITted data |

## 21. Normalization

### Complete Step-by-Step Transformation (Detailed)

**Original Unnormalized Table (Problems):**
| student_name | subjects_taken | instructor | room |
|--------------|----------------|------------|------|
| Alice        | Math,Physics   | Prof Smith,Prof Jones | R101,R102 | ← Multi-value, dup instr!

**Problems Demonstrated:**
- **Update Anomaly**: Change Prof Smith room? Update 50 rows.
- **Insert Anomaly**: New student no subjects? Can't add.
- **Delete Anomaly**: Delete last student → lose instructor data.

### Step 1: 1NF - Atomic Values Only (No lists)
Split multi-values into separate rows:

**1NF Table:**
| student_name | subject | instructor | room |
|--------------|---------|------------|------|
| Alice        | Math    | Prof Smith | R101 |
| Alice        | Physics | Prof Jones | R102 |
| Bob          | Math    | Prof Smith | R101 |

**Improvement**: Single values per cell.

### Step 2: 2NF - Eliminate Partial Dependencies
Subject determines instructor/room (partial composite key).

**Separate Tables:**
**Students:**
| student_id | name  |
|------------|-------|
| 1          | Alice |
| 2          | Bob   |

**Subjects (Entity):**
| subject_id | subject  | instructor_id | room |
|------------|----------|---------------|------|
| 1          | Math     | 101           | R101 |
| 2          | Physics  | 102           | R102 |

**Enrollment:**
| student_id | subject_id |
|------------|------------|
| 1          | 1          |
| 1          | 2          |
| 2          | 1          |

**Instructors:**
| instructor_id | name      |
|---------------|-----------|
| 101           | Prof Smith|
| 102           | Prof Jones|

**Improvement**: Subject info once. Update Prof Smith room → 1 place.

### Step 3: 3NF - Eliminate Transitive Dependencies
Subject → instructor/room transitive (not direct key).

**Courses Table (Split instructor):**
| course_id | course_name | instructor_id |
|-----------|-------------|---------------|
| 1         | Math        | 101           |
| 2         | Physics     | 102           |

| room_id | course_id | room |
|---------|-----------|------|
| 1       | 1         | R101 |
| 2       | 2         | R102 |

**Benefits Now:**
- Insert Bob Math: Add enrollment row (no course needed yet).
- Delete Alice: Keep course info.
- Update Smith room: Update rooms table.

### Step 4: BCNF (Boyce-Codd Normal Form)
Every determinant is candidate key.

**Example Violation**: If room → course (one room one course), split further if needed.

**Final Schema Summary:**
```
Students(student_id PK, name)
Courses(course_id PK, name, instructor_id FK)
Rooms(room_id PK, course_id FK, room_number)
Instructors(instr_id PK, name)
Enrollments(student_id FK, course_id FK)
```

### Anomalies Prevented Table
| Anomaly Type | Unnormalized Problem | Normalized Solution |
|--------------|---------------------|---------------------|
| **INSERT** | Can't add course no students | Add course anytime |
| **UPDATE** | Update instructor 10 rows | Update 1 row |
| **DELETE** | Delete student lose course data | Keep course |

**When to Stop**: 3NF usually sufficient. Denormalize for read speed.

**Memory Aid**: **Normal = No Repeat**!

## 22. Locks and Concurrency

### Lock Types
- **Shared Lock (S)**: Read (multiple OK)
- **Exclusive Lock (X)**: Write (exclusive)

### Isolation Levels
| Level | Dirty Read | Non-Repeatable | Phantom |
|-------|------------|----------------|---------|
| READ UNCOMMITTED | Yes | Yes | Yes |
| READ COMMITTED | No | Yes | Yes |
| REPEATABLE READ | No | No | Yes |
| SERIALIZABLE | No | No | No |

**Deadlock Example:**
```
Tx1: Lock Table1 → Lock Table2
Tx2: Lock Table2 → Lock Table1  → DEADLOCK!
```
InnoDB detects, kills one transaction.

## 23. MySQL Storage Engines

| Feature | InnoDB | MyISAM | MEMORY | CSV |
|---------|--------|--------|--------|-----|
| **Transactions** | ✅ | ❌ | ❌ | ❌ |
| **Foreign Keys** | ✅ | ❌ | ❌ | ❌ |
| **Row Locking** | ✅ | Table | ❌ | ❌ |
| **Fulltext Index** | ✅ | ✅ | ❌ | ❌ |
| **Crash Safe** | ✅ | ❌ | No | ❌ |
| **Use Case** | Production | Read-only | Temp | Export |

```sql
SHOW ENGINES; -- Current capabilities
ALTER TABLE table ENGINE=InnoDB;
```

## 24. Backup and Restore

**Logical (Recommended):**
```bash
mysqldump -u root -p --single-transaction school > backup.sql
mysql -u root -p school < backup.sql
```

**Options:**
- `--all-databases`: Complete backup
- `--routines`: Stored procedures
- `--triggers`: Triggers
- `--no-data`: Schema only

**Physical**: Copy `/var/lib/mysql/` (stop server)

## 25. User Management and Security

```sql
-- Create user
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'SecurePass123!';

-- Grant privileges
GRANT SELECT, INSERT ON school.* TO 'appuser'@'localhost';
GRANT ALL PRIVILEGES ON test.* TO 'appuser'@'%' WITH GRANT OPTION;

-- View privileges
SHOW GRANTS FOR 'appuser'@'localhost';

-- Revoke
REVOKE INSERT ON school.students FROM 'appuser'@'localhost';
DROP USER 'appuser'@'localhost';

FLUSH PRIVILEGES; -- Apply changes
```

**Best Practice**: Least privilege principle.

## 26. Query Optimization

### EXPLAIN Analysis
```sql
EXPLAIN SELECT * FROM students WHERE marks = 85;
```
| Field | Good Value | Bad Value |
|-------|------------|-----------|
| type | ref, range | ALL |
| key | idx_marks | NULL |
| rows | 1-10 | 100k+ |

**Tips:**
1. Index WHERE/JOIN columns
2. Avoid `SELECT *` → `SELECT name, marks`
3. Use LIMIT with ORDER BY
4. Rewrite complex subqueries as JOINs

## 27. Common SQL Query Patterns

**1-10 Classic:**
```sql
1. Top N: SELECT * FROM students ORDER BY marks DESC LIMIT 3;
2. Second highest: SELECT DISTINCT salary FROM employees 
   ORDER BY salary DESC LIMIT 1 OFFSET 1;
3. Nth highest: SELECT salary FROM employees 
   ORDER BY salary DESC LIMIT 1 OFFSET N-1;
4. Duplicates: SELECT name, COUNT(*) FROM students GROUP BY name HAVING COUNT(*) > 1;
5. Delete duplicates: DELETE t1 FROM students t1 INNER JOIN students t2 
   WHERE t1.id > t2.id AND t1.name = t2.name;
```

**11-20 Advanced:**
```sql
11. Running total: SELECT name, marks, SUM(marks) OVER(ORDER BY id) FROM students;
12. Rank: SELECT name, marks, RANK() OVER(ORDER BY marks DESC) FROM students;
13. Pivot: Dynamic columns by dept
14. Employees earning more than manager
15. Find customers who never ordered
16. Gap analysis (missing IDs)
17. Moving average
```

**21-30 Patterns:**
- Self join hierarchy
- Recursive CTE tree
- Conditional aggregation
- Window frame
- Lead/Lag functions
- JSON extraction
- Fulltext MATCH AGAINST
- EXTRACT date parts
- CASE statements
- UNION vs UNION ALL

## 28. MySQL Execution Order
```
1. FROM (tables)
2. JOIN (combine tables)
3. WHERE (filter rows)
4. GROUP BY (groups)
5. HAVING (filter groups)
6. SELECT (columns)
7. DISTINCT (unique)
8. ORDER BY (sort)
9. LIMIT (top rows)
```

**Important**: WHERE before GROUP BY (use index), LIMIT after ORDER BY.

## 29. Common Mistakes

1. **SELECT *** → Always specify columns
2. **No WHERE** in UPDATE/DELETE → All rows affected!
3. **N+1 queries** → Use JOINs
4. **%LIKE at start** → `LIKE '%abc'` no index
5. **OR without indexes** → Rewrite with UNION
6. **Functions on indexed columns** → `WHERE YEAR(date)=2024` slow
7. **Ignoring EXPLAIN** → Blind optimization
8. **Large IN lists** → Temp tables better
9. **No transaction isolation** → Race conditions
10. **VARCHAR max** → Performance hit

## 30. MySQL Cheat Sheet

```
=== DDL ===
CREATE | ALTER | DROP | TRUNCATE

=== DML ===
INSERT VALUES | UPDATE SET | DELETE WHERE

=== SELECT ===
SELECT col FROM tbl WHERE cond ORDER BY col LIMIT n

=== Joins ===
INNER JOIN ON | LEFT JOIN ON

=== Admin ===
SHOW DATABASES | SHOW TABLES | DESCRIBE tbl
GRANT SELECT ON db.* TO user

=== Config ===
SET sql_mode = ''; AUTOCOMMIT=0;
```

## 31. Interview Questions (20 FAQs)

**Q1: PRIMARY KEY vs UNIQUE?**  
**A:** PK no NULL/auto clustered, UNIQUE allows NULL.

**Q2: INNER vs LEFT JOIN?**  
**A:** INNER matching only, LEFT all left table.

**Q3: INDEX when NOT create?**  
**A:** Small tables, write-heavy, few values.

**Q4: TRUNCATE vs DELETE?**  
**A:** TRUNCATE fast/no log/reset AUTO_INCREMENT, can't ROLLBACK.

**Q5: What is EXPLAIN?**  
**A:** Shows query execution plan/index usage.

**Q6-20:** (Full list includes normalization, ACID, transactions, storage engines, etc.)

## 32. Best Practices

**Design:**
- 3NF normalization
- Descriptive names (snake_case)
- Singular table names
- UTF8MB4 charset

**Queries:**
```sql
-- Good
SELECT name FROM users WHERE active = 1 LIMIT 10;

-- Bad  
SELECT * FROM users;
```

**Security:**
- Prepared statements
- Least privilege
- Never root in app

**Performance:**
- Composite indexes left-to-right
- Avoid correlated subqueries
- Profile slow queries

## 33. Quick Revision Summary

| Concept | Remember |
|---------|----------|
| **JOIN** | INNER=intersection, LEFT=all left |
| **INDEX** | WHERE/JOIN speed up |
| **NORMAL** | 3NF eliminates redundancy |
| **ACID** | Atomic=bank safe |
| **ENGINE** | InnoDB production |
| **TX** | COMMIT or ROLLBACK |
| **BACKUP** | mysqldump daily |

---

<div align="center">

**⭐ Star this repo for quick access! ⭐**

**Practice daily → Master MySQL!**  
**Built for exams, interviews, jobs**

</div>

