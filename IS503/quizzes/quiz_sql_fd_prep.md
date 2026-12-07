# IS 503 practice quiz — SQL and functional dependencies

The announced scope is **Lecture 6, SQL (all five parts)** and **Lecture 7, Part 1, Introduction to Functional Dependencies**. The five SQL part titles and exact coverage could not be verified, so the SQL review follows the course syllabus and the assigned textbook’s basic and advanced SQL topics. The FD review follows the local Part 1 transcript.

## 1. Ten-minute review

| Topic | What to know |
| --- | --- |
| Table definitions and constraints | `CREATE TABLE` defines column types and constraints. `PRIMARY KEY` requires unique, non-null key values. `FOREIGN KEY` links to a referenced key. `CHECK` rejects FALSE, so pair it with `NOT NULL` when a value is required. `DEFAULT` supplies a value when omitted or requested explicitly. |
| Schema changes and row changes | `ALTER TABLE` changes a definition. `DROP TABLE` removes the table definition and data. `INSERT`, `UPDATE`, and `DELETE` change rows. Without a `WHERE` clause, an `UPDATE` or `DELETE` targets all rows. On a parent delete, `CASCADE` deletes dependent rows and `SET NULL` clears the referencing key if allowed. |
| Basic retrieval and sets | Qualify ambiguous columns with aliases. In `LIKE`, `%` matches zero or more characters and `_` matches one. Ordinary `SELECT` can return duplicates. `DISTINCT` and `UNION` remove duplicate result rows. `UNION ALL` preserves them. `INTERSECT` keeps shared rows and `EXCEPT` returns left-side rows absent from the right. `ORDER BY` determines display order. |
| Joins and NULL | An inner join returns matches. A left join also preserves unmatched left rows with null-extended right columns. An `ON` condition controls matching. A `WHERE` condition filters the joined result and retains only TRUE. Use `IS NULL` to test for a null value. |
| Subqueries | `IN` tests membership. `EXISTS` tests whether the subquery returns any row. A correlated subquery refers to the outer row. `NOT EXISTS` expresses “there is no matching row.” A single NULL in a `NOT IN` subquery can turn a nonmatch into UNKNOWN. `ANY` needs at least one TRUE comparison and `ALL` needs every comparison to be TRUE for the overall test to be TRUE. On an empty result, `ANY` is FALSE and `ALL` is TRUE. |
| Aggregation | `WHERE` filters input rows, `GROUP BY` forms groups, and `HAVING` filters groups. `COUNT(*)` counts rows, `COUNT(column)` counts non-NULL values, and `COUNT(DISTINCT column)` counts distinct non-NULL values. `SUM`, `AVG`, `MIN`, and `MAX` ignore NULL inputs. Group selected nonaggregate columns for portable SQL. |
| Views and advanced constructs | A regular view exposes a stored query as a virtual table. A grouped aggregate view generally cannot be updated directly. A trigger follows event, condition, and action. An assertion is a database-wide constraint in standard SQL, with limited engine support. `CASE` returns a value conditionally. `WITH` names a query result for use within one statement. |
| Functional dependencies | `X → Y` means any two rows agreeing on all attributes in `X` must agree on all attributes in `Y` in every legal instance. A pair of rows can disprove an FD. Domain rules establish it. Repeating a project name on every assignment can cause insertion, update, and deletion anomalies. |

### FD rules to use on paper

- **Reflexivity** gives `X → Y` when `Y ⊆ X`. **Augmentation** adds the same attributes to both sides. **Transitivity** combines `X → Y` and `Y → Z` into `X → Z`. Union and decomposition combine or split the right-hand side for the same determinant.
- **Attribute closure `X⁺`** starts with `X`. Keep adding the right side of any FD whose entire left side is present until nothing changes. **FD closure `F⁺`** is the set of dependencies implied by `F`.
- **Candidate key** means an inclusion-minimal superkey. Show that its closure covers the schema and that dropping any one attribute makes the closure incomplete. An attribute absent from every right-hand side in the given FD set must be in every key. A prime attribute occurs in at least one candidate key.
- **Minimal cover** means an equivalent FD set with singleton right-hand sides, no extraneous left-hand attributes, and no redundant dependencies. For `X → A`, test removal of an LHS attribute by checking whether the reduced LHS still determines `A` under the current set. Test redundancy by computing `X⁺` with that FD removed.

