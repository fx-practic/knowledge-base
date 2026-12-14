# MariaDB — SQL learning notes

# SQL: WRITTEN ORDER ≠ LOGICAL PROCESSING ORDER

| Step | Written order | Logical processing order |
|---:|---|---|
| 1 | **SELECT** | **FROM** |
| 2 | **FROM** | **WHERE** |
| 3 | **WHERE** | **GROUP BY** |
| 4 | **GROUP BY** | **HAVING** |
| 5 | **HAVING** | **SELECT** |
| 6 | **ORDER BY** | **ORDER BY** |

**JOIN is part of FROM. Aggregate functions such as AVG() and COUNT() operate on the groups formed by GROUP BY, even though they are written in SELECT before GROUP BY.**

DISTINCT is applied to the selected result; LIMIT restricts the final result after sorting, if specified.

**PHYSICAL EXECUTION ORDER IS DETERMINED BY THE DATABASE OPTIMISER.** The table above describes the simplified logical semantics, not the physical execution plan.

## Contents

1. [Statement syntax](#1-statement-syntax)
2. [Expressions and subqueries](#2-expressions-and-subqueries)
3. [Table expressions and table references](#3-table-expressions-and-table-references)
4. [Updatable and non-updatable sources](#4-updatable-and-non-updatable-sources)
5. [Query execution](#5-query-execution)
6. [GROUP BY](#6-group-by)
7. [Table aliases](#7-table-aliases)

## 1. Statement syntax

**Notation:** `[]` optional; `|` alternatives; `...` repetition or abbreviation. These are principal MariaDB syntax templates, not exhaustive grammar. Check your server version with `SELECT VERSION();`.

### SELECT

```sql
[WITH cte_name AS (query) [, another_cte AS (query), ...]]
SELECT [ALL | DISTINCT] expression1, expression2, ...
[FROM table_reference [, table_reference] ...]
[WHERE condition]
[GROUP BY expression1, expression2, ...]
[HAVING condition]
[ORDER BY expression1 [ASC | DESC], ...]
[LIMIT row_count [OFFSET offset]];
```

A table reference can include joins. Examples:

```sql
FROM table1, table2, table3

FROM table1
JOIN table2 ON condition
JOIN table3 ON condition
```

| Element | Purpose |
|---|---|
| SELECT | Result expressions |
| DISTINCT | Remove duplicate result rows |
| FROM / JOIN | Sources and combinations |
| WHERE | Filter rows |
| GROUP BY | Form groups |
| HAVING | Filter groups |
| ORDER BY | Sort results |
| LIMIT / OFFSET | Limit / skip rows |

Alternative: `LIMIT offset, row_count`. MariaDB 10.6+ also supports SQL-standard OFFSET/FETCH syntax.

### WITH — Common Table Expression (CTE)

```sql
WITH cte_name AS (query)
     [, another_cte AS (query), ...]
SELECT ...;
```

**After `AS`, a query in parentheses is required. A table name alone is not allowed.**

Incorrect: `WITH p AS Patient`.

**Example 1 — one CTE:**

```sql
WITH AdultPatients AS (
    SELECT * FROM Patient WHERE Age >= 18
)
SELECT * FROM AdultPatients;
```

**Example 2 — multiple CTEs:**

```sql
WITH p AS (SELECT * FROM Patient),
     d AS (SELECT * FROM Drug)
SELECT * FROM p, d;
```

A CTE is a named query result available only within the current statement. For simply shortening a table name, use a table alias instead:

```sql
SELECT * FROM Patient AS p;
```

### UPDATE

Single table:

```sql
UPDATE [LOW_PRIORITY] [IGNORE] table_name
SET column1 = expression1, column2 = expression2, ...
[WHERE condition]
[ORDER BY ...]
[LIMIT row_count];
```

Joined or comma-separated tables:

```sql
UPDATE table1 JOIN table2 ON condition
SET table1.column1 = expression1
[WHERE condition];

UPDATE table1, table2
SET table1.column1 = expression1
WHERE table1.key_column = table2.key_column
  AND other_condition;
```

With subquery:

```sql
UPDATE Prescription
SET Notes = 'Review required'
WHERE DrugID IN (
    SELECT DrugID FROM Drug WHERE DrugName = 'Ibuprofen'
);
```

- The same assignment expressions are applied to matching rows, but results can differ (e.g. `SET Salary = Salary * 1.10`).
- Zero, one or many rows can be affected. Without WHERE, an unrestricted single-table UPDATE targets all rows.
- MariaDB permits multiple writable target tables. ORDER BY and LIMIT are supported in multi-table UPDATE from 10.3.2; WITH before UPDATE requires 12.3+.

### ALTER TABLE and MODIFY COLUMN

```sql
ALTER TABLE [IF EXISTS] table_name
    action [, action] ...;
```

| Action | Syntax |
|---|---|
| Add column | `ADD [COLUMN] [IF NOT EXISTS] name definition [FIRST \| AFTER other_column]` |
| Drop column | `DROP [COLUMN] [IF EXISTS] name` |
| Modify column | `MODIFY [COLUMN] [IF EXISTS] name definition [FIRST \| AFTER other_column]` |
| Rename and redefine | `CHANGE [COLUMN] old_name new_name definition` |
| Rename column | `RENAME COLUMN old_name TO new_name` |
| Set default | `ALTER [COLUMN] name SET DEFAULT value` |
| Drop default | `ALTER [COLUMN] name DROP DEFAULT` |
| Add primary key | `ADD PRIMARY KEY (column1, ...)` |
| Add foreign key | `ADD [CONSTRAINT name] FOREIGN KEY (column1, ...) REFERENCES other_table (column1, ...)` |
| Add check | `ADD CONSTRAINT name CHECK (condition)` |
| Drop primary key | `DROP PRIMARY KEY` |
| Drop foreign key | `DROP FOREIGN KEY constraint_name` |
| Drop constraint | `DROP CONSTRAINT constraint_name` |
| Rename table | `RENAME [TO] new_name` |

```sql
ALTER TABLE Students
MODIFY COLUMN StudentName VARCHAR(100) NOT NULL;
```

MODIFY is an ALTER TABLE action, not a standalone statement. Restate column attributes you want to retain. SELECT and UPDATE work with data; ALTER TABLE and MODIFY change structure.

### Other assessment statements

```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...), (value1, value2, ...);

INSERT INTO table1 (column1, column2)
SELECT column1, column2 FROM table2
[WHERE condition];

DELETE FROM table_name
[WHERE condition]
[ORDER BY ...]
[LIMIT row_count];

CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    PRIMARY KEY (column1),
    FOREIGN KEY (column2) REFERENCES other_table(column)
);

DROP TABLE [IF EXISTS] table_name;
```

## 2. Expressions and subqueries

**Result shape and construction method are different things.** A subquery is a nested query, not a separate result type. These categories describe the shape or role of an input/result, not storage types such as INT, VARCHAR or DATE.

| Shape / role | Ordinary construction | Using a subquery |
|---|---|---|
| Scalar (one value) | `25`, `Salary * 2`, `ROUND(Salary, 2)` | `(SELECT MAX(Salary) FROM Employee)` |
| Predicate (truth value) | `Salary > 25`, `Salary IS NULL` | `EXISTS (SELECT ...)`, `Salary > (SELECT ...)` |
| Row (tuple) | `(DepartmentID, JobID)` | `(SELECT DepartmentID, JobID FROM Employee WHERE ID = 1)` |
| Column (one-column collection) | `(10, 20, 30)` in IN | `(SELECT DrugID FROM Drug)` |
| Table (rows and columns) | Table, JOIN, VIEW, VALUES | `(SELECT * FROM Drug) AS d` |

A predicate is a truth-valued scalar expression (TRUE, FALSE, UNKNOWN; in MariaDB, 1, 0, NULL). A value list in IN is not a general-purpose column variable.

### Can a subquery replace every expression of the same shape?

**No.** The surrounding syntax must accept a subquery as well as the required shape.

| Shape | Where subqueries are allowed | Where they are not interchangeable |
|---|---|---|
| Scalar | SELECT expressions, UPDATE SET values, WHERE comparisons, function arguments accepting general expressions | Literal-only positions such as LIMIT; identifiers such as table and column names |
| Predicate | WHERE, HAVING, JOIN ON; scalar contexts accepting truth values | CHECK constraints do not allow subqueries |
| Row | Row comparisons and row IN predicates with matching column counts | Ordinary single-value assignment or single-value function arguments |
| Column | IN, NOT IN, comparison with ANY / SOME / ALL | A scalar context if more than one row is returned |
| Table | FROM and JOIN (as derived sources); query input for INSERT SELECT, CREATE TABLE AS SELECT, CREATE VIEW AS SELECT and CTEs | A scalar position or a direct writable target merely because it returns rows |

**Predicate subquery:** MariaDB does not define this as a separate result shape. A predicate can contain a subquery, or a scalar subquery can return a truth value.

```sql
WHERE EXISTS (SELECT 1 FROM Drug WHERE DrugName = 'Ibuprofen')
WHERE (SELECT COUNT(*) > 0 FROM Drug)
```

**Row subquery:** valid when the number of columns matches. A single-row comparison must not return more than one row.

```sql
WHERE (DepartmentID, JobID) = (
    SELECT DepartmentID, JobID FROM Employee WHERE ID = 1
)

WHERE (DepartmentID, JobID) IN (
    SELECT DepartmentID, JobID FROM Employee WHERE Salary > 3000
)
```

**Column subquery:** may return zero, one or many rows. IN accepts one-column subqueries for scalar membership; row IN can accept multiple columns.

```sql
WHERE DrugID IN (SELECT DrugID FROM Drug)
```

**Scalar subquery:** exactly one column and at most one row. Zero rows produce NULL; multiple rows cause an error.

```sql
SET Salary = (SELECT MAX(Salary) FROM PayScale)
```

**Table subquery:** a query used as a table source normally requires parentheses and an alias.

```sql
FROM (SELECT * FROM Employee WHERE Salary > 25) AS e
```

Other restrictions exist, e.g. MariaDB does not support LIMIT directly in IN/ALL/ANY/SOME subqueries in documented versions. See the official subquery limitations reference below.

### WHERE predicates

| Predicate | Example |
|---|---|
| Comparison | `Age = 30`, `Age <> 30`, `Age >= 30` |
| Logical | `AND`, `OR`, `NOT` |
| Range | `Age BETWEEN 20 AND 40` |
| Pattern | `Name LIKE 'John%'` |
| Null | `Age IS NULL`, `Age IS NOT NULL` |
| Membership | `Age IN (20, 30, 40)`, `IN (SELECT ...)` |
| Existence | `EXISTS (SELECT ...)` |
| Quantified comparison | `> ANY (SELECT ...)`, `> ALL (SELECT ...)` |

## 3. Table expressions and table references

### Types of table-producing constructions

| Type | Example |
|---|---|
| Base or temporary table | `Employee` |
| View | `EmployeeView` |
| CTE reference | `cte_name` |
| Joined table | `Employee JOIN Department ON ...` |
| Derived table | `(SELECT * FROM Employee) AS e` |
| Table function | `JSON_TABLE(...) AS jt` (10.6+) |
| Table value constructor | `VALUES (1, 2), (3, 4)` (in supported query contexts) |

A comma-separated list of table references, e.g. `Employee, Department`, combines sources using cross-product semantics before filtering. JOIN forms include INNER, LEFT, RIGHT, CROSS, NATURAL and STRAIGHT_JOIN. Nested joins are possible. Derived queries can include grouping and set operations such as UNION, INTERSECT and EXCEPT.

**JOIN versus subquery:** JOIN combines table sources. SELECT is a query; it becomes a subquery when nested inside another query or statement. Both can provide a table-like result, but a JOIN is not itself a nested query.

### Where table references are accepted

```sql
SELECT ... FROM table_references

UPDATE table_references SET ...

DELETE target_table FROM table_references WHERE ...

DELETE FROM target_table USING table_references WHERE ...

table_reference JOIN table_reference ON condition
```

Other syntax accepts a query result rather than arbitrary table-reference syntax:

```sql
INSERT INTO target_table (...) SELECT ... FROM ...
CREATE TABLE target_table AS SELECT ... FROM ...
CREATE VIEW view_name AS SELECT ... FROM ...
WITH cte_name AS (SELECT ...) SELECT ... FROM cte_name
```

| Position | Expected input |
|---|---|
| SELECT, GROUP BY, ORDER BY | Value expressions (SELECT also permits wildcards) |
| SET column = | Assignment value |
| WHERE, ON, HAVING | Truth-valued expression |
| IN | Compatible value list or subquery |
| EXISTS | Subquery |
| FROM, JOIN, multi-table UPDATE/DELETE | Table references |
| LIMIT | Row count, not a general scalar expression |

## 4. Updatable and non-updatable sources

### Updatable

Base tables and qualifying views have stored rows and writable columns that MariaDB can modify. Filtering does not itself prevent updates.

```sql
UPDATE Employee e
JOIN Department d ON e.DepartmentID = d.ID
SET e.Salary = 25
WHERE d.Name = 'IT';
```

A JOIN does not have to be one-to-one. If several source rows match one target row, ensure the intended assignment value is unambiguous.

### Non-updatable

Derived tables and CTE results are not direct writable targets. Grouped or aggregated views and views involving DISTINCT or set operations may be non-updatable. Calculated columns cannot be assigned directly back to their source values.

```sql
SELECT DepartmentID, AVG(Salary) AS AvgSalary
FROM Employee
GROUP BY DepartmentID;
```

Assigning 25 to AvgSalary would not tell MariaDB which individual salaries to change. A derived source can still supply values or conditions to a writable target.

```sql
UPDATE Employee
SET Salary = 25
WHERE DepartmentID IN (
    SELECT ID FROM Department WHERE Name = 'IT'
);
```

Materialising a query result into a new table makes that new table writable, not the original sources. A view's updatability does not automatically imply insertability or deletability. Inspect `INFORMATION_SCHEMA.VIEWS.IS_UPDATABLE`.

## 5. Query execution

SQL is declarative: specify the desired result rather than the algorithm. The optimiser chooses an estimated efficient plan, not necessarily the fastest possible plan.

```sql
SELECT DepartmentID, COUNT(*) AS EmployeeCount
FROM Employee
WHERE IsActive = 1
GROUP BY DepartmentID
HAVING COUNT(*) > 5
ORDER BY EmployeeCount DESC;
```

| Order | Sequence |
|---|---|
| Written | SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY |
| Logical (simplified) | FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY |
| Physical | Determined by optimiser (indexes, join reordering, filter pushdown, etc.) |

Separate statements in a sequential script generally execute in their specified order. C# also supports declarative constructs such as LINQ.

## 6. GROUP BY

### Grouping column order

```sql
SELECT DepartmentID, JobTitle, COUNT(*) AS EmployeeCount
FROM Employee
GROUP BY DepartmentID, JobTitle;

SELECT DepartmentID, JobTitle, COUNT(*) AS EmployeeCount
FROM Employee
GROUP BY JobTitle, DepartmentID;
```

Both produce the same groups and counts, although plans may differ. Use ORDER BY to guarantee output ordering. Changing the grouping columns can change the result; their order also matters for ROLLUP subtotal hierarchy.

### Number of rows

Assume 100 employees across five departments, with unique EmployeeID.

| Query | Rows |
|---|---:|
| `SELECT Salary FROM Employee` | 100 |
| `SELECT SUM(Salary) FROM Employee` | 1 |
| `SELECT DepartmentID, SUM(Salary) FROM Employee GROUP BY DepartmentID` | 5 |
| `SELECT EmployeeID, SUM(Salary) FROM Employee GROUP BY EmployeeID` | 100 |

GROUP BY produces one row per group before HAVING or row limiting. Compared with ungrouped details it reduces or preserves row count; compared with a single aggregate it may increase it. Empty input gives zero ordinary groups, but an ungrouped aggregate gives one row (COUNT = 0; SUM/AVG = NULL), unless filtered or limited.

```sql
SELECT DepartmentID FROM Employee GROUP BY DepartmentID;
SELECT DISTINCT DepartmentID FROM Employee;
```

These return the same set of department IDs. GROUP BY can appear inside SELECT queries used by other statements, such as INSERT SELECT.

## 7. Table aliases

Declare an alias once per table reference; use it to qualify columns throughout the query.

```sql
SELECT s.StudentName, c.CourseName
FROM Students AS s
JOIN Courses c ON s.CourseID = c.CourseID
WHERE s.Age > 18;
```

AS is optional in MariaDB table aliases. Aliases are useful for self-joins and do not rename stored tables.

### Aliases after JOIN in UPDATE

```sql
UPDATE prescription pr
JOIN drug d ON d.drug_id = pr.drug_id
SET pr.quantity = 25
WHERE d.drug_name = 'Aspirin';
```

**The JOIN result does not automatically receive its own name or alias.** The aliases `pr` and `d` continue to refer to their original tables.

| Reference | Meaning |
|---|---|
| `pr.quantity` | Column of `prescription` |
| `d.drug_name` | Column of `drug` |

Columns from both tables are available after the JOIN. `pr` does not become an alias for the combined result; it remains an alias for `prescription`. The `SET` clause identifies which original table and column to update.

## Official MariaDB references

- [SELECT](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/select)
- [JOIN syntax](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/joins/join-syntax)
- [UPDATE](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/changing-deleting-data/update)
- [ALTER TABLE](https://mariadb.com/docs/server/reference/sql-statements/data-definition/alter/alter-table)
- [LIMIT](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/limit)
- [Subqueries](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/subqueries)
- [Scalar subqueries](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/subqueries/subqueries-scalar-subqueries)
- [Subquery limitations](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/subqueries/subquery-limitations)
- [Derived tables](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/subqueries/subqueries-in-a-from-clause-derived-tables)
- [Updatable views](https://mariadb.com/docs/server/server-usage/views/inserting-and-updating-with-views)
- [Table value constructors](https://mariadb.com/docs/server/reference/sql-structure/sql-language-structure/table-value-constructors)
