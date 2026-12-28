# Complete SQL Revision Notes (Basic to Advanced)

> **Dialect Note:** Examples use standard ANSI SQL / PostgreSQL syntax. Key MySQL differences are noted inline where relevant.

## Table of Contents
1. [SQL Foundations & Command Categories](#1-sql-foundations--command-categories)
2. [Core Querying & Logical Execution Order](#2-core-querying--logical-execution-order)
3. [Aggregations & Grouping](#3-aggregations--grouping)
4. [Joins & Set Operations](#4-joins--set-operations)
5. [Conditional Logic (`CASE`) & Data Reshaping](#5-conditional-logic-case--data-reshaping)
6. [Subqueries & CTEs (Including Recursive CTEs)](#6-subqueries--ctes-including-recursive-ctes)
7. [Window Functions (Analytical SQL)](#7-window-functions-analytical-sql)
8. [Views, Stored Procedures, Functions & Triggers](#8-views-stored-procedures-functions--triggers)
9. [Indexing & Query Optimization](#9-indexing--query-optimization)
10. [Transactions, Isolation & Concurrency](#10-transactions-isolation--concurrency)
11. [Problem-Solving Playbook (How to Approach Any SQL Problem)](#11-problem-solving-playbook-how-to-approach-any-sql-problem)

---

## 1. SQL Foundations & Command Categories

SQL (Structured Query Language) is a **declarative** language: you specify *what* data you want, and the database's Query Optimizer decides *how* to fetch it.

### SQL Command Subsets
| Category | Purpose | Key Commands |
| :--- | :--- | :--- |
| **DDL** (Data Definition) | Defines/modifies database structure (schema) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DQL** (Data Query) | Retrieves data from tables | `SELECT` |
| **DML** (Data Manipulation) | Modifies row data inside tables | `INSERT`, `UPDATE`, `DELETE` |
| **DCL** (Data Control) | Manages user access and permissions | `GRANT`, `REVOKE` |
| **TCL** (Transaction Control) | Manages atomic units of work | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

### Core Data Types
* **Strings:** `CHAR(n)` (fixed-length, padded; good for fixed codes like `'IN'`), `VARCHAR(n)` (variable-length; memory efficient), `TEXT` (large strings).
* **Integers:** `TINYINT`, `INT` (4 bytes), `BIGINT` (8 bytes; use for high-growth IDs).
* **Decimals:** `DECIMAL(p, s)` / `NUMERIC(p, s)` (exact precision — **always use for money**); `FLOAT` / `DOUBLE` (approximate — avoid for financial math).
* **Date/Time:** `DATE` (`YYYY-MM-DD`), `TIME`, `TIMESTAMP` / `TIMESTAMPTZ` (always prefer timezone-aware timestamps in production).
* **Other:** `BOOLEAN`, `BLOB` / `BYTEA` (binary), `JSON` / `JSONB`.

### Keys & Integrity Constraints
| Concept | Rule / Purpose |
| :--- | :--- |
| **Primary Key (PK)** | Uniquely identifies each row; `UNIQUE` + `NOT NULL`; only **one** per table. |
| **Candidate / Super Key** | Super Key = any column set that uniquely identifies a row; Candidate Key = minimal Super Key. |
| **Surrogate Key** | Artificial PK (e.g., auto-increment `id` or UUID) decoupled from business data. |
| **Foreign Key (FK)** | References PK of another (or same) table to enforce **referential integrity**. Can be `NULL` or duplicated unless constrained. |
| **Other Constraints** | `NOT NULL`, `UNIQUE`, `CHECK (age >= 18)`, `DEFAULT 0`. |

```sql
CREATE TABLE employees (
    emp_id      BIGINT PRIMARY KEY,
    email       VARCHAR(100) UNIQUE NOT NULL,
    salary      DECIMAL(12, 2) CHECK (salary >= 0),
    dept_id     INT,
    manager_id  BIGINT, -- Self-referential FK
    status      VARCHAR(20) DEFAULT 'ACTIVE',
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### `DELETE` vs `TRUNCATE` vs `DROP`
| Feature | `DELETE` (DML) | `TRUNCATE` (DDL) | `DROP` (DDL) |
| :--- | :--- | :--- | :--- |
| **Removes** | Selected rows (or all) | All rows (resets identity) | Data + table structure |
| **`WHERE` Clause** | Yes | No | No |
| **Rollback Safe?** | Yes (logged row-by-row) | Engine-dependent (PG: Yes, MySQL: No) | Engine-dependent |
| **Triggers Fired?** | Yes | No | No |
| **Speed** | Slowest | Fast (deallocates pages) | Fastest |

---

## 2. Core Querying & Logical Execution Order

### The Golden Rule: Written Order vs. Execution Order
Understanding execution order prevents 80% of syntax and logic bugs in interviews.

| Step | Execution Order | Written Order | What Happens |
| :---: | :--- | :--- | :--- |
| **1** | `FROM` / `JOIN` | `SELECT` | Load base tables and combine rows via joins |
| **2** | `WHERE` | `FROM` / `JOIN` | Filter individual rows **before** grouping |
| **3** | `GROUP BY` | `WHERE` | Collapse rows into buckets |
| **4** | `HAVING` | `GROUP BY` | Filter groups **after** aggregation |
| **5** | `SELECT` (+ Window Funcs) | `HAVING` | Compute expressions, window functions, and aliases |
| **6** | `DISTINCT` | `ORDER BY` | Deduplicate output rows |
| **7** | `ORDER BY` | `LIMIT` / `OFFSET` | Sort final result set |
| **8** | `LIMIT` / `OFFSET` | — | Restrict returned row count |

> **Why this matters:**
> * You **cannot** use a `SELECT` alias inside `WHERE` (because `WHERE` runs in Step 2, before `SELECT` in Step 5).
> * You **cannot** put Window Functions inside `WHERE` or `HAVING` (wrap the query in a CTE/subquery first, then filter).
> * You **can** use `SELECT` aliases in `ORDER BY` (Step 7 runs after Step 5).

### Filtering Operators
* **Comparison:** `=`, `<>` (or `!=`), `<`, `<=`, `>`, `>=`, `BETWEEN a AND b` (inclusive).
* **Set Membership:** `IN ('Delhi', 'Mumbai')`, `NOT IN (...)`.
* **Pattern Matching (`LIKE`):**
  * `%` matches zero or more characters (`'A%'` starts with A, `'%ai%'` contains ai).
  * `_` matches exactly one character (`'__'` = 2-char string, `'A_%'` = starts with A, length >= 2).
  * Use `ESCAPE '\'` to match literal `%` or `_` (e.g., `WHERE score LIKE '90\%' ESCAPE '\'`).
  * *Postgres tip:* `ILIKE` is case-insensitive; standard `LIKE` is case-sensitive in Postgres and case-insensitive by default in MySQL.

### `NULL` & Three-Valued Logic (3VL)
`NULL` means **unknown/missing** — it is NOT `0`, `''`, or `FALSE`.
* Any arithmetic with `NULL` yields `NULL` (`100 + NULL = NULL`).
* Any comparison with `NULL` yields `UNKNOWN` (`NULL = NULL` is `UNKNOWN`, not `TRUE`).
* `WHERE` only keeps rows evaluating to `TRUE` (drops both `FALSE` and `UNKNOWN`).

```sql
-- Wrong: returns 0 rows
SELECT * FROM employees WHERE manager_id = NULL;

-- Correct:
SELECT * FROM employees WHERE manager_id IS NULL;

-- Safe fallback & division-by-zero protection:
SELECT COALESCE(bonus, 0) AS safe_bonus,
       revenue / NULLIF(units, 0) AS unit_price
FROM sales;
```

> **Classic `NOT IN` Trap:** If a subquery returns `(1, 2, NULL)`, `WHERE id NOT IN (1, 2, NULL)` evaluates to `id <> 1 AND id <> 2 AND id <> NULL` $\rightarrow$ `UNKNOWN` $\rightarrow$ **returns 0 rows**. Always filter `IS NOT NULL` inside `NOT IN`, or prefer `NOT EXISTS`.

---

## 3. Aggregations & Grouping

### Aggregate Functions & `NULL` Behavior
* `COUNT(*)` counts **all rows** (including `NULL`s).
* `COUNT(col)`, `SUM(col)`, `AVG(col)`, `MIN(col)`, `MAX(col)` **ignore `NULL`s**.
* `COUNT(DISTINCT col)` counts unique non-null values.
* `AVG(col)` divides by the count of **non-null** rows, NOT total rows! (Wrap in `COALESCE(col, 0)` if missing values should count as zero).

### `WHERE` vs `HAVING`
| Feature | `WHERE` | `HAVING` |
| :--- | :--- | :--- |
| **Filters** | Individual rows | Aggregated groups |
| **Runs** | Before `GROUP BY` | After `GROUP BY` |
| **Allows Aggregates?** | No (`SUM`, `COUNT` forbidden) | Yes |
| **Performance** | Faster (shrinks data early) | Slower (runs after grouping) |

> **Rule of Thumb:** If a condition doesn't use an aggregate function (e.g., `dept = 'IT'`), **always** put it in `WHERE`, not `HAVING`.

```sql
-- Departments with > 5 active employees and average salary > 60,000
SELECT dept_id, COUNT(*) AS emp_count, AVG(salary) AS avg_sal
FROM employees
WHERE status = 'ACTIVE'
GROUP BY dept_id
HAVING COUNT(*) > 5 AND AVG(salary) > 60000
ORDER BY avg_sal DESC;
```

### Advanced Grouping & String Aggregation
```sql
-- 1. Subtotals & Grand Total (ROLLUP = hierarchical; CUBE = all combinations)
SELECT dept_id, role, SUM(salary)
FROM employees
GROUP BY ROLLUP (dept_id, role);

-- 2. Custom grouping combinations
SELECT dept_id, role, SUM(salary)
FROM employees
GROUP BY GROUPING SETS ((dept_id), (role), ());

-- 3. Concatenate strings per group
-- PostgreSQL: STRING_AGG(name, ', ' ORDER BY name)
-- MySQL:      GROUP_CONCAT(name ORDER BY name SEPARATOR ', ')
SELECT dept_id, STRING_AGG(name, ', ') AS team_members
FROM employees
GROUP BY dept_id;
```

---

## 4. Joins & Set Operations

### Join Types Summary
| Join Type | Returns | Unmatched Columns |
| :--- | :--- | :--- |
| **`INNER JOIN`** (`JOIN`) | Only matching rows from both tables ($A \cap B$) | Excluded |
| **`LEFT JOIN`** | All rows from left + matches from right | `NULL` on right |
| **`RIGHT JOIN`** | All rows from right + matches from left | `NULL` on left |
| **`FULL OUTER JOIN`** | All rows from both tables (MySQL: emulate via `LEFT JOIN UNION RIGHT JOIN`) | `NULL` on missing side |
| **`CROSS JOIN`** | Cartesian product ($M \times N$ rows, no `ON` clause) | N/A |
| **`SELF JOIN`** | Table joined to itself using two aliases | Depends on `INNER`/`LEFT` |
| **`NATURAL JOIN`** | Auto-joins on all identically named columns (**avoid in prod** — brittle to schema changes) | Excluded |

### Critical Execution Trap: `ON` vs `WHERE` in `LEFT JOIN`
Filtering the **right** table in `WHERE` discards the `NULL`-padded rows, silently turning your `LEFT JOIN` into an `INNER JOIN`.

```sql
-- WRONG: Drops employees with no matching Delhi department (acts like INNER JOIN)
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id
WHERE d.location = 'Delhi';

-- CORRECT: Keeps ALL employees; only attaches department info if location = 'Delhi'
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d
    ON e.dept_id = d.dept_id
   AND d.location = 'Delhi';
```

### High-Frequency Join Patterns (How to Think)

> **Pattern 1: Anti-Join ("Never did X" / "Missing records")**
> *Trigger phrases:* *"Products never sold"*, *"Departments with no employees"*, *"Orders never paid"*.
> *Mental model:* `LEFT JOIN` the child table and keep only rows where the child's key `IS NULL`.

```sql
-- Customers who placed orders but never paid
SELECT DISTINCT c.customer_id, c.name
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN payments p ON o.order_id = p.order_id
WHERE p.order_id IS NULL;
```

> **Pattern 2: Self Join (Hierarchies & Pairwise Comparisons)**
> *Trigger phrases:* *"Employee vs their manager"*, *"All pairs working on the same project"*.
> *Mental model:* Pretend the table exists twice (`e1`, `e2`). For unique unordered pairs, use `e1.id < e2.id` to avoid `(A, A)` self-pairs and `(A, B)/(B, A)` duplicates.

```sql
-- Employees earning more than their manager
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;

-- Unique pairs of employees on the same project
SELECT e1.emp_id AS emp1, e2.emp_id AS emp2, e1.project_id
FROM emp_projects e1
JOIN emp_projects e2
    ON e1.project_id = e2.project_id
   AND e1.emp_id < e2.emp_id;
```

### Set Operations
Stack results **vertically** (must have same column count and compatible types).

| Operator | Behavior | Performance |
| :--- | :--- | :--- |
| **`UNION`** | Combines rows + removes duplicates | Slower (requires sort/hash dedup) |
| **`UNION ALL`** | Combines all rows, keeps duplicates | **Faster** — always prefer if duplicates are impossible/acceptable |
| **`INTERSECT`** | Common rows present in both queries | Dedupes by default |
| **`EXCEPT`** (`MINUS` in Oracle) | Rows in Query 1 but NOT in Query 2 | Dedupes by default |

---

## 5. Conditional Logic (`CASE`) & Data Reshaping

`CASE` is an **expression** (returns a value), usable inside `SELECT`, `ORDER BY`, `GROUP BY`, `HAVING`, and `UPDATE`. Always prefer ANSI `CASE` over dialect-specific `IF()` or `DECODE()`.

```sql
-- Searched CASE (most flexible)
SELECT name,
       CASE
           WHEN salary >= 100000 THEN 'High'
           WHEN salary >= 50000  THEN 'Medium'
           ELSE 'Low' -- Omitting ELSE returns NULL
       END AS band
FROM employees;
```

### How to Think: Where `CASE` Solves Hard Problems
1. **Conditional Aggregation (Multiple metrics in one pass):** Count/sum subsets without multiple queries or self-joins.
2. **Pivoting (Rows $\rightarrow$ Columns):** Combine `SUM`/`COUNT` with `CASE WHEN` + `GROUP BY`.
3. **Custom Sorting:** Put specific values first in `ORDER BY`.

```sql
-- Pivot: Yearly sales per product (Rows -> Columns)
SELECT product,
       SUM(CASE WHEN year = 2024 THEN amount ELSE 0 END) AS sales_2024,
       SUM(CASE WHEN year = 2025 THEN amount ELSE 0 END) AS sales_2025,
       COUNT(CASE WHEN status = 'REFUNDED' THEN 1 END)   AS refund_count
FROM sales
GROUP BY product;

-- Unpivot: Columns -> Rows
SELECT product, 2024 AS year, sales_2024 AS amount FROM yearly_sales
UNION ALL
SELECT product, 2025 AS year, sales_2025 AS amount FROM yearly_sales;

-- Custom Sorting: CEO first, Managers second, everyone else alphabetically
SELECT name, role
FROM employees
ORDER BY CASE role
             WHEN 'CEO'     THEN 1
             WHEN 'Manager' THEN 2
             ELSE 3
         END, name ASC;
```

---

## 6. Subqueries & CTEs (Including Recursive CTEs)

### Subquery Types
1. **Scalar Subquery:** Returns 1 row, 1 column (`WHERE salary > (SELECT AVG(salary) FROM employees)`).
2. **Multi-Row Subquery:** Uses `IN`, `ANY` (at least one satisfies), `ALL` (every row satisfies; e.g., `salary >= ALL (...)` finds max).
3. **Derived Table (Inline View):** Subquery in `FROM (...) AS t` (must have an alias).
4. **Correlated Subquery:** Inner query references a column from the outer query (runs logically per outer row).

### `IN` vs `EXISTS`
| Aspect | `IN` | `EXISTS` |
| :--- | :--- | :--- |
| **Mechanism** | Evaluates inner query, compares values | Short-circuits (`TRUE` on first matching row) |
| **`NULL` Safety** | `NOT IN` breaks if inner query returns `NULL` | `NOT EXISTS` is **100% `NULL`-safe** |
| **Best When** | Inner result set is small | Outer table is smaller, or inner table is huge & indexed on join key |

```sql
-- Correlated EXISTS: Departments with at least one employee earning > 100k
SELECT d.dept_id, d.dept_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.dept_id = d.dept_id
      AND e.salary > 100000
);
```

### CTEs (Common Table Expressions — `WITH` Clause)
A CTE defines a temporary named result set scoped to a single query.

> **How to Think: When to use a CTE**
> * Whenever you need **step-by-step pipeline thinking** (Step 1: filter/clean $\rightarrow$ Step 2: aggregate/rank $\rightarrow$ Step 3: join/filter final result).
> * Whenever you need to filter on the output of a **Window Function**.
> * To avoid repeating the same subquery multiple times.

```sql
-- Employees earning more than their department's average
WITH dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY dept_id
)
SELECT e.name, e.dept_id, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_sal;
```

### Recursive CTEs (`WITH RECURSIVE`)
A CTE that references itself. Always has **3 mandatory parts**:
1. **Anchor Member:** Base query (starting rows).
2. **`UNION ALL`:** Connects base and recursive iterations.
3. **Recursive Member + Termination Condition:** Joins back to the CTE until 0 new rows are produced.

> **How to Think: When to reach for `WITH RECURSIVE`**
> * **Unknown depth hierarchies:** Org charts (CEO $\rightarrow$ all subordinates), category trees, bill of materials.
> * **Series generation:** Generating missing calendar dates or numbers `1..N`.
> * **Graph traversal / Cycle detection:** Detecting circular loops in manager/dependency chains.

```sql
-- 1. Generate numbers 1 to 5
WITH RECURSIVE nums AS (
    SELECT 1 AS n             -- Anchor
    UNION ALL
    SELECT n + 1 FROM nums    -- Recursive step
    WHERE n < 5               -- Termination
)
SELECT * FROM nums;

-- 2. Org Hierarchy (Employee -> Management Chain) + Cycle Detection (PostgreSQL)
WITH RECURSIVE org_tree AS (
    SELECT emp_id, manager_id, 1 AS depth, ARRAY[emp_id] AS path, FALSE AS is_cycle
    FROM employees
    WHERE manager_id IS NOT NULL
    UNION ALL
    SELECT e.emp_id, e.manager_id, ot.depth + 1, ot.path || e.emp_id, e.emp_id = ANY(ot.path)
    FROM employees e
    JOIN org_tree ot ON e.emp_id = ot.manager_id
    WHERE NOT ot.is_cycle
)
SELECT emp_id, path FROM org_tree WHERE is_cycle = TRUE;
```

---

## 7. Window Functions (Analytical SQL)

### How to Think: `GROUP BY` vs. Window Functions
Ask yourself one question before writing the query:
* **Do I want 1 summary row per group?** $\rightarrow$ Use `GROUP BY`.
* **Do I need to keep every individual row AND also show a group metric, rank, running total, or previous row's value alongside it?** $\rightarrow$ Use a **Window Function**.

### Syntax Anatomy
```sql
<window_function>(expr) OVER (
    [PARTITION BY col1, ...]       -- Divides rows into independent groups (optional)
    [ORDER BY col2 ASC|DESC, ...]  -- Defines sequence within each partition (optional)
    [ROWS | RANGE frame_clause]    -- Defines sliding subset of rows (optional)
)
```

### The 4 Categories of Window Functions

#### 1. Ranking Functions (Order matters; ties behave differently)
| Value | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` | `NTILE(2)` |
| :---: | :---: | :---: | :---: | :---: |
| 9000 | 1 | 1 | 1 | 1 |
| 9000 | 2 | 1 | 1 | 1 |
| 8000 | 3 | 3 *(skips 2)* | 2 *(no skip)* | 2 |
| 7000 | 4 | 4 | 3 | 2 |

* **When to use `ROW_NUMBER()`:** Deduplication, deterministic top-1 pick (add tie-breaker in `ORDER BY`), Gaps & Islands.
* **When to use `DENSE_RANK()`:** *"Top 3 highest salaries per department"* (handles ties without skipping ranks).
* **When to use `NTILE(n)`:** Quartiles (`NTILE(4)`), deciles, dividing users into equal buckets.

#### 2. Aggregate Window Functions
`SUM()`, `AVG()`, `COUNT()`, `MIN()`, `MAX()` with `OVER(...)`.
* **Without `ORDER BY`:** Computes total across the entire partition (e.g., `salary / SUM(salary) OVER (PARTITION BY dept_id)` for % share of dept payroll).
* **With `ORDER BY`:** Computes a **running** aggregate up to the current row.

#### 3. Value / Navigation Functions
| Function | What it Fetches | Watch Out |
| :--- | :--- | :--- |
| `LAG(col, offset, default)` | Value from `offset` rows **before** current | Default `offset = 1`, `default = NULL` |
| `LEAD(col, offset, default)` | Value from `offset` rows **after** current | Great for "time until next event" |
| `FIRST_VALUE(col)` | First value in the current window frame | Works as expected with default frame |
| `LAST_VALUE(col)` | Last value in the current window frame | **TRAP:** Default frame ends at `CURRENT ROW`! Must add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| `NTH_VALUE(col, n)` | N-th value in the frame | Also requires full frame if `n` is ahead of current row |

#### 4. Statistical / Distribution Functions
* `PERCENT_RANK()`: Relative rank `(rank - 1) / (total_rows - 1)` $\in [0, 1]$.
* `CUME_DIST()`: Cumulative distribution — fraction of rows with value $\le$ current row $\in (0, 1]$.

### Window Frame Clause: `ROWS` vs `RANGE`
When `ORDER BY` is present inside `OVER()`, the **default frame** is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.
* **`ROWS`**: Counts **physical rows** (predictable; ties are processed one row at a time).
* **`RANGE`**: Groups by **logical `ORDER BY` values** (if two rows have the same date/salary, `RANGE` lumps both ties into the same running sum; also supports time intervals like `INTERVAL '6 days' PRECEDING`).

### 5 Classic Interview Patterns (With Thought Process)

#### Pattern A: Top-N per Group
*Thought process:* "Top 3 per department" $\rightarrow$ Partition by `dept_id`, order by `salary DESC`, assign `DENSE_RANK()`, wrap in CTE, filter `rnk <= 3`.
```sql
WITH ranked AS (
    SELECT emp_id, name, dept_id, salary,
           DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT emp_id, name, dept_id, salary
FROM ranked
WHERE rnk <= 3;
```

#### Pattern B: Running Total & 7-Day Moving Average
*Thought process:* Cumulative sum = `UNBOUNDED PRECEDING AND CURRENT ROW`. Sliding window = `6 PRECEDING AND CURRENT ROW` (aggregate daily first if multiple orders occur per day!).
```sql
WITH daily_sales AS (
    SELECT DATE(order_time) AS day, SUM(amount) AS rev
    FROM orders
    GROUP BY DATE(order_time)
)
SELECT day,
       rev,
       SUM(rev) OVER (ORDER BY day ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
       AVG(rev) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)         AS moving_avg_7d
FROM daily_sales;
```

#### Pattern C: Row-to-Row Comparison (MoM Growth / Strictly Increasing)
*Thought process:* Comparing a row with the previous chronological row $\rightarrow$ `LAG()`.
```sql
-- Employees whose latest salary increased from their previous record
WITH hist AS (
    SELECT emp_id, change_date, salary,
           LAG(salary) OVER (PARTITION BY emp_id ORDER BY change_date) AS prev_salary
    FROM salary_history
)
SELECT emp_id, change_date, salary, (salary - prev_salary) AS raise_amt
FROM hist
WHERE salary > prev_salary;
```

#### Pattern D: Gaps & Islands (Consecutive Login Streaks)
*Thought process:* If dates increase by +1 day each row and `ROW_NUMBER()` also increases by +1 each row, then **`login_date - ROW_NUMBER()` stays CONSTANT for every consecutive streak**! *(Always deduplicate `(user_id, login_date)` first).*
```sql
WITH distinct_logins AS (
    SELECT DISTINCT user_id, login_date FROM logins
),
islands AS (
    SELECT user_id,
           login_date,
           login_date - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) * INTERVAL '1 day') AS grp
    FROM distinct_logins
)
SELECT user_id,
       MIN(login_date) AS streak_start,
       MAX(login_date) AS streak_end,
       COUNT(*)        AS consecutive_days
FROM islands
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

#### Pattern E: Deduplicating Rows (Keep Latest/First Record)
*Thought process:* Assign `ROW_NUMBER()` partitioned by the duplicate columns, ordered by what you want to keep (`id ASC` or `updated_at DESC`), and delete everything with `rn > 1`.
```sql
-- Portable approach (PostgreSQL / SQL Server / MySQL 8+)
WITH dupes AS (
    SELECT emp_id,
           ROW_NUMBER() OVER (PARTITION BY name, dept_id, salary ORDER BY emp_id ASC) AS rn
    FROM employees
)
DELETE FROM employees
WHERE emp_id IN (SELECT emp_id FROM dupes WHERE rn > 1);
```

---

## 8. Views, Stored Procedures, Functions & Triggers

### Normal View vs. Materialized View
| Feature | Normal View | Materialized View |
| :--- | :--- | :--- |
| **Stores Data?** | No (virtual; runs query on every read) | **Yes** (precomputed on disk) |
| **Freshness** | Always real-time | Stale until `REFRESH MATERIALIZED VIEW` |
| **Indexable?** | No | **Yes** |
| **DML Updates?** | Only on **Simple Views** (single table, no `JOIN`/`GROUP BY`/`DISTINCT`) | Read-only (refresh to update) |
| **Best Use Case** | Security, abstraction, hiding joins | Heavy reporting dashboards & analytics |

### Functions vs. Stored Procedures vs. Triggers
| Feature | Function (UDF) | Stored Procedure | Trigger |
| :--- | :--- | :--- | :--- |
| **Execution** | Called inside `SELECT`/`WHERE` | Called explicitly (`CALL proc()`) | Fires **automatically** on `INSERT`/`UPDATE`/`DELETE` |
| **Returns Value?** | Mandatory | Optional (`OUT` params / result sets) | None |
| **Transactions (`COMMIT`)** | Not allowed | Allowed | Not allowed |
| **Best For** | Pure reusable calculations | Multi-step business workflows | Audit logs (`OLD` vs `NEW`), invariant checks |

```sql
-- Audit Trigger Example (MySQL style)
CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary <> NEW.salary THEN
        INSERT INTO salary_audit(emp_id, old_sal, new_sal, changed_at)
        VALUES (OLD.emp_id, OLD.salary, NEW.salary, CURRENT_TIMESTAMP);
    END IF;
END;
```

---

## 9. Indexing & Query Optimization

### Index Internals & Classifications
An index is an auxiliary data structure (typically a **B+ Tree**) that turns an $O(N)$ Full Table Scan into an $O(\log N)$ lookup at the cost of extra disk space and slower writes (`INSERT`/`UPDATE`/`DELETE`).

* **B+ Tree Index (Default):** Balanced tree; leaf nodes hold keys/pointers and are linked sequentially. Supports `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, `GROUP BY`, prefix `LIKE 'abc%'`.
* **Hash Index:** $O(1)$ average lookup for exact equality (`=`) **only**. Cannot do range queries or sorting.

> **Clustered vs. Primary Index (Two Different Axes!):**
> * **Physical Storage Axis:** **Clustered** defines the physical row order on disk (leaf nodes *are* the data; only 1 per table). **Non-Clustered** is a separate tree whose leaves point to table rows (many allowed).
> * **Key Purpose Axis:** **Primary** is built on the Primary Key (usually clustered, e.g., MySQL InnoDB). **Secondary** is built on non-PK columns (usually non-clustered).

### Composite Indexes & Covering Indexes
* **Leftmost Prefix Rule:** An index on `(a, b, c)` accelerates queries filtering on `(a)`, `(a, b)`, or `(a, b, c)`, but **NOT** `(b)` or `(c)` alone. Put equality columns (`=`) before range columns (`>`, `BETWEEN`).
* **Covering Index (Index-Only Scan):** An index containing all columns referenced in `WHERE` and `SELECT` — the DB answers the query directly from the index without touching the main table.

### When NOT to Index
* Tiny tables (full scan is faster than tree traversal).
* Low-cardinality columns (`gender`, `is_active` where 90% of rows match).
* Write-heavy/append-only columns rarely used in lookups.

### Why Indexes Fail (Non-Sargable Queries)
A predicate is **SARGable** (Search ARGument-able) if the engine can use an index seek.

| Anti-Pattern (Breaks Index) | Optimized Rewrite (Uses Index) |
| :--- | :--- |
| `WHERE YEAR(created_at) = 2025` | `WHERE created_at >= '2025-01-01' AND created_at < '2026-01-01'` |
| `WHERE UPPER(email) = 'A@B.COM'` | Store normalized lowercase, or create a functional index `ON users(UPPER(email))` |
| `WHERE salary + 500 > 50000` | `WHERE salary > 49500` |
| `WHERE name LIKE '%ankit%'` | Leading `%` breaks B+ Tree; use Full-Text Search / Trigram index |
| `WHERE user_id = '105'` *(int col vs string)* | `WHERE user_id = 105` (match exact column type) |

### Query Execution Plans (`EXPLAIN ANALYZE`) & Join Algorithms
Run `EXPLAIN ANALYZE <query>` to inspect **actual rows vs estimated rows**, **Seq Scan (Full Table Scan)** vs **Index Scan**, and **Join Algorithms**:

| Join Algorithm | How It Works | Best Used When |
| :--- | :--- | :--- |
| **Nested Loop Join** | For each row in outer table, look up inner table | One table is small + inner join key is **indexed** |
| **Hash Join** | Build hash table on smaller table; probe with larger table | Both tables are large, **equality (`=`)** join, no index |
| **Sort-Merge Join** | Sort both tables on join key and merge linearly | Data already sorted/indexed, or **range** joins (`<`, `>`) |

### Efficient Pagination & Large Tables
`OFFSET 100000 LIMIT 20` forces the DB to scan and discard 100,000 rows. Use **Keyset (Seek) Pagination** instead:

```sql
-- Slow on deep pages:
SELECT * FROM orders ORDER BY order_id LIMIT 20 OFFSET 100000;

-- Fast O(log N) Keyset Pagination:
SELECT order_id, customer_id, amount
FROM orders
WHERE order_id > 984210 -- last_seen_id from previous page
ORDER BY order_id ASC
LIMIT 20;
```

**Checklist for Optimizing Slow Queries:**
1. Inspect `EXPLAIN ANALYZE` for full scans and bad row estimates.
2. Add composite/covering indexes matching `WHERE` + `JOIN` + `ORDER BY`.
3. Avoid `SELECT *` (reduces disk I/O and enables index-only scans).
4. Filter large tables early (push predicates into `WHERE` before joining).
5. For billion-row log/event tables: **Partition** by date range (`PARTITION BY RANGE (created_at)`) and maintain **pre-aggregated** daily/hourly summary tables.

---

## 10. Transactions, Isolation & Concurrency

### ACID Properties
* **Atomicity:** All operations succeed or all roll back (all-or-nothing).
* **Consistency:** Constraints (PK, FK, `CHECK`, business invariants) remain valid before and after.
* **Isolation:** Concurrent transactions don't corrupt each other's view of data.
* **Durability:** Committed changes survive crashes (enforced via **WAL — Write-Ahead Logging** + periodic **Checkpoints**).

### Concurrency Anomalies & SQL Isolation Levels
* **Dirty Read:** Reading uncommitted data from a transaction that later rolls back.
* **Non-Repeatable Read:** Re-reading the *same row* in one transaction yields a different value because another transaction updated & committed it.
* **Phantom Read:** Re-running a *range query* returns newly inserted/deleted rows from another committed transaction.

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Read Uncommitted** | Allowed | Allowed | Allowed | Rarely used |
| **Read Committed** | Prevented | Allowed | Allowed | Default in PostgreSQL & Oracle |
| **Repeatable Read** | Prevented | Prevented | Allowed* | Default in MySQL InnoDB (*InnoDB/PG snapshot prevents most phantoms) |
| **Serializable** | Prevented | Prevented | Prevented | Highest safety, lowest throughput |

### MVCC (Multi-Version Concurrency Control)
Readers do **not** block writers, and writers do **not** block readers. Each transaction reads a consistent snapshot:
* **MySQL (InnoDB):** Stores old row versions in **Undo Logs**.
* **PostgreSQL:** Stores multiple row versions inline with `xmin`/`xmax` metadata (cleaned up by `VACUUM`).

### Handling Concurrent Writes (Preventing Double Booking / Lost Updates)

#### 1. Pessimistic Locking (`SELECT ... FOR UPDATE`)
*Use when:* High contention (banking transfers, ticket/seat booking, inventory deduction). Locks the row until `COMMIT`/`ROLLBACK`.

```sql
BEGIN;

SELECT status
FROM seats
WHERE seat_id = 101
FOR UPDATE; -- Acquires Exclusive Row Lock; concurrent transactions wait

-- Application verifies status = 'AVAILABLE', then:
UPDATE seats SET status = 'BOOKED' WHERE seat_id = 101;
INSERT INTO bookings (seat_id, user_id) VALUES (101, 42);

COMMIT;
```

#### 2. Optimistic Concurrency Control (`version` Column)
*Use when:* Read-heavy, low contention (avoid holding DB locks across user think-time).

```sql
-- Read: SELECT seat_id, status, version FROM seats WHERE seat_id = 101; (returns version = 5)

UPDATE seats
SET status = 'BOOKED', version = version + 1
WHERE seat_id = 101
  AND status = 'AVAILABLE'
  AND version = 5;

-- If affected_rows = 0 -> Conflict detected -> Retry or notify user
```

---

## 11. Problem-Solving Playbook (How to Approach Any SQL Problem)

### 5-Step Mental Framework for Unseen Queries
1. **Define the output grain:** What does **1 row** in the final output represent? (e.g., 1 user, 1 department, 1 user-day).
2. **Identify tables & join cardinality:** Sketch `1:1`, `1:N`, or `M:N` relationships so you don't accidentally multiply sums via fan-out joins.
3. **Decide: Collapse or Preserve?**
   * Collapse to group level $\rightarrow$ `GROUP BY`.
   * Preserve every row while computing across a group $\rightarrow$ **Window Function**.
4. **Check for traps:** `NULL`s in `AVG`/`NOT IN`, ties in ranking (`RANK` vs `DENSE_RANK` vs `ROW_NUMBER`), `LEFT JOIN` filters placed in `WHERE` vs `ON`, duplicate rows before streak math.
5. **Structure with CTEs:** Break complex logic into 2–3 clean named CTEs instead of deeply nested subqueries.

### Pattern Recognition Cheat Sheet
| If the Problem Asks For... | Reach For This Tool | Key Pattern |
| :--- | :--- | :--- |
| **"Top N per category/group"** | CTE + `DENSE_RANK()` | `OVER (PARTITION BY grp ORDER BY val DESC)` $\rightarrow$ `WHERE rnk <= N` |
| **"Find items that NEVER / have NO..."** | Anti-Join or `NOT EXISTS` | `LEFT JOIN child ON ... WHERE child.id IS NULL` |
| **"Compare current row with previous/next"** | `LAG()` / `LEAD()` | `val - LAG(val) OVER (PARTITION BY id ORDER BY dt)` |
| **"Running total / Cumulative sum"** | Aggregate Window | `SUM(val) OVER (ORDER BY dt ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` |
| **"7-day / N-period moving average"** | Window Frame | Aggregate per day first, then `AVG(rev) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` |
| **"Consecutive days / Streaks"** | Gaps & Islands | Dedupe dates $\rightarrow$ `date - ROW_NUMBER()` = constant group key |
| **"Percentage of total / Share of dept"** | Aggregate Window | `val * 100.0 / SUM(val) OVER (PARTITION BY dept_id)` |
| **"Pivot rows into columns / Multiple counts"** | Conditional Aggregation | `SUM(CASE WHEN cond THEN 1 ELSE 0 END)` + `GROUP BY` |
| **"Remove duplicates (keep one)"** | `ROW_NUMBER()` | Partition by duplicate cols, delete where `rn > 1` |
| **"Compare rows within the same table"** | Self Join | `JOIN t t2 ON t1.grp = t2.grp AND t1.id < t2.id` |
| **"Org chart / Tree depth / Missing dates"** | `WITH RECURSIVE` | Anchor query `UNION ALL` recursive join + stop condition |
| **"Prevent race conditions / Double spend"** | Row Lock / Versioning | `SELECT ... FOR UPDATE` inside a transaction or `WHERE version = X` |                    