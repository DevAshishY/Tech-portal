# 🗄️ SQL (MySQL): Interview-Ready Guide

> Simple explanations, small examples, and a ready **🎤 interview answer** for each topic.
> Built from `sql.md`, cleaned up, with the most-asked interview topics added.

---

## 📖 How to use this guide

| Part | What it gives you |
|---|---|
| 💡 **Idea** | the concept in one or two simple lines |
| 🧪 **Example** | the smallest SQL that shows it |
| 🎤 **Say this** | an answer you can speak in an interview |
| ⚠️ **Trap** | the mistake interviewers love to ask about |

🧩 **Answer formula:** *What it is → how it works → tiny example → where I used it*

---

## 🧪 The sample tables (used in every example)

```
users                                                    addresses
+----+---------+---------+--------+----------------+     +----+---------+--------+
| id | name    | gender  | salary | referred_by_id |     | id | user_id | city   |
+----+---------+---------+--------+----------------+     +----+---------+--------+
|  1 | Alice   | Female  |  65000 | NULL           |     |  1 |    1    | Delhi  |
|  2 | Bob     | Male    |  55000 | 1              |     |  2 |    2    | Pune   |
|  3 | Charlie | Other   |  72000 | 1              |     |  3 |   NULL  | Agra   |
|  4 | Diya    | Female  |  90000 | NULL           |     +----+---------+--------+
+----+---------+---------+--------+----------------+
```
- Diya has **no address**
- Address 3 (Agra) has **no user**

---

## 🗺️ Contents