### Three traps

1. A left join produces one row even for a left-side item with no match. Count a non-null right-side key to get zero in that group.
2. A predicate on the right-side table in `WHERE` can remove the unmatched rows you intended to keep.
3. A unique determinant in a tiny sample may make an FD hold by coincidence. Look for the business rule and check the dependency direction.

## 2. Practice quiz

**Suggested time** 20 minutes · **Total** 20 points. Use portable SQL unless a question specifies otherwise.

### Q1. NULL and subqueries (2 points)

`EMPLOYEE(emp_id)` contains 1, 2, and 3. `ASSIGNMENT(emp_id)` contains 1, 1, and NULL. What does this query return?

```sql
SELECT emp_id
FROM EMPLOYEE
WHERE emp_id NOT IN (SELECT emp_id FROM ASSIGNMENT);
```

- A. `2, 3`
- B. `1`
- C. No rows
- D. A SQL error because the subquery returns duplicates

### Q2. Constraints and referential actions (2 points)

`EMPLOYEE.dept_id` is nullable and references `DEPARTMENT.dept_id` with `ON DELETE SET NULL`. Department 10 has two employees. The department row is deleted successfully. What happens to those employees?

- A. They are both deleted.
- B. Both remain and their `dept_id` becomes NULL.
- C. Both remain and keep `dept_id = 10`.
- D. Both remain and receive the default department.

### Q3. Reading an FD from a sample (2 points)

A sample of `PROJECT_ASSIGNMENT(ProjectID, ProjectName, EmpID)` has these rows.

| ProjectID | ProjectName | EmpID |
| --- | --- | --- |
| P1 | Atlas | E1 |
| P1 | Atlas | E2 |
| P2 | Atlas | E3 |

Which claim does the sample justify?

- A. `ProjectName → ProjectID` holds in this sample.
- B. `ProjectID → ProjectName` is guaranteed for every legal instance.
- C. `ProjectID → EmpID` holds in this sample.
- D. The sample disproves `ProjectName → ProjectID`.

### Q4. Preserve empty groups (4 points)

Use `DEPARTMENT(dept_id, dept_name)` and `EMPLOYEE(emp_id, dept_id, salary)`. Both IDs identifying their own tables are primary keys. The salary can be NULL.

Write a query that returns the department ID, department name, and number of employees earning **more than 50,000** for each department with **fewer than two** such employees. Include departments with zero qualifying employees. Order by department ID.

### Q5. View and data change (4 points)

Use `PROJECT(project_id, project_name)` and `ASSIGNMENT(emp_id, project_id, hours)`. The assignment primary key is `(emp_id, project_id)`. The `hours` column is non-null and nonnegative.

1. Create a view named `ProjectWorkload` with one row per project, including projects with no assignments. Return `project_id` and `total_hours`, with zero for projects without assignments.
2. Write the statement to add two hours to employee 7’s assignment on project 42. Explain why editing `total_hours` in the view would be ambiguous.

### Q6. Closure, key and minimal cover (6 points)

Let `R(A, B, C, D, E)` have the given dependencies `F = { A → BC, B → C, CD → E, AD → E }`.

1. Compute `A⁺` and `(AD)⁺`, showing which dependencies add attributes.
2. Find every candidate key and explain why the list is complete.
3. Give one minimal cover and explain which dependencies you can remove.

## 3. Solutions and scoring

<details>
<summary>Open the answer key after your first attempt</summary>

### Q1. C — no rows

For 1 there is a match, so `NOT IN` is FALSE. For 2 and 3 the NULL comparison makes the result UNKNOWN. `WHERE` keeps only TRUE. A ignores the NULL in the subquery, B selects the matching value that `NOT IN` excludes, and D confuses membership with a scalar subquery that must return at most one row. A correlated `NOT EXISTS` checking equality on employee IDs would return 2 and 3 for this data.

### Q2. B — both employees remain with NULL department IDs

`SET NULL` clears the corresponding foreign keys when the referenced row is deleted. A describes `CASCADE`. C would leave non-NULL references to a missing parent. D describes `SET DEFAULT`, which still requires the resulting references to satisfy the constraint.

### Q3. D — the sample disproves `ProjectName → ProjectID`

The rows for P1 and P2 agree on `Atlas` and disagree on `ProjectID`. That pair also eliminates A. B confuses consistency in this sample with proof of a rule for all legal instances. C fails because the two P1 rows have different employee IDs.

### Q4. Filter right-side matches in `ON`, then count matched employees

```sql
SELECT d.dept_id, d.dept_name, COUNT(e.emp_id) AS qualifying_count
FROM DEPARTMENT AS d
LEFT JOIN EMPLOYEE AS e
    ON e.dept_id = d.dept_id
   AND e.salary > 50000
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(e.emp_id) < 2
ORDER BY d.dept_id;
```

**Rubric** Award 1 point for the left join and match criteria, 1 point for counting a non-null matched column, 1 point for grouping by department ID and name, and 1 point for the strict group threshold and ordering. Equivalent approaches earn full credit.

### Q5. Aggregate in the view and update the specific assignment

```sql
CREATE VIEW ProjectWorkload AS
SELECT p.project_id, COALESCE(SUM(a.hours), 0) AS total_hours
FROM PROJECT AS p
LEFT JOIN ASSIGNMENT AS a ON a.project_id = p.project_id
GROUP BY p.project_id;

UPDATE ASSIGNMENT
SET hours = hours + 2
WHERE emp_id = 7 AND project_id = 42;
```

Several assignments can contribute to the total. A new total alone leaves the database without a rule for choosing the assignment or distributing the change.

**Rubric** Award 1 point for constructing the grouped view, 1 point for preserving empty projects and showing zero, 1 point for the increment with both key predicates, and 1 point for explaining the ambiguity.

### Q6. The only candidate key is `AD`

- `A⁺ = {A, B, C}`. `A → BC` adds B and C. `B → C` adds nothing new.
- `(AD)⁺ = {A, B, C, D, E}`. Start with A and D, add B and C using `A → BC`, then E using `CD → E`. The given `AD → E` also directly adds E.
- A and D are absent from every right-hand side, so every key must include both. Their joint closure covers the schema. This establishes minimality and uniqueness.
- One minimal cover is `{A → B, B → C, CD → E}`. Split `A → BC` and remove `A → C`, which follows through B. Then remove `AD → E`, which follows because AD determines C and already contains D. Under this reduced set, `C⁺ = {C}` and `D⁺ = {D}`, so neither side of the composite determinant can be shortened by dropping C or D. Removing any one of the three surviving FDs leaves its own right-hand side unreachable from its determinant.

**Rubric** Award 2 points for the closures and derivations, 2 points for the candidate key and completeness argument, and 2 points for a valid minimal cover and justification.

</details>

## Sources

- SQL scope and course sequence. [IS 503 syllabus](../syllabus.md)
- Basic and advanced SQL review. [Elmasri and Navathe, *Fundamentals of Database Systems*](https://www.pearson.com/en-us/pearsonplus/p/9780137502523) · [Advanced SQL chapter text](https://timoday.edu.vn/wp-content/uploads/2020/06/Ramez-Elmasri-Shamkant-B.-Navathe-Fundamentals-of-Database-Systems-Pearson-2015.pdf#page=238)
- Lecture 7 Part 1 examples and terminology. [Local Part 1 transcript](../notes/ch10_part1_lecture_transcript.md) · [ODTÜClass Part 1](https://odtuclass2026f.metu.edu.tr/mod/resource/view.php?id=37773)
