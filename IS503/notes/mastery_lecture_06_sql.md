# IS 503 Lecture 6 — SQL walkthrough

This is a five-unit review organized around the syllabus and textbook. The exact titles and topic boundaries of the five Lecture 6 recordings could not be verified.

```mermaid
flowchart LR
    A["Define tables and constraints"] --> B["Retrieve rows from one table"]
    B --> C["Join tables and use subqueries"]
    C --> D["Group rows and compute totals"]
    D --> E["Reuse queries and change data"]
```

The main skill is translating a request into a result with the right **row meaning**. Decide what one output row represents before choosing clauses. For example, an employee listing starts at one row per employee. A department report may need one output row per department, including departments with zero employees.

Use the same two tables throughout. A primary key identifies each row. A foreign key records which department an employee belongs to. Here, it may be NULL for an employee without a department.

| Department ID | Department name |
| --- | --- |
| 10 | Sales |
| 20 | IT |
| 30 | HR |

| Employee ID | Employee name | Department ID | Salary |
| --- | --- | --- | --- |
| 1 | Ada | 10 | 60000 |
| 2 | Bora | 10 | 45000 |
| 3 | Cem | 20 | 70000 |
| 4 | Deniz | NULL | 50000 |

## 1. Define the tables and protect their data

```sql
CREATE TABLE Department (
    dept_id INTEGER PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL
);

CREATE TABLE Employee (
    emp_id INTEGER PRIMARY KEY,
    emp_name VARCHAR(50) NOT NULL,
    dept_id INTEGER REFERENCES Department (dept_id) ON DELETE SET NULL,
    salary DECIMAL(10, 2) NOT NULL CHECK (salary >= 0)
);
```

- `PRIMARY KEY` uniquely identifies each row and disallows NULL key values. `UNIQUE` declares another uniqueness rule. Use `NOT NULL` as well if the value must be present.
- The foreign key accepts department 10 and rejects an ID with no matching department. The nullable column also accepts NULL. Deleting Sales clears Ada’s and Bora’s department IDs. With `ON DELETE CASCADE`, deleting Sales would delete those employee rows.
- `CHECK (salary >= 0)` rejects a negative salary, while `NOT NULL` requires a salary value. A `DEFAULT` supplies a value when the column is omitted on insert or the statement explicitly requests the default.
- `CREATE`, `ALTER`, and `DROP` define, change, and remove schema objects.

## 2. Read one table

Find employees earning strictly more than 50,000, highest salary first.

```sql
SELECT emp_name, salary
FROM Employee
WHERE salary > 50000
ORDER BY salary DESC;
```

Start with `FROM` to find the source rows. `WHERE` keeps Ada and Cem. `SELECT` chooses the two output columns. `ORDER BY` puts Cem first. Deniz earns exactly 50,000, so the strict comparison excludes that row.

**Other tools.** `LIKE 'A%'` matches text starting with A. In a pattern, `%` matches zero or more characters and `_` matches one. `IS NULL` tests for NULL. SQL permits repeated result rows by default, so use `DISTINCT` when duplicates should collapse. `UNION` removes duplicates, `UNION ALL` keeps them, `INTERSECT` keeps shared rows, and `EXCEPT` expresses set difference.

## 3. Combine tables and ask about matches

List departments alongside their employees, preserving departments without employees.

```sql
SELECT d.dept_name, e.emp_name
FROM Department AS d
LEFT JOIN Employee AS e ON e.dept_id = d.dept_id
ORDER BY d.dept_id, e.emp_id;
```

The result contains `(Sales, Ada)`, `(Sales, Bora)`, `(IT, Cem)`, and `(HR, NULL)`. HR survives because it is on the left. Deniz has no matching department and appears in neither the inner-join nor the left-join form of this department-first query. An inner join would also drop HR. Joining can create several rows for one department, as Sales shows.

To find departments without employees, use a correlated subquery. The inner `WHERE` looks for an employee belonging to the current outer department. `NOT EXISTS` keeps the department when that search returns zero rows.

```sql
SELECT d.dept_name
FROM Department AS d
WHERE NOT EXISTS (
    SELECT 1
    FROM Employee AS e
    WHERE e.dept_id = d.dept_id
);
```

The result is HR. Deniz's NULL department ID contributes no matching row because the equality comparison evaluates to UNKNOWN. A `NOT IN` subquery returning that NULL would yield UNKNOWN for HR as well, filtering HR out. `IN` tests membership. `ANY` is true if at least one comparison is true, and `ALL` is true if every comparison is true. On an empty subquery, `ANY` is false and `ALL` is true.

## 4. Summarize groups

Count employees earning more than 50,000 per department, including zero counts.

```sql
SELECT d.dept_name, COUNT(e.emp_id) AS high_earners
FROM Department AS d
LEFT JOIN Employee AS e
    ON e.dept_id = d.dept_id
   AND e.salary > 50000
GROUP BY d.dept_id, d.dept_name
ORDER BY d.dept_id;
```

The result is Sales 1, IT 1, and HR 0. The salary condition in `ON` decides which employees match while retaining every department. An unmatched department has one joined row with a NULL employee ID. `COUNT(e.emp_id)` ignores it. `COUNT(*)` would count that row.

- `WHERE` filters individual rows before grouping. A right-side condition like `WHERE e.salary > 50000` would discard the NULL-extended row for HR.
- `GROUP BY` sets the output grain, here one row per department. `HAVING COUNT(e.emp_id) >= 1` would then keep Sales and IT.
- `SUM`, `AVG`, `MIN`, and `MAX` ignore NULL inputs. `COUNT(*)` counts rows, `COUNT(column)` counts non-NULL values, and `COUNT(DISTINCT column)` counts distinct non-NULL values.
- For these examples, reason through `FROM / JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY`. This describes clause semantics and is independent of the database's execution plan.

## 5. Reuse a query and change data

A regular view gives a query a name and exposes it like a table.

```sql
CREATE VIEW SalesEmployees AS
SELECT emp_id, emp_name, salary
FROM Employee
WHERE dept_id = 10;
```

The view currently shows Ada and Bora. A grouped view could show only one salary total for Sales. Editing that total would leave the database without a rule that identifies which individual salaries to change. A trigger, if covered in your recording, responds automatically to a declared event such as an update, with an action and optionally a condition. `CASE` returns a value based on conditions. `WITH` names a query result for the current statement.

```sql
UPDATE Employee
SET salary = salary + 1000
WHERE emp_id = 2;
```

This gives Bora a raise and the new salary appears when the view is queried. `INSERT` adds rows, `UPDATE` changes matching rows, and `DELETE` removes matching rows. Omitting the `WHERE` in an `UPDATE` or `DELETE` targets every row.

## Sources

- Course terminology and topic order. [IS 503 syllabus](../syllabus.md)
- Basic and advanced SQL topics. [Elmasri and Navathe, Fundamentals of Database Systems](https://www.pearson.com/en-us/pearsonplus/p/9780137502523) · [Advanced SQL chapter text](https://timoday.edu.vn/wp-content/uploads/2020/06/Ramez-Elmasri-Shamkant-B.-Navathe-Fundamentals-of-Database-Systems-Pearson-2015.pdf#page=238)