1. [Basics](#-part-1--basics)
2. [Setup & Users](#-part-2--setup--users)
3. [Data Types & Constraints](#-part-3--data-types--constraints)
4. [DDL: Build Tables](#-part-4--ddl-build-tables)
5. [DML: Change Data](#-part-5--dml-change-data)
6. [DQL: SELECT & Filters](#-part-6--dql-select--filters)
7. [Aggregation & GROUP BY](#-part-7--aggregation--group-by)
8. [Built-in Functions](#-part-8--built-in-functions)
9. [Keys, Relationships & JOINs](#-part-9--keys-relationships--joins)
10. [Subqueries, UNION, Views](#-part-10--subqueries-union-views)
11. [Transactions & ACID](#-part-11--transactions--acid)
12. [Indexes & Performance](#-part-12--indexes--performance)
13. [Normalization](#-part-13--normalization)
14. [Procedures & Triggers](#-part-14--procedures--triggers)
15. [SQL from Python](#-part-15--sql-from-python)
16. [Classic Interview Queries](#-part-16--classic-interview-queries-)
17. [Rapid-Fire Q&A](#-part-17--rapid-fire-qa)

---

# 🟦 Part 1 · Basics

## 1.1 DBMS, RDBMS, SQL

| Word | Simple meaning |
|---|---|
| **Database** | an organised collection of data |
| **DBMS** | software that stores, finds and manages data (MySQL, PostgreSQL) |
| **RDBMS** | a DBMS that keeps data in **tables** with **relations** between them |
| **SQL** | the language you use to talk to the database |
| **MySQL Workbench** | a GUI app to see tables and run SQL |

**🎬 Analogy**
| MySQL | 📁 Folder | 📊 Excel |
|---|---|---|
| Database | folder | workbook |
| Table | file | sheet |
| Row (record) | content in the file | one row |
| Column (field) | — | a column header |

🎤 **Say this: what is an RDBMS?**
> "An RDBMS stores data in tables made of rows and columns, and links tables using keys. MySQL is an RDBMS. We use SQL to create, read, update and delete the data."

## 1.2 SQL command groups ⭐

| Group | Full name | Commands | Changes |
|---|---|---|---|
| **DDL** | Data Definition | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | the **structure** |
| **DML** | Data Manipulation | `INSERT`, `UPDATE`, `DELETE` | the **data** |
| **DQL** | Data Query | `SELECT` | nothing (read only) |
| **DCL** | Data Control | `GRANT`, `REVOKE` | **permissions** |
| **TCL** | Transaction Control | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | **transactions** |

🎤 "DDL builds the shelves, DML puts items on them, DQL looks at them, DCL decides who has keys, and TCL decides whether to save or undo."

## 1.3 SQL vs NoSQL

| | SQL (MySQL) | NoSQL (MongoDB, Redis) |
|---|---|---|
| Shape | fixed tables + columns | flexible documents / key-value |
| Relations | JOINs + foreign keys | usually embedded / none |
| Transactions | strong (ACID) | varies |
| Best for | structured data with relations (orders, payments) | flexible or very fast-changing data, caching |

🎤 "I'd pick SQL when the data is structured and related and needs strong consistency, like orders and payments. NoSQL fits flexible schemas or simple key-value lookups. For example, we use Redis as a cache next to MySQL."

---

# 🟪 Part 2 · Setup & Users

## 2.1 Install (Ubuntu)

```bash
sudo apt update && sudo apt install mysql-server
sudo mysql_secure_installation     # safety wizard: removes test users, sets rules
sudo mysql                         # log in as root
```

## 2.2 Users & permissions (DCL) ⭐

```sql
CREATE USER 'mini_user'@'localhost' IDENTIFIED BY 'strong_password';
GRANT ALL PRIVILEGES ON mini_dms.* TO 'mini_user'@'localhost';   -- ONE database only ✅
SHOW GRANTS FOR 'mini_user'@'localhost';
REVOKE ALL PRIVILEGES ON mini_dms.* FROM 'mini_user'@'localhost';
DROP USER 'mini_user'@'localhost';
```
```bash
mysql -u mini_user -p          # -u = user, -p = ask for the password
```

| Part | Meaning |
|---|---|
| `'mini_user'@'localhost'` | user + where they can log in from |
| `mini_dms.*` | every table in **one** database |
| `*.*` | every table in **every** database (admin level) |
| `WITH GRANT OPTION` | can give permissions to others |

⚠️ **Trap:** `GRANT ALL ON *.* ... WITH GRANT OPTION` = a second root. Never do this for an app user.

🎤 **Principle of least privilege**
> "Give each user only the access they need. An app user gets rights on its own database only, and a reporting user might get only `SELECT`."

💡 `FLUSH PRIVILEGES` isn't needed after `CREATE USER` or `GRANT`. It's only needed after editing the permission tables directly.

## 2.3 Backup & restore

```bash
mysqldump -u mini_user -p mini_dms > backup.sql     # > = save out
mysql     -u mini_user -p mini_dms < backup.sql     # < = load in
```

---

# 🟧 Part 3 · Data Types & Constraints

## 3.1 Data types

| Type | Holds | Example |
|---|---|---|
| `INT` | whole numbers | `id INT` |
| `VARCHAR(N)` | text, **up to** N chars | `name VARCHAR(100)` |
| `CHAR(N)` | text, **always** N chars (padded) | `country CHAR(2)` → `'IN'` |
| `TEXT` | long text | `notes TEXT` |
| `ENUM(...)` | one value from a fixed list | `gender ENUM('Male','Female','Other')` |
| `DATE` | date only `YYYY-MM-DD` | `dob DATE` |
| `DATETIME` / `TIMESTAMP` | date + time | `created_at TIMESTAMP` |
| `BOOLEAN` | true/false (really `TINYINT(1)`: 1/0) | `is_active BOOLEAN` |
| `DECIMAL(P,D)` | **exact** decimals (P = total digits, D = after the dot) | `salary DECIMAL(10,2)` → max `99999999.99` |
| `FLOAT` / `DOUBLE` | approximate decimals | science data, **never money** |

🎤 **CHAR vs VARCHAR**
> "CHAR is fixed length and padded with spaces, which suits always-same-length values like country codes. VARCHAR is variable length and uses only the space it needs, which suits names and emails."

🎤 **Why DECIMAL for money?**
> "FLOAT is approximate, so `0.1 + 0.2` isn't exactly `0.3`. DECIMAL stores exact values, which is what money needs."

⚠️ `TIMESTAMP` fills itself in **only** with `DEFAULT CURRENT_TIMESTAMP`.

## 3.2 Constraints (rules for a column) ⭐

| Constraint | Rule | Example |
|---|---|---|
| `PRIMARY KEY` | unique + not null, **one per table** | `id INT PRIMARY KEY` |
| `AUTO_INCREMENT` | MySQL picks the next number | `id INT AUTO_INCREMENT` |
| `NOT NULL` | required | `name VARCHAR(100) NOT NULL` |
| `UNIQUE` | no duplicate values | `email VARCHAR(100) UNIQUE` |
| `DEFAULT` | value used when none is given | `is_active BOOLEAN DEFAULT TRUE` |
| `CHECK` | custom rule (MySQL 8.0.16+) | `CHECK (salary > 0)` |
| `FOREIGN KEY` | must match an id in another table | `FOREIGN KEY (user_id) REFERENCES users(id)` |

🎤 **PRIMARY KEY vs UNIQUE** (asked very often)
> "A primary key uniquely identifies each row. There's only one per table, and it can't be NULL. A UNIQUE constraint also prevents duplicates, but a table can have many of them, and they allow NULLs. I use the primary key for `id` and UNIQUE for things like `email`."

---

# 🟩 Part 4 · DDL: Build Tables

## 4.1 Databases

```sql
CREATE DATABASE IF NOT EXISTS startersql;
USE startersql;              -- forget this → ERROR 1046 "No database selected"
SHOW DATABASES;
DROP DATABASE startersql;    -- 💥 deletes everything inside
```

## 4.2 Create a table

```sql
CREATE TABLE users (
  id             INT AUTO_INCREMENT PRIMARY KEY,
  name           VARCHAR(100) NOT NULL,
  email          VARCHAR(100) UNIQUE NOT NULL,
  gender         ENUM('Male', 'Female', 'Other'),
  date_of_birth  DATE,
  salary         DECIMAL(10, 2),
  referred_by_id INT,
  created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SHOW TABLES;
DESCRIBE users;              -- see the columns + types
```

## 4.3 ALTER: change a table

| Want to | Command |
|---|---|
| rename the table | `RENAME TABLE users TO customers;` |
| add a column | `ALTER TABLE users ADD COLUMN is_active BOOLEAN DEFAULT TRUE;` |
| remove a column | `ALTER TABLE users DROP COLUMN is_active;` |
| change the type | `ALTER TABLE users MODIFY COLUMN name VARCHAR(150) NOT NULL;` |
| rename a column (+ type) | `ALTER TABLE users CHANGE COLUMN city location VARCHAR(150);` |
| rename a column only (MySQL 8) | `ALTER TABLE users RENAME COLUMN city TO location;` |
| move a column | `... MODIFY COLUMN email VARCHAR(100) FIRST;` / `... AFTER name;` |

⚠️ **Traps**
- `MODIFY` **replaces the whole column definition**. If you leave out `NOT NULL`, it's gone.
- After `RENAME TABLE users TO customers`, use `customers`. `users` no longer exists.
- DDL **auto-commits**, so you can't roll it back. Take a backup first.
- In real projects, use a migration tool (**Alembic**) instead of ALTER by hand.

---

# 🟨 Part 5 · DML: Change Data

## 5.1 INSERT

```sql
-- ✅ always name the columns
INSERT INTO users (name, email, gender, salary)
VALUES ('Alice', 'alice@example.com', 'Female', 65000);

-- bulk insert: many rows in one trip (faster)
INSERT INTO users (name, email, gender, salary) VALUES
('Bob',     'bob@example.com',     'Male',  55000),
('Charlie', 'charlie@example.com', 'Other', 72000);
```

## 5.2 UPDATE

```sql
UPDATE users SET name = 'Alicia' WHERE id = 1;
UPDATE users SET salary = salary + 10000 WHERE salary < 60000;
```
⚠️ **No WHERE = every row changes 😱** Run a `SELECT` with the same WHERE first to check.

## 5.3 DELETE vs TRUNCATE vs DROP ⭐

```sql
DELETE FROM users WHERE id = 3;   -- some rows
DELETE FROM users;                -- all rows, one by one
TRUNCATE TABLE users;             -- all rows, instantly
DROP TABLE users;                 -- the whole table, gone
```

| | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | chosen rows (WHERE) | **all** rows | the **table** itself |
| Table structure stays? | ✅ | ✅ | ❌ |
| WHERE allowed? | ✅ | ❌ | ❌ |
| Rollback? | ✅ (inside a transaction) | ❌ | ❌ |
| AUTO_INCREMENT | keeps counting | **resets to 1** | gone |
| Speed | slow (row by row) | fast | fast |

🎤 **Say this**
> "DELETE removes specific rows, can use WHERE and can be rolled back. TRUNCATE removes all rows at once, resets auto-increment and can't be rolled back. DROP removes the table completely. TRUNCATE empties the cupboard; DROP throws the cupboard away."

🏢 **Soft delete** (used in real apps): `UPDATE users SET is_deleted = 1 WHERE id = 3;` You can undo it and the history is kept.

---

# 🟫 Part 6 · DQL: SELECT & Filters

## 6.1 Basic SELECT

```sql
SELECT * FROM users;                   -- all columns (OK for quick checks)
SELECT name, salary FROM users;        -- ✅ pick only what you need
SELECT DISTINCT gender FROM users;     -- unique values only
SELECT name AS full_name FROM users;   -- AS = rename in the output (alias)
```

## 6.2 WHERE filters

| Want | Write |
|---|---|
| equal / not equal | `= 'Male'` / `!= 'Male'` (or `<>`) |
| compare | `salary > 60000` |
| range (both ends included) | `salary BETWEEN 50000 AND 70000` |
| in a list | `gender IN ('Male', 'Other')` |
| no value | `email IS NULL` / `IS NOT NULL` |
| combine | `AND`, `OR`, `NOT` |

## 6.3 LIKE (pattern search)

`%` = any number of characters · `_` = exactly one character

| Pattern | Means | Matches |
|---|---|---|
| `'A%'` | starts with A | Alice |
| `'%a'` | ends with a | Diya |
| `'%li%'` | contains "li" | Alice, Charlie |
| `'_o%'` | 2nd letter is o | Bob |

## 6.4 Sort & paginate

```sql
SELECT * FROM users ORDER BY salary DESC;            -- highest first
SELECT * FROM users ORDER BY gender, salary DESC;    -- 2 levels
SELECT * FROM users ORDER BY id LIMIT 5 OFFSET 10;   -- skip 10, take 5
```
📌 **OFFSET = (page − 1) × limit**. For page 3 with 5 per page: `LIMIT 5 OFFSET 10`.

## 6.5 CASE: if/else inside SQL

```sql
SELECT name,
  CASE
    WHEN salary >= 80000 THEN 'High'
    WHEN salary >= 60000 THEN 'Mid'
    ELSE 'Low'
  END AS band
FROM users;
```

⚠️ **Traps**
- `= NULL` **never** works → use `IS NULL` (NULL means "unknown", so unknown = unknown isn't true).
- **AND runs before OR.** Use brackets: `WHERE (a OR b) AND c`.
- **LIMIT without ORDER BY** → the order isn't guaranteed, so pages can repeat rows.
- `LIKE '%abc'` (leading `%`) can't use an index → slow on big tables.
- `NOT IN (1, 2, NULL)` → returns **nothing**.

---

# 🟥 Part 7 · Aggregation & GROUP BY

## 7.1 Aggregate functions

```sql
SELECT COUNT(*)      FROM users;          -- number of rows: 4
SELECT COUNT(email)  FROM users;          -- counts NON-NULL emails only
SELECT MIN(salary), MAX(salary) FROM users;
SELECT SUM(salary), AVG(salary) FROM users;
```
💡 `COUNT(*)` counts all rows. `COUNT(column)` skips NULLs.

## 7.2 GROUP BY + HAVING ⭐

**🎬 Idea:** GROUP BY = **make piles**, then calculate per pile.

```sql
SELECT gender, COUNT(*) AS total, AVG(salary) AS avg_salary
FROM users
WHERE salary > 50000          -- 1. filter ROWS first
GROUP BY gender               -- 2. make piles
HAVING AVG(salary) > 60000    -- 3. filter PILES
ORDER BY avg_salary DESC;     -- 4. sort
```

🎤 **WHERE vs HAVING** (asked very often)
> "WHERE filters individual rows **before** grouping. HAVING filters groups **after** aggregation. So conditions on `COUNT`, `SUM` or `AVG` must go in HAVING. `WHERE COUNT(*) > 5` is an error."

## 7.3 Logical execution order ⭐

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
🎤 "SQL is written starting with SELECT, but it runs FROM first. That's why an alias made in SELECT can be used in ORDER BY, but not in WHERE."

## 7.4 ROLLUP (subtotals + a grand total)

```sql
SELECT gender, COUNT(*) FROM users GROUP BY gender WITH ROLLUP;
-- Female 2 | Male 1 | Other 1 | NULL 4  ← the NULL row = grand total
```

⚠️ **Trap:** every column in SELECT must either be in the GROUP BY or be inside an aggregate.
`SELECT gender, name, COUNT(*) ... GROUP BY gender` ❌ (which name?)

---

# 🟦 Part 8 · Built-in Functions

| Category | Functions | Example |
|---|---|---|
| **String** | `LENGTH`, `LOWER`, `UPPER`, `CONCAT`, `TRIM`, `SUBSTRING`, `REPLACE` | `CONCAT(name, ' <', email, '>')` |
| **Date** | `NOW()`, `CURDATE()`, `YEAR()`, `MONTH()`, `DAY()` | `YEAR(date_of_birth)` |
| **Date maths** | `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_ADD` | `TIMESTAMPDIFF(YEAR, date_of_birth, CURDATE()) AS age` |
| **Maths** | `ROUND`, `FLOOR`, `CEIL`, `MOD`, `ABS` | `ROUND(salary / 12, 2)` |
| **Control** | `IF`, `CASE`, `IFNULL`, `COALESCE` | `IFNULL(city, 'Unknown')` |

```sql
SELECT name, IF(salary > 70000, 'Yes', 'No') AS high_earner FROM users;
SELECT COALESCE(phone, email, 'no contact') FROM users;   -- the first non-NULL value
```

---

# 🟪 Part 9 · Keys, Relationships & JOINs

## 9.1 Types of keys

| Key | Meaning |
|---|---|
| **Primary key** | the unique id of each row |
| **Foreign key** | a column pointing to another table's primary key |
| **Unique key** | no duplicates, allows NULL |
| **Composite key** | a primary key made of **2+ columns**, e.g. `(order_id, product_id)` |
| **Candidate key** | any column that *could* be the primary key (e.g. `id` and `email`) |

## 9.2 Relationships

| Type | Example | How |
|---|---|---|
| **One-to-one** | user ↔ profile | FK + UNIQUE |
| **One-to-many** ⭐ | one user → many addresses | FK on the "many" side (`addresses.user_id`) |
| **Many-to-many** | students ↔ courses | a **junction table** `student_courses(student_id, course_id)` |

## 9.3 Foreign key + ON DELETE

```sql
CREATE TABLE addresses (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  city    VARCHAR(100),
  CONSTRAINT fk_user FOREIGN KEY (user_id)
    REFERENCES users(id) ON DELETE CASCADE
);
```

| Option | When the parent user is deleted... |
|---|---|
| `RESTRICT` (default) | ❌ blocked while addresses still exist |
| `CASCADE` | 🗑️ their addresses are deleted too |
| `SET NULL` | addresses stay, with `user_id` set to NULL |

🎤 "A foreign key enforces **referential integrity**: you can't point to a row that doesn't exist. ON DELETE decides what happens to the children when the parent is removed."

## 9.4 JOINs ⭐⭐

```
     INNER              LEFT               RIGHT
   ┌───┬───┐         ┌───┬───┐         ┌───┬───┐
   │ A │▓B │         │▓A▓│▓B │         │ A │▓B▓│
   └───┴───┘         └───┴───┘         └───┴───┘
  only matches     all of left        all of right
```

```sql
-- INNER: only users WITH an address
SELECT u.name, a.city
FROM users u
INNER JOIN addresses a ON u.id = a.user_id;
-- Alice Delhi | Bob Pune

-- LEFT: ALL users, city if they have one
SELECT u.name, a.city
FROM users u
LEFT JOIN addresses a ON u.id = a.user_id;
-- Alice Delhi | Bob Pune | Charlie NULL | Diya NULL

-- RIGHT: ALL addresses, user if there is one
SELECT u.name, a.city
FROM users u
RIGHT JOIN addresses a ON u.id = a.user_id;
-- Alice Delhi | Bob Pune | NULL Agra

-- SELF JOIN: who referred whom
SELECT u.name AS user_name, r.name AS referred_by
FROM users u
LEFT JOIN users r ON u.referred_by_id = r.id;
-- Bob → Alice | Charlie → Alice | Alice → NULL | Diya → NULL
```

| JOIN | Returns |
|---|---|
| **INNER** | rows that match in **both** tables |
| **LEFT** | **all** left rows + matches (NULL if none) |
| **RIGHT** | **all** right rows + matches (NULL if none) |
| **FULL OUTER** | all rows from both. ⚠️ Not in MySQL → `LEFT JOIN ... UNION ... RIGHT JOIN` |
| **CROSS** | every combination (rows A × rows B) |
| **SELF** | a table joined with itself (alias it twice) |

🎤 **INNER vs LEFT JOIN**
> "INNER JOIN returns only rows that match in both tables. LEFT JOIN returns every row from the left table and fills NULL where there's no match. For example, 'all users and their city, if any' is a LEFT JOIN. 'Only users who have an address' is an INNER JOIN."

⭐ **Find rows with NO match** (a common interview question):
```sql
SELECT u.name
FROM users u
LEFT JOIN addresses a ON u.id = a.user_id
WHERE a.id IS NULL;           -- users with no address → Charlie, Diya
```

⚠️ **Traps**
- Forget `ON` → a cartesian product (every combination).
- A one-to-many JOIN repeats the parent row once per child.
- Both tables have `id`, so use aliases: `u.id`, `a.id`.

---

# 🟧 Part 10 · Subqueries, UNION, Views

## 10.1 Subqueries (a query inside a query)

```sql
-- users earning above average
SELECT name, salary FROM users
WHERE salary > (SELECT AVG(salary) FROM users);

-- users referred by someone earning > 60000
SELECT name FROM users
WHERE referred_by_id IN (SELECT id FROM users WHERE salary > 60000);

-- EXISTS: users who have at least one address
SELECT name FROM users u
WHERE EXISTS (SELECT 1 FROM addresses a WHERE a.user_id = u.id);
```

🎤 **Subquery vs JOIN**
> "Both can combine tables. A JOIN is usually faster and clearer when I need columns from both tables. A subquery is handy for comparisons against a calculated value, like 'above the average', or for existence checks with EXISTS."

## 10.2 UNION vs UNION ALL

```sql
SELECT name FROM users UNION     SELECT name FROM admin_users;   -- removes duplicates
SELECT name FROM users UNION ALL SELECT name FROM admin_users;   -- keeps all (faster)
```
📌 Both queries must have the **same number of columns** and compatible types.

🎤 "UNION removes duplicates, which costs extra work. UNION ALL keeps everything and is faster. JOIN adds **columns** side by side; UNION stacks **rows** on top of each other."

## 10.3 Views (saved queries)

```sql
CREATE VIEW high_salary_users AS
SELECT id, name, salary FROM users WHERE salary > 70000;

SELECT * FROM high_salary_users;   -- always shows live data
DROP VIEW high_salary_users;
```

🎤 **What is a view?**
> "A view is a saved SELECT that acts like a virtual table. It stores no data itself, so it always shows live data from the base tables. I'd use one to simplify a complex query, or to expose only some columns for security."

---

# 🟩 Part 11 · Transactions & ACID ⭐

## 11.1 Transaction = all or nothing

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;   -- take from A
UPDATE accounts SET balance = balance + 500 WHERE id = 2;   -- give to B
COMMIT;        -- ✅ save both
-- ROLLBACK;   -- ❌ or undo both if anything failed
```

**SAVEPOINT** (a partial undo):
```sql
SAVEPOINT step1;
-- ... more changes ...
ROLLBACK TO step1;
```

**Autocommit:** by default MySQL commits **every statement automatically**.
`SET autocommit = 0;` → now you must `COMMIT` yourself.

## 11.2 ACID

| Letter | Meaning | Bank example 🏦 |
|---|---|---|
| **A**tomicity | all or nothing | money leaves A **and** reaches B, or neither happens |
| **C**onsistency | the rules are always respected | the balance never goes below the CHECK rule |
| **I**solation | transactions don't disturb each other | two transfers at once don't mix up |
| **D**urability | committed = saved, even after a crash | power cut after COMMIT → the money is still moved |

🎤 **Say this**
> "A transaction groups statements so they all succeed or all fail. ACID describes the guarantees: Atomicity is all-or-nothing, Consistency means rules are never broken, Isolation keeps concurrent transactions from interfering, and Durability means committed data survives crashes. In Python with SQLAlchemy, that's `db.commit()` or `db.rollback()`."

💡 Keep transactions **short**, because they lock rows.

---

# 🟨 Part 12 · Indexes & Performance ⭐

## 12.1 What is an index?

💡 **Idea:** the **index at the back of a book** 📖. Instead of reading every page (a full table scan), jump straight to the right page.

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_client_status ON orders(client_id, status);   -- composite
SHOW INDEX FROM users;
DROP INDEX idx_users_email ON users;
```

| ✅ Pros | ❌ Cons |
|---|---|
| much faster `WHERE`, `JOIN`, `ORDER BY` | slower `INSERT` / `UPDATE` / `DELETE` (the index must update too) |
| | uses extra disk space |

**Index columns that you:** filter on (`WHERE client_id = ...`), join on (`user_id`), sort by often.
**Don't index:** tiny tables, columns that are rarely searched, or columns with few distinct values (like a boolean).

🎤 **Say this**
> "An index is a sorted lookup structure, a B-tree in MySQL, that lets the database find rows without scanning the whole table. It speeds up reads but slows down writes and uses space, so I add indexes on columns used often in WHERE, JOIN and ORDER BY, like foreign keys and `client_id`. Primary keys and UNIQUE columns get an index automatically."

## 12.2 EXPLAIN: check whether a query uses an index

```sql
EXPLAIN SELECT * FROM users WHERE email = 'a@x.com';
-- type = ALL  → full scan 🐢    type = ref/const → uses an index ⚡
```

## 12.3 Performance tips

- Select only the columns you need (not `*`)
- Add indexes on WHERE/JOIN columns
- Avoid functions on indexed columns: `WHERE YEAR(created_at) = 2026` ❌ → `WHERE created_at >= '2026-01-01'` ✅
- Avoid a leading `%` in LIKE
- Paginate with LIMIT
- Watch for the **N+1 problem** in ORMs → use eager loading

⚠️ **Composite index rule (leftmost prefix):** an index on `(client_id, status)` helps `WHERE client_id = 1` and `WHERE client_id = 1 AND status = 'D'`, but **not** `WHERE status = 'D'` on its own.

---

# 🟫 Part 13 · Normalization

💡 **Idea:** organise tables to **avoid duplicate data** and update mistakes.

**❌ Before (messy):**
| order_id | customer | customer_phone | products |
|---|---|---|---|
| 1 | Sam | 999 | Pen, Book |
| 2 | Sam | 999 | Bag |

Problems: the phone is repeated (change it in one place and forget the other), and the products are crammed into one cell.

| Form | Rule (simple) | Fix here |
|---|---|---|
| **1NF** | one value per cell, no repeating groups | one row per product |
| **2NF** | 1NF + every column depends on the **whole** key | move product details to a `products` table |
| **3NF** | 2NF + no column depends on **another non-key column** | move `customer_phone` to a `customers` table |

**✅ After:** `customers(id, name, phone)` · `orders(id, customer_id)` · `order_items(order_id, product_id)` · `products(id, name)`

🎤 **Say this**
> "Normalization splits data into related tables to remove duplication. 1NF means atomic values, one per cell. 2NF means no partial dependency on a composite key. 3NF means no column depends on another non-key column. That way each fact is stored once. Sometimes we **denormalize** on purpose for read speed, for example for reports."

---

# 🟥 Part 14 · Procedures & Triggers

## 14.1 Stored procedure (a saved function in the DB)

```sql
DELIMITER $$
CREATE PROCEDURE AddUser(IN p_name VARCHAR(100), IN p_email VARCHAR(100))
BEGIN
  INSERT INTO users (name, email) VALUES (p_name, p_email);
END$$
DELIMITER ;

CALL AddUser('Kiran', 'kiran@example.com');
```
💡 `DELIMITER $$` temporarily changes the statement end from `;` to `$$`, so the `;` inside BEGIN...END doesn't end the CREATE early.

## 14.2 Trigger (runs automatically on INSERT/UPDATE/DELETE)

```sql
DELIMITER $$
CREATE TRIGGER after_user_insert
AFTER INSERT ON users FOR EACH ROW
BEGIN
  INSERT INTO user_log (user_id, name) VALUES (NEW.id, NEW.name);
END$$
DELIMITER ;
```
`NEW` = the new row · `OLD` = the row before an UPDATE/DELETE

🎤 **Procedure vs trigger**
> "A stored procedure is saved SQL that you **call** yourself. A trigger runs **automatically** when a row is inserted, updated or deleted, for example for audit logging. In modern apps, most logic lives in the application code, because it's easier to test and version, so I use these sparingly."

---

# 🟦 Part 15 · SQL from Python

## 15.1 Raw SQL with parameters (pymysql)

```python
import pymysql

conn = pymysql.connect(host="localhost", user="mini_user",
                       password="...", database="mini_dms")
with conn.cursor() as cur:
    cur.execute(
        "SELECT * FROM users WHERE gender = %s AND salary > %s",
        ("Female", 60000),                       # ✅ parameters, safe
    )
    rows = cur.fetchall()
conn.commit()
```

## 15.2 SQLAlchemy ORM (what we use in FastAPI)

```python
# SELECT ... WHERE ... ORDER BY ... LIMIT
db.query(User).filter(User.gender == "Female", User.salary > 60000) \
  .order_by(User.salary.desc()).limit(5).all()

# INSERT
db.add(User(name="John", email="john@x.com"))
db.commit()

# JOIN (eager load, avoids N+1)
db.query(User).options(joinedload(User.addresses)).all()

# raw SQL, safely
db.execute(text("SELECT * FROM users WHERE id = :id"), {"id": 5})
```

## 15.3 SQL injection ⭐

```python
# ❌ NEVER build SQL with f-strings
cur.execute(f"SELECT * FROM users WHERE name = '{name}'")
# name = "x' OR '1'='1"  → returns EVERY user 😱

# ✅ parameters: input is treated as data, never as code
cur.execute("SELECT * FROM users WHERE name = %s", (name,))
```

🎤 "SQL injection is when user input is run as SQL. I prevent it by never building queries with string formatting, and always using parameterized queries or the ORM, which binds values safely."

**Connection pool:** opening a DB connection is slow, so a **pool** keeps several open and reuses them. SQLAlchemy's `engine` is a pool: **one engine per app, one session per request**.

---

# ⭐ Part 16 · Classic Interview Queries 🎯

> Practise writing these **from memory**. They come up again and again.

**1. Second highest salary**
```sql
SELECT MAX(salary) FROM users
WHERE salary < (SELECT MAX(salary) FROM users);

-- or
SELECT DISTINCT salary FROM users ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

**2. Nth highest salary (window function, MySQL 8)**
```sql
SELECT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM users
) t
WHERE rnk = 3;
```

**3. Find duplicate emails**
```sql
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**4. Delete duplicates, keeping the lowest id**
```sql
DELETE u1 FROM users u1
JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;
```

**5. Users with no address**
```sql
SELECT u.name FROM users u
LEFT JOIN addresses a ON a.user_id = u.id
WHERE a.id IS NULL;
```

**6. Count users per city (including cities with zero users)**
```sql
SELECT a.city, COUNT(u.id) AS users
FROM addresses a
LEFT JOIN users u ON u.id = a.user_id
GROUP BY a.city;
```

**7. Highest-paid person in each gender**
```sql
SELECT gender, name, salary FROM (
  SELECT gender, name, salary,
         ROW_NUMBER() OVER (PARTITION BY gender ORDER BY salary DESC) AS rn
  FROM users
) t
WHERE rn = 1;
```

**8. Employees earning more than their referrer (self join)**
```sql
SELECT u.name
FROM users u
JOIN users r ON u.referred_by_id = r.id
WHERE u.salary > r.salary;
```

### 🪟 Window functions in one table
| Function | Ties (two people both on 90000) | Result |
|---|---|---|
| `ROW_NUMBER()` | always unique | 1, 2, 3, 4 |
| `RANK()` | same rank, then **skips** | 1, 1, 3, 4 |
| `DENSE_RANK()` | same rank, **no skip** | 1, 1, 2, 3 |

🎤 "Window functions calculate across related rows **without collapsing them** the way GROUP BY does. `PARTITION BY` is like GROUP BY for the window, and `ORDER BY` sets the ranking order."

---

# ⚡ Part 17 · Rapid-Fire Q&A

> Cover the right column and answer out loud.

| # | Question | Short answer |
|---|---|---|
| 1 | DDL vs DML vs DQL? | structure / data / reading |
| 2 | DCL & TCL? | GRANT/REVOKE / COMMIT/ROLLBACK |
| 3 | PRIMARY KEY vs UNIQUE? | one per table, no NULL / many allowed, NULL OK |
| 4 | What is a foreign key? | links to another table's primary key → referential integrity |
| 5 | Composite key? | a primary key made of 2+ columns |
| 6 | CHAR vs VARCHAR? | fixed length, padded / variable length |
| 7 | Money type? | `DECIMAL(10,2)`, never FLOAT |
| 8 | DELETE vs TRUNCATE? | rows, WHERE, can roll back / all rows, resets id, no rollback |
| 9 | TRUNCATE vs DROP? | empties the table / removes the table |
| 10 | WHERE vs HAVING? | rows before grouping / groups after |
| 11 | Execution order? | FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT |
| 12 | `COUNT(*)` vs `COUNT(col)`? | all rows / non-NULL values only |
| 13 | INNER vs LEFT JOIN? | only matches / all left rows + NULLs |
| 14 | FULL OUTER JOIN in MySQL? | not supported → LEFT UNION RIGHT |
| 15 | Self join? | a table joined to itself (e.g. referrer) |
| 16 | UNION vs UNION ALL? | removes duplicates / keeps all, faster |
| 17 | JOIN vs UNION? | adds columns / stacks rows |
| 18 | What is a view? | a saved SELECT; a virtual table showing live data |
| 19 | Subquery vs JOIN? | compare against a calculated value / combine columns (usually faster) |
| 20 | EXISTS? | true if the subquery returns any row |
| 21 | What is a transaction? | all or nothing (COMMIT / ROLLBACK) |
| 22 | ACID? | Atomicity, Consistency, Isolation, Durability |
| 23 | Autocommit? | MySQL saves each statement automatically by default |
| 24 | What is an index? | a B-tree lookup: fast reads, slower writes |
| 25 | Composite index rule? | leftmost prefix |
| 26 | Check whether a query uses an index? | `EXPLAIN` |
| 27 | Normalization? | split tables to remove duplication (1NF, 2NF, 3NF) |
| 28 | Denormalization? | add duplication on purpose for read speed |
| 29 | `= NULL`? | ❌ use `IS NULL` |
| 30 | `NOT IN` with NULL? | returns nothing ⚠️ |
| 31 | Procedure vs trigger? | you call it / runs automatically on a row change |
| 32 | SQL injection fix? | parameterized queries / ORM, never f-strings |
| 33 | Connection pool? | reuse open connections (SQLAlchemy engine) |
| 34 | ROW_NUMBER vs RANK vs DENSE_RANK? | 1,2,3,4 / 1,1,3,4 / 1,1,2,3 |
| 35 | Second highest salary? | `MAX(salary) WHERE salary < (SELECT MAX...)` |
| 36 | Find duplicates? | `GROUP BY col HAVING COUNT(*) > 1` |
| 37 | Rows with no match? | `LEFT JOIN ... WHERE right.id IS NULL` |
| 38 | Pagination formula? | `OFFSET = (page − 1) × limit` |
| 39 | Soft delete? | `is_deleted = 1` instead of DELETE |
| 40 | ON DELETE CASCADE? | deleting the parent deletes its children |

---

## 🏁 Interview tips for SQL

1. ✍️ **Write the query out loud:** "First FROM users, then filter WHERE..., then group by..."
2. 🧪 **Say your test data:** "If Diya has no address, a LEFT JOIN keeps her with NULL."
3. ⚠️ **Mention edge cases:** NULLs, duplicates, ties in salary, an empty table.
4. ⚡ **Mention performance:** "I'd add an index on `user_id` for this JOIN."
5. 🏢 **Link to your project:** "In my FastAPI project, I used SQLAlchemy with MySQL, Alembic for migrations, soft delete and pagination with LIMIT/OFFSET."

**Good luck! 🍀**
