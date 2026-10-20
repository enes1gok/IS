# Chapter 6 (Part 1) — Lecture Video Transcript & Study Notes

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Topic:** Relational Database Design by ER-to-Relational Mapping — The 7-Step Algorithmic Pipeline: Regular Entities, Weak Entities, Binary 1:1, Binary 1:N, Binary M:N, Multivalued Attributes, and N-ary Relationships  
> **Associated Slides:** [Ch06 part1-ERtoREL.pdf](../slides/Ch06%20part1-ERtoREL.pdf) (27 slides, based on Elmasri & Navathe 6th/7th Ed., Chapter 7/9)  
> **Slide-by-Slide Notes:** [ch06_part1_er_to_relational_mapping_slides.md](ch06_part1_er_to_relational_mapping_slides.md)  
> **Master Study Guide:** [week_06_er_and_eer_to_relational_mapping.md](week_06_er_and_eer_to_relational_mapping.md)  
> **Prerequisites:** [Chapter 3 (Part 1)](ch03_part1_lecture_transcript.md), [Chapter 3 (Part 2)](ch03_part2_lecture_transcript.md), [Chapter 5 (Relational Data Model)](ch05_part1_lecture_transcript.md)  
> **Next Part (EER Specialization & Categories Mapping):** [Chapter 6 (Part 2) Slide Notes](ch06_part2_eer_to_relational_mapping_slides.md) | [Week 6 Master Guide](week_06_er_and_eer_to_relational_mapping.md)  

---

## Table of Contents
1. [Lecture Overview & Context](#lecture-overview--context)
2. [The 7-Step ER-to-Relational Mapping Architecture](#the-7-step-er-to-relational-mapping-architecture)
3. [Step 1: Mapping of Regular (Strong) Entity Types](#step-1-mapping-of-regular-strong-entity-types)
   - [3.1 Algorithm & Attribute Flattening](#31-algorithm--attribute-flattening)
   - [3.2 Primary Key Selection](#32-primary-key-selection)
   - [3.3 COMPANY Database Walkthrough (EMPLOYEE, DEPARTMENT, PROJECT)](#33-company-database-walkthrough-employee-department-project)
4. [Step 2: Mapping of Weak Entity Types](#step-2-mapping-of-weak-entity-types)
   - [4.1 Algorithm & Composite Primary Key Formulation](#41-algorithm--composite-primary-key-formulation)
   - [4.2 The Mandate of Referential Integrity Arcs](#42-the-mandate-of-referential-integrity-arcs)
   - [4.3 COMPANY Database Walkthrough (DEPENDENT & Essn)](#43-company-database-walkthrough-dependent--essn)
5. [Step 3: Mapping of Binary 1:1 Relationship Types](#step-3-mapping-of-binary-11-relationship-types)
   - [5.1 Approach 1: Foreign Key Approach & The Total Participation Heuristic (MANAGES)](#51-approach-1-foreign-key-approach--the-total-participation-heuristic-manages)
   - [5.2 Query Performance & The "Cost of Extra Tables" Theory](#52-query-performance--the-cost-of-extra-tables-theory)
   - [5.3 Approach 2: Merged Relation Option (PERSON & IDENTITY CARD)](#53-approach-2-merged-relation-option-person--identity-card)
   - [5.4 Approach 3: Cross-Reference Option (PERSON & BANK ACCOUNT)](#54-approach-3-cross-reference-option-person--bank-account)
6. [Step 4: Mapping of Binary 1:N Relationship Types](#step-4-mapping-of-binary-1n-relationship-types)
   - [6.1 Algorithm: Foreign Key on the N-Side](#61-algorithm-foreign-key-on-the-n-side)
   - [6.2 COMPANY Database Walkthrough (WORKS_FOR & CONTROLS)](#62-company-database-walkthrough-works_for--controls)
   - [6.3 Recursive 1:N Relationships (SUPERVISION & Super_ssn)](#63-recursive-1n-relationships-supervision--super_ssn)
7. [Step 5: Mapping of Binary M:N Relationship Types](#step-5-mapping-of-binary-mn-relationship-types)
   - [7.1 Why M:N Requires a Dedicated Junction Relation](#71-why-mn-requires-a-dedicated-junction-relation)
   - [7.2 Composite Primary Key & Descriptive Attributes](#72-composite-primary-key--descriptive-attributes)
   - [7.3 COMPANY Database Walkthrough (WORKS_ON & Hours)](#73-company-database-walkthrough-works_on--hours)
8. [Step 6: Mapping of Multivalued Attributes](#step-6-mapping-of-multivalued-attributes)
   - [8.1 First Normal Form (1NF) Violation & Resolution](#81-first-normal-form-1nf-violation--resolution)
   - [8.2 Composite Key Formulation](#82-composite-key-formulation)
   - [8.3 Examples: DEPT_LOCATIONS and EMPLOYEE_SKILLS](#83-examples-dept_locations-and-employee_skills)
9. [Step 7: Mapping of N-ary Relationship Types (Degree > 2)](#step-7-mapping-of-n-ary-relationship-types-degree--2)
   - [9.1 Algorithmic Rule: n Foreign Keys in Relationship Relation](#91-algorithmic-rule-n-foreign-keys-in-relationship-relation)
   - [9.2 Ternary Case Study (SUPPLY: Supplier, Project, Part)](#92-ternary-case-study-supply-supplier-project-part)
10. [10. Summary Correspondence: ER Model vs. Relational Model](#10-summary-correspondence-er-model-vs-relational-model)
11. [11. In-Class Exercise Preparation (Movie Database ERD)](#11-in-class-exercise-preparation-movie-database-erd)
12. [12. Full Verbatim Lecture Transcript](#12-full-verbatim-lecture-transcript)

---

## Lecture Overview & Context

In this lecture, Prof. Dr. Tuğba Taşkaya Temizel guides students through **Logical Database Design by ER-to-Relational Mapping** (Elmasri & Navathe, Chapters 7 & 9).

While **Conceptual Modeling** (Chapters 3 & 4) focuses on capturing real-world semantics using intuitive shapes and multiplicities, relational database management systems (RDBMS) can only store data in two-dimensional tables governed by primary keys and foreign keys. This lecture presents the formal **7-step mapping algorithm** that bridges conceptual diagrams with concrete relational schemas:

1. **Step 1:** Mapping Regular (Strong) Entity Types $\to$ Independent Relations.
2. **Step 2:** Mapping Weak Entity Types $\to$ Relations with Composite Keys ($PK_{owner} + \text{Partial Key}$).
3. **Step 3:** Mapping Binary 1:1 Relationships $\to$ Foreign Key in Total Participant, Merged Relation, or Cross-Reference.
4. **Step 4:** Mapping Binary 1:N Relationships $\to$ Foreign Key on the $N$-side.
5. **Step 5:** Mapping Binary M:N Relationships $\to$ Dedicated Junction Relation with Composite PK.
6. **Step 6:** Mapping Multivalued Attributes $\to$ Dedicated Child Relation with Composite PK.
7. **Step 7:** Mapping $N$-ary Relationships ($n > 2$) $\to$ Dedicated Relation with $n$ Foreign Keys.

Throughout the lecture, the instructor stresses **query execution costs, join penalties, and NULL avoidance heuristics**, explaining *why* certain designs are mathematically valid but practically inefficient.

---

## The 7-Step ER-to-Relational Mapping Architecture

```mermaid
flowchart TD
    subgraph Entities["Phase 1: Entity Types"]
        S1["Step 1: Regular Entity Types<br>(Create base tables, flatten composites, choose PK)"]
        S2["Step 2: Weak Entity Types<br>(Owner PK as FK + Partial Key forms Composite PK)"]
    end

    subgraph Relationships["Phase 2: Relationship Types"]
        S3["Step 3: Binary 1:1 Relationships<br>(Heuristic: Place FK on side with TOTAL participation)"]
        S4["Step 4: Binary 1:N Relationships<br>(Always place FK on the N-side)"]
        S5["Step 5: Binary M:N Relationships<br>(Dedicated junction table with 2 FKs as Composite PK)"]
    end

    subgraph Complex["Phase 3: Multivalued & N-ary"]
        S6["Step 6: Multivalued Attributes<br>(Dedicated table: Parent PK + Attribute as Composite PK)"]
        S7["Step 7: N-ary Relationships<br>(Dedicated table with n Foreign Keys)"]
    end

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

![Figure 7.1 / 9.1 — COMPANY ER Schema Diagram (Slide 4)](../slides/figures/ch06-part1_p04.jpg)

---

## Step 1: Mapping of Regular (Strong) Entity Types

### 3.1 Algorithm & Attribute Flattening
* For each regular (strong) entity type $E$ in the ER diagram, create a separate relational table $R$.
* Include all **simple attributes** of $E$ as columns of $R$.
* **Composite attributes:** Flatten them completely into their atomic components.
  * *Example:* If entity `EMPLOYEE` has composite attribute `Name(Fname, Minit, Lname)`, the resulting relational schema includes three atomic columns: `Fname`, `Minit`, `Lname`.
* **Multivalued attributes:** Ignored at this step (deferred to Step 6).
* **Relationships:** Ignored at this step (deferred to Steps 3–5).

---

### 3.2 Primary Key Selection
* Choose one of the key attributes of $E$ as the **primary key** ($PK$) of relation $R$.
* If the chosen key is composite, the combination of simple component attributes forms the composite primary key.
* The primary key attributes are strictly **underlined**.

---

### 3.3 COMPANY Database Walkthrough (EMPLOYEE, DEPARTMENT, PROJECT)

![Mapping Strong Entities (Slide 5)](../slides/figures/ch06-part1_p05.jpg)

From the COMPANY ER diagram, the strong entities are mapped to:
1. $\text{EMPLOYEE}(\underline{\text{Ssn}}, \text{Fname}, \text{Minit}, \text{Lname}, \text{Bdate}, \text{Address}, \text{Sex}, \text{Salary})$
2. $\text{DEPARTMENT}(\underline{\text{Dnumber}}, \text{Dname})$
3. $\text{PROJECT}(\underline{\text{Pnumber}}, \text{Pname}, \text{Plocation})$

> [!NOTE]
> Foreign keys such as `Dno` (department number in `EMPLOYEE`) or `Mgr_ssn` (manager in `DEPARTMENT`) do **not** exist yet. They are introduced in subsequent steps as relationships are mapped.

---

## Step 2: Mapping of Weak Entity Types

### 4.1 Algorithm & Composite Primary Key Formulation
* For each weak entity type $W$ with identifying owner entity type $E$, create a separate relation $R$.
* Include all simple attributes (or simple components of composite attributes) of $W$ as columns of $R$.
* Include as a **foreign key** in $R$ the primary key attributes of the relation corresponding to the owner entity type $E$.
* **Primary Key Formulation:** The primary key of $R$ is the composite combination:
  $$PK(R) = \{FK(E)\} \cup \{\text{Partial Key of } W\}$$

---

### 4.2 The Mandate of Referential Integrity Arcs
* The instructor stresses that whenever a foreign key is created, a **directed referential integrity arc** must be drawn from the foreign key column to the primary key of the referenced table.
* *Why is this arc mandatory?*  
  Because it tells the database architect and the DBMS engine:
  1. The column does not create a new, isolated attribute from scratch; it references an existing entity.
  2. The DBMS must enforce integrity constraints during `INSERT`, `DELETE`, and `UPDATE` operations.
  3. For weak entities, `ON DELETE CASCADE` must be specified, ensuring that if an employee is deleted, their dependent records are automatically removed.

---

### 4.3 COMPANY Database Walkthrough (DEPENDENT & Essn)

![Mapping Strong and Weak Entities (Slide 7)](../slides/figures/ch06-part1_p07.jpg)

* In the COMPANY schema, `DEPENDENT` is a weak entity type with owner `EMPLOYEE` and partial key `Dependent_name`.
* **Mapped Relation:**
  $$\text{DEPENDENT}(\underline{\text{Essn}, \text{Dependent\_name}}, \text{Sex}, \text{Bdate}, \text{Relationship})$$
* **Referential Integrity Arc:**
  $$\text{DEPENDENT.Essn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$$
* Both `Essn` and `Dependent_name` are **underlined together** as the composite primary key.

---

## Step 3: Mapping of Binary 1:1 Relationship Types

For a binary 1:1 relationship type $R$ connecting entity types $S$ and $T$, three implementation approaches exist. The choice depends strictly on **participation constraints (total vs. partial)** and **query execution cost**:

```mermaid
flowchart TD
    Choice{"1:1 Relationship Participation"}
    
    Choice -->|"Approach 1 (Most Common):<br>One Side Total, One Side Partial"| A1["Foreign Key Approach<br>Place FK in relation with TOTAL participation<br>(e.g. MANAGES ➔ Put Mgr_ssn in DEPARTMENT)"]
    Choice -->|"Approach 2:<br>Both Sides TOTAL Participation"| A2["Merged Relation Option<br>Combine S, T, and R into a single table<br>(e.g. PERSON & IDENTITY_CARD)"]
    Choice -->|"Approach 3:<br>Both Sides PARTIAL Participation"| A3["Cross-Reference (Relationship Table)<br>Create separate table with 2 FKs<br>(e.g. PERSON & BANK_ACCOUNT)"]
```

---

### 5.1 Approach 1: Foreign Key Approach & The Total Participation Heuristic (MANAGES)

In the COMPANY miniworld, the 1:1 relationship `MANAGES` connects `EMPLOYEE` and `DEPARTMENT`, with descriptive attribute `Start_date`:
* `DEPARTMENT` has **total participation** in `MANAGES` (every department must have a manager).
* `EMPLOYEE` has **partial participation** in `MANAGES` (only a small fraction of employees manage a department).

#### The Two Feasible Solutions:
1. **Option A (Separate Relationship Table):** Create a dedicated `MANAGES` table:
   $$\text{MANAGES}(\underline{\text{Dnumber}}, \text{Mgr\_ssn}, \text{Start\_date})$$
2. **Option B (Foreign Key in Total Participant — Optimal):** Add `Mgr_ssn` and `Start_date` directly into `DEPARTMENT`:
   $$\text{DEPARTMENT}(\underline{\text{Dnumber}}, \text{Dname}, \text{Mgr\_ssn}, \text{Mgr\_start\_date})$$
   $$\text{DEPARTMENT.Mgr\_ssn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$$

---

### 5.2 Query Performance & The "Cost of Extra Tables" Theory

The instructor provides a fundamental database performance rationale for why Option B is preferred over Option A:
* **The Cost of Table Creation & Joins:** When an extra table is created, every query that needs department details and manager details simultaneously must execute a relational `JOIN` operation. In large enterprise workloads, disk I/O and CPU overhead for joins are substantial.
* **The NULL Avoidance Heuristic:**
  * If `Mgr_ssn` is placed in `DEPARTMENT`, because every department has a manager ($min = 1, max = 1$), **no NULL values will ever appear** in `DEPARTMENT.Mgr_ssn`.
  * Conversely, if `Mgr_ssn` were placed in `EMPLOYEE`, because only 5 out of 1,000 employees are managers, 99.5% of rows in `EMPLOYEE` would contain useless `NULL` values.

---

### 5.3 Approach 2: Merged Relation Option (PERSON & IDENTITY CARD)

When **both participating entity types have total participation** ($1:1$ with mandatory presence on both sides), creating two tables introduces unnecessary join costs without semantic benefit:
* **Case Study:**
  * `PERSON(Passport_id, Education)`
  * `IDENTITY_CARD(ID_number, Mother_name)`
  * Every person has exactly one identity card, and every card belongs to exactly one person.
* **Merged Solution:** Combine both entities and their relationship into a single unified table:
  $$\text{PERSON\_ID\_CARD}(\underline{\text{Passport\_id}}, \text{ID\_number}, \text{Education}, \text{Mother\_name})$$
* **Result:** Eliminates joins completely, optimizes storage, and guarantees zero NULLs.

---

### 5.4 Approach 3: Cross-Reference Option (PERSON & BANK ACCOUNT)

When **both participating entity types have partial participation** ($1:1$, but optional on both sides):
* **Case Study:**
  * `PERSON` and `BANK_ACCOUNT`.
  * Not every person has a bank account (some individuals are unbanked).
  * Not every bank account belongs to an individual person (some belong to corporations or trusts).
* **Hazard:** If you embed a foreign key in `PERSON`, rows for unbanked individuals contain NULLs. If you embed a foreign key in `BANK_ACCOUNT`, corporate accounts contain NULLs.
* **Solution:** Create a dedicated cross-reference relationship table:
  $$\text{PERSON\_BANK\_ACCOUNT}(\underline{\text{Person\_id}}, \text{Account\_number})$$
* **Result:** Keeps both main tables completely clean and free of NULLs.

---

## Step 4: Mapping of Binary 1:N Relationship Types

### 6.1 Algorithm: Foreign Key on the N-Side
For each regular binary 1:N relationship type $R$ between entity types $S$ (at the $N$-side) and $T$ (at the $1$-side):
1. Identify relation $S$ at the **$N$-side** (many-side).
2. Include the primary key of $T$ as a **foreign key** in $S$.
3. Include any simple attributes of relationship type $R$ as columns of $S$.

> [!IMPORTANT]
> **Why must the foreign key go to the $N$-side?**  
> Because each entity instance on the $N$-side is associated with **at most one** entity instance on the $1$-side! Therefore, the foreign key column is single-valued for every row on the $N$-side.  
> If you attempted to place the foreign key on the $1$-side, a single department would need to store a list/array of 50 employee SSNs, directly violating First Normal Form (1NF).

---

### 6.2 COMPANY Database Walkthrough (WORKS_FOR & CONTROLS)

![Mapping 1:1 and 1:N Relationships (Slide 17)](../slides/figures/ch06-part1_p17.jpg)

1. **`WORKS_FOR` (1:N between `DEPARTMENT` and `EMPLOYEE`):**
   * $N$-side is `EMPLOYEE`.
   * Add `Dno` to `EMPLOYEE`:
     $$\text{EMPLOYEE.Dno} \xrightarrow{FK} \text{DEPARTMENT.Dnumber}$$
2. **`CONTROLS` (1:N between `DEPARTMENT` and `PROJECT`):**
   * $N$-side is `PROJECT`.
   * Add `Dnum` to `PROJECT`:
     $$\text{PROJECT.Dnum} \xrightarrow{FK} \text{DEPARTMENT.Dnumber}$$

---

### 6.3 Recursive 1:N Relationships (SUPERVISION & Super_ssn)

* In `SUPERVISION`, an employee is supervised by at most one supervisor (1-side), while a supervisor can manage multiple employees ($N$-side).
* Because the participating entity type is the same (`EMPLOYEE`), the foreign key is placed directly in `EMPLOYEE`:
  $$\text{EMPLOYEE.Super\_ssn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$$
* **Partial Participation Analysis:**
  * Only the top executive (e.g., CEO/President) has `Super_ssn = NULL`.
  * Creating a separate `SUPERVISION` table just to avoid one or two NULL entries would incur unnecessary table maintenance and join overhead. Placing `Super_ssn` in `EMPLOYEE` is the standard industry design.

---

## Step 5: Mapping of Binary M:N Relationship Types

### 7.1 Why M:N Requires a Dedicated Junction Relation

In a binary M:N relationship, an entity on side $A$ can be related to many entities on side $B$, and vice versa:
* You **cannot** put the foreign key in $A$ (would require storing a repeating list of $B$'s keys).
* You **cannot** put the foreign key in $B$ (would require storing a repeating list of $A$'s keys).
* Therefore, **an M:N relationship must always be mapped into a dedicated new relation** (often called a junction table, associative table, or relationship relation).

---

### 7.2 Composite Primary Key & Descriptive Attributes
* Let $R$ be the new relation for binary M:N relationship $Q$ between $S$ and $T$:
  1. Include primary key of $S$ as foreign key $FK_S$.
  2. Include primary key of $T$ as foreign key $FK_T$.
  3. The **primary key of $R$** is the composite combination:
     $$PK(R) = \{FK_S, FK_T\}$$
  4. Include all descriptive attributes of relationship $Q$ as columns of $R$.

---

### 7.3 COMPANY Database Walkthrough (WORKS_ON & Hours)

![Mapping M:N WORKS_ON Relationship (Slide 20)](../slides/figures/ch06-part1_p20.jpg)

* In the COMPANY database, `WORKS_ON` connects `EMPLOYEE` and `PROJECT` in an M:N relationship, with attribute `Hours`:
  $$\text{WORKS\_ON}(\underline{\text{Essn}, \text{Pno}}, \text{Hours})$$
* **Referential Integrity Arcs:**
  $$\text{WORKS\_ON.Essn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$$
  $$\text{WORKS\_ON.Pno} \xrightarrow{FK} \text{PROJECT.Pnumber}$$
* **Composite Primary Key:** Both `Essn` and `Pno` are underlined together.

---

## Step 6: Mapping of Multivalued Attributes

### 8.1 First Normal Form (1NF) Violation & Resolution
In the relational data model, **First Normal Form (1NF)** strictly mandates that all attribute values must be atomic (scalar and indivisible). A multivalued attribute (such as a set of locations or a list of skills) cannot exist within a single column.

---

### 8.2 Composite Key Formulation
For each multivalued attribute $A$ of entity type $E$:
1. Create a **new relation** $R$.
2. Include the primary key $K$ of entity $E$ as a foreign key in $R$.
3. Include attribute $A$ as a column in $R$ (if $A$ is composite, include all simple components).
4. The **composite primary key of $R$** is:
   $$PK(R) = \{K, A\}$$

---

### 8.3 Examples: DEPT_LOCATIONS and EMPLOYEE_SKILLS

#### Example 1: `DEPARTMENT.Locations`
* A department (e.g., Clothing Department 1) may operate in multiple cities (e.g., Ankara, Izmir).
* **Mapped Relation:**
  $$\text{DEPT\_LOCATIONS}(\underline{\text{Dnumber}, \text{Dlocation}})$$
  $$\text{DEPT\_LOCATIONS.Dnumber} \xrightarrow{FK} \text{DEPARTMENT.Dnumber}$$
* *Sample Populated Tuples:*
  * $\langle 1, \text{'Ankara'} \rangle$
  * $\langle 1, \text{'Izmir'} \rangle$

#### Example 2: `EMPLOYEE.Skills`
* An employee may possess multiple technical skills (e.g., Python, Databases, Cloud).
* **Mapped Relations:**
  $$\text{EMPLOYEE}(\underline{\text{Employee\_id}}, \text{Name}, \text{Address})$$
  $$\text{EMPLOYEE\_SKILLS}(\underline{\text{Employee\_id}, \text{Skill}})$$
  $$\text{EMPLOYEE\_SKILLS.Employee\_id} \xrightarrow{FK} \text{EMPLOYEE.Employee\_id}$$

---

## Step 7: Mapping of N-ary Relationship Types (Degree > 2)

### 9.1 Algorithmic Rule: n Foreign Keys in Relationship Relation
For each $n$-ary relationship type $Q$ where degree $n > 2$:
1. Create a **new relation** $R$ to represent $Q$.
2. Include as foreign key attributes in $R$ the primary keys of **all $n$ participating entity types**.
3. Include any descriptive attributes of $Q$.
4. **Primary Key:** The combination of all $n$ foreign keys forms the composite primary key:
   $$PK(R) = \{FK_1, FK_2, \dots, FK_n\}$$
   *(Unless specific structural cardinality constraints indicate that a subset forms the primary key).*

---

### 9.2 Ternary Case Study (SUPPLY: Supplier, Project, Part)

![Mapping Ternary SUPPLY Relationship (Slide 25)](../slides/figures/ch06-part1_p25.jpg)

Consider a ternary relationship `SUPPLY` where a supplier supplies a specific part to a designated project in a certain quantity:
* Participating Entities: `SUPPLIER` (`Sname`), `PROJECT` (`Projname`), `PART` (`Partno`).
* Descriptive Attribute: `Quantity`.
* **Mapped Relation:**
  $$\text{SUPPLY}(\underline{\text{Sname}, \text{Projname}, \text{Partno}}, \text{Quantity})$$
* **Referential Integrity Arcs:**
  $$\text{SUPPLY.Sname} \xrightarrow{FK} \text{SUPPLIER.Sname}$$
  $$\text{SUPPLY.Projname} \xrightarrow{FK} \text{PROJECT.Projname}$$
  $$\text{SUPPLY.Partno} \xrightarrow{FK} \text{PART.Partno}$$

---

## 10. Summary Correspondence: ER Model vs. Relational Model

| ER Model Construct | Relational Model Construct | Implementation / Architectural Mechanism |
| :--- | :--- | :--- |
| **Entity type** | Entity relation (Table) | Base table with Primary Key |
| **1:1 relationship type** | Foreign key in total participant, merged table, or relationship table | Foreign key column with `UNIQUE` constraint |
| **1:N relationship type** | Foreign key on the $N$-side relation | Single-valued Foreign Key column |
| **M:N relationship type** | Dedicated relationship relation (Junction table) | Table with composite PK of 2 Foreign Keys |
| **$N$-ary relationship ($n > 2$)** | Dedicated relationship relation | Table with composite PK of $n$ Foreign Keys |
| **Simple attribute** | Column / Attribute | Column with assigned atomic domain |
| **Composite attribute** | Flattened set of simple columns | Exploded into atomic component columns |
| **Multivalued attribute** | Dedicated child relation | Child table with composite PK `(Parent_PK, Attribute)` |
| **Value set** | Domain | Data type, range check, or enum constraint |
| **Key attribute** | Primary key or Candidate key | `PRIMARY KEY` (underlined) or `UNIQUE` constraint |

---

## 11. In-Class Exercise Preparation (Movie Database ERD)

![Movie Database In-Class Exercise (Slide 27)](../slides/figures/ch06-part1_p27.jpg)

At the conclusion of the lecture, Prof. Temizel assigns the **Movie Database ER Diagram** for students to prepare before next week's classroom discussion.

### Step 1: Cardinality Identification
* `DIRECTOR` directs `MOVIE` (1:N — a director directs many movies; each movie has one director).
* `ACTOR` acts in `MOVIE` (M:N — an actor acts in many movies; a movie features many actors).
* `MOVIE` has multivalued attribute `{Genre}`.

### Step 2: Relational Schema Mapping Blueprint
1. $\text{DIRECTOR}(\underline{\text{Director\_id}}, \text{Name}, \text{Birth\_date})$
2. $\text{MOVIE}(\underline{\text{Title}, \text{Year}}, \text{Length}, \text{Plot\_summary}, \text{Director\_id})$
   * Foreign Key: $\text{MOVIE.Director\_id} \xrightarrow{FK} \text{DIRECTOR.Director\_id}$
3. $\text{ACTOR}(\underline{\text{Actor\_id}}, \text{Name}, \text{Birth\_date})$
4. $\text{CASTING}(\underline{\text{Title}, \text{Year}, \text{Actor\_id}}, \text{Role})$
   * Foreign Keys:
     - $(\text{Title}, \text{Year}) \xrightarrow{FK} \text{MOVIE}(\text{Title}, \text{Year})$
     - $\text{Actor\_id} \xrightarrow{FK} \text{ACTOR.Actor\_id}$
5. $\text{MOVIE\_GENRE}(\underline{\text{Title}, \text{Year}, \text{Genre}})$
   * Foreign Key: $(\text{Title}, \text{Year}) \xrightarrow{FK} \text{MOVIE}(\text{Title}, \text{Year})$

---

## 12. Full Verbatim Lecture Transcript

<details>
<summary>Click to expand / collapse the full verbatim lecture transcript</summary>

```text
Hello everyone, today we are going to learn relational database design by ER-to-relational mapping. We are going to learn how to transform an ER diagram into relational mapping. So we have several steps to follow, and we will start with handling regular entity types, going with the weak entity types and relation types, and finally multivalued attributes and N-ary relationship types.

The first step is mapping of regular entity types. So in this step, you know, in the ER diagram we have entities, and then we are actually asked to transform them into relational tables. So for each entity type E, we create a relation R. So we create a table, in other words. R includes all the simple attributes of E; R includes all parts of composite attributes of E. The primary key of R is one of the key attributes: you choose one of the key attributes. If the chosen key of E is composite, the set of simple attributes that form it will together form the primary key of R.

This is the diagram that we are going to work on. We will start with the entities: here we have Employee, Department, Dependent, and Project. So each of them will be transformed into a relational table. And now we add the keys, which we underline them, and other attributes as such into the relational tables. So it will look like this: we have like Employee, as you can see, we have Social Security Number which is underlined, and the rest of the attributes are added. Likewise, we have Department: we have Department Number and the Name. And also for the Project: Pnumber, Plocation, and Pname. These are the strong entities, and they were actually transformed into a relational table.

The second one: we are going to learn how to map the weak entity types into relational tables. So the method works as follows: for each weak entity type W with owner E, create a relation R. We include all simple attributes or simple components of composite attributes of W as attributes of R. We include as foreign key attributes of R the primary key attributes of the relation that corresponds to the owner entity type. The primary key of R is the combination of the primary keys of the owner and the partial key attribute of the weak entity type W, if any.

So here, if you remember, we have Dependent as a weak entity type. So here we treat the Dependent like the other ones: we create a separate relation, okay? And we take this Social Security Number which is actually coming from its dependent strong entity, in other words Employee. So Essn is coming from here. So this is actually referencing the other one. Don't forget that this actually shows the referential integrity constraint. We always need to show this one, okay? So it means that this is actually referencing this one. So this is the referenced one, and this is the referencing link, okay? So don't worry about the name, okay? It could be even Social Security Number or so forth, but we have to show it like this one, because otherwise, if you don't do that, remember that you are actually violating the integrity constraint.

When you actually draw this arc, it indicates that you have to make necessary changes on relational tables once you are creating it. For example, you say that this is referencing that attribute in the referenced table, and in case of insert, delete, or update, do these actions and so forth. Therefore, you have to always show these arcs to indicate that this is actually referencing that field in the referenced table.

So look: Essn and Dependent_name are both underlined together, and we have also the attributes. So again, this actually is not different from the rest; just all of the difference is that we have an additional attribute which is coming from the referenced entity.

Third step: we have to map binary one-to-one relationship types. Now I actually started to map all these relations into an entity, or maybe we are going to actually add them as part of the entities. So if you start with the simple one, one-to-one: here I attach an example to you, which is taken from our scenario. We have Manages relationship, and it's actually connecting Employee and Department together, and it actually has its own attribute, which is Start Date.

The first approach is the foreign key approach: choose one of the relations, say S. It's better to choose an entity type with total participation in R in the role of S. Include the primary key of T as foreign key in S, and include attributes of the relationship type into S.

Now we are going to actually dig into this approach: why we are doing it and how it works, okay? We have studied a good practice right now, but we are going to actually study the possible solutions and we are actually going to see why that algorithm produces a good solution.

There are two solutions: in the first one, Manages relationship can be easily turned into a table, okay? So we can have a Manages table in which actually we have the participating entities' primary keys: Social Security Number is coming from the Employee, and the Dnumber is coming from the Department. In other words, how we can read it: this actually holds the manager's SSN number, which department she is managing, and the start date of the manager. And we actually keep the Employee and Department table as they are.

In the second table, on the other hand, we move the Manager SSN and Manager Start Date into the Department table. So let's study regarding the reasons for it. As you may notice, in between Manages and the Department, there is total participation: so the minimum cardinality is 1, maximum cardinality is 1. In other words, for each department, we must have a manager; we can't have more than one manager, and it's actually not possible to see them as NULL. Therefore, when we actually look into the Department table, we see that each tuple has an associated manager. So instead of creating another table, we just moved the Manager SSN and Manager Start Date into the Department table.

This was also doable, but this is actually a bit costly, because when you create an additional table, that will be a bit of cost in terms of running the queries: you are going to add them, you are going to actually join them together in order to retrieve what you are looking for inside the table, and this brings out the cost. So to reduce the cost, we actually are looking for alternatives. So this is actually a good design, okay? However, this is also doable, but not an ideal one, okay? Therefore, we actually didn't choose the first one; we actually went with the second option.

If you go back to our algorithm, it was saying the following: choose one of the relations, say S, and include the foreign key as the primary key of T. In other words, T here corresponds to our Employee table, and S corresponds to our Department table, and R corresponds to Manages relationship. So we incorporated the relationship's attributes and the participating entity's attributes to the Department where the total participation is. Don't forget that we always show the foreign key and primary key associations here. In other words, here Manager key is my foreign key, and this is primary key, why? Because this Mgr_ssn attribute is referencing the Social Security Number in the participating table.

In the second option, we are going to learn how to map binary one-to-one relationship types. Now here we have another case study where we have Person: we have Passport ID as a primary key, we have Education. And we have also Identity Card, where the ID number is the primary key and we also keep the Mother Name as an attribute. So it's total participation: it means that every person should have an identity card, and that card should always belong to this one person, but at most also one person as well. So there is a one-to-one match, right? So there is no partial dependency as well. Therefore, the best solution is that we merge all the participating entities and the relationships into one big table.

So you can see the solution here: we are keeping the Passport ID, Education, Identity Card ID, and Mother Name as well. Instead of creating three different tables, we actually put them together, because there is one-to-one correspondence in each tuple. You always think about the cost of creating additional tables: once you created the additional table, later on you are going to see that when we create database queries, there will be a cost because you will join them and you will sometimes add them. Therefore, we always opt for this simple solution.

The other option is mapping of binary relation where we have partial dependency, okay? Here, each person has a bank account, right? But each person can have up to one bank account, but they might not have a bank account at all. Also, a bank account might belong to one person, but maybe it might not belong to one person—maybe it belongs to a corporation. So here we set up a new relation R and cross-reference the primary keys of S and T, and include them as foreign key attributes in R, the primary keys of S and T, and their combination forms the primary key of R.

So it will actually look like this at the end: we have Person, Bank Account, and Person_Bank_Account where we keep the person and bank account IDs together. So here, our assumption is that not many people may have a bank account, or maybe not the majority of bank accounts belong to a person. So in this sense, there may be very few or just a modest number of matches. So instead of putting them into Person or Bank Account, it won't be efficient because there will be a lot of NULLs. So we created another table where we keep this data.

The other option is mapping of binary 1:N relationship types. For each regular binary 1:N relationship type R, we identify the relation S that represents the participating entity type at the N-side of the relationship type. Include as foreign key in S the primary key of the relation T, and include any simple attributes of the 1:N relationship type as attributes of S.

So it will actually look like this: here we opted to create Dnumber in the Employee table, and it's actually referencing Dnumber in the Department table. So let's work on the Works_for relationship, okay? An employee is working for a department, and a department may have N number of employees, and it's actually total participation. If you actually forget the algorithm a little bit, you can actually evaluate what's the best in terms of accessing and joining operations, okay?

There are actually two alternatives to do that: we could create Employee, Department, and Works_for, and in the Works_for we keep the employees and in which department they are working. In the second one, we have the Employee where we keep the department number in the Employee table, and we have the Department table, okay? So if you think about the first option, for each employee we keep the department they are working in: this is one-to-one correspondence, so there is no necessity to keep them in a separate relationship. Because as I said, this is costly: you create an additional table, and when you need something, you have to actually join this table, so it brings out an extra cost. Rather than creating a different table where I keep these two keys, I can actually put the department number here. Again, it is going to correspond to the same thing, but it will actually not create another additional table. And again, don't forget the fact that we have to draw these lines: so again, this is my foreign key and this is the primary key.

So for the Supervision, for example: it is 1:N, but this time it's partial dependency as well. Not all the employees are managing someone, and there are actually employees who manage a specific N number of people. So again, in order to do that, you don't need to create an additional table where we keep the Social Security Number and your Super_ssn. We could easily put them in this table, because it says the following: each of the employees may have a manager, so therefore I put Super_ssn in here, okay? But there could be very few people who do not have any supervisor—for example, it could be the CEO of the company or so forth, but it will be just very few, okay? So therefore, instead of creating and putting them in a Supervision table where I have the Social Security Number and their supervisor SSN number—this is also again doable, but if there are only very few, just one or two people who will have NULL entries, then you could easily actually put them as a different field in the Employee table. But don't forget that this is because of 1:N relations.

What about mapping of binary M:N relationship types? For each regular binary M:N relationship type Q, create a new relation R to represent Q. Include as foreign key attributes in R the primary keys of the relations that represent the participating entity types; their combination will form the primary key of R. Also include any simple attributes of the M:N relationship type as attributes of R.

So this is the approach 3 for 1:1 relationships as well. So if you just go back to our case study, you know we had Works_on, and the participating entities are Employee and Project. So we keep which employees are working in each project, and also we keep the number of hours for each employee in each project. So in this case, it actually makes sense that one is actually M:N: it's not possible to put the attributes of Works_on into Employee or move it to Project, because it's M:N! Therefore, we need to create another relationship table, and we have to keep Works_on data over there. And Works_on should include as a key the Social Security Number coming from Employee, and Project Number also coming from Project in itself.

So it will end up like this: we have the Employee, and we have the Works_on table. As you may see here, Employee SSN is actually pointing to Social Security Number in Employee, so Ssn in Employee is the primary key, and Essn on the Works_on table is the foreign key. And also we have Pno, which is also pointing to Pnumber in the Project table. So we are actually again showing the referential integrity here.

In Step 6, we are going to learn how to map multivalued attributes. The example that we studied here is about the locations. If you remember, we were keeping the location information of each department, so it was multivalued. In order to achieve this, we have to create another table where we keep the department number—here, the key of the participating entity—and the location together. So for example, think that the Clothing Department is located in Izmir and in Ankara. So in Department_Locations table, we will have this Clothing Department Dnumber, and for example Izmir, and one with Ankara, and it actually goes on like this. So the location, which is shown as a multivalued attribute, will be part of the key in Department_Locations table.

Another example for multivalued attributes: think that we have the employees, and we would like to store the skills of each employee, and it's actually multivalued. For example, you have a skill in Python language, and databases, and so forth. So in order to achieve it, we are having the Employee table where we have the Employee ID, Employee Name, and Employee Address, and we have another table right now which is called Employee_Skill, where we keep the Employee ID and Skill together. So both Employee ID and Skill constitute my minimal key.

Mapping of N-ary relationship types: for each N-ary relationship type Q where N is greater than 2, create a new relation R to represent Q. Include as foreign key attributes in R the primary keys of the relations that represent the participating entity types. Also include any simple attributes of the N-ary relationship type as attributes of R.

So it's very similar to M:N binary relationship type mapping. The difference here is our R has now N foreign keys! If you remember, in the M:N relationship, it was getting all the keys from the participating entities. Because it was binary, it was getting two keys from the participating entities. So if it's an N-ary relationship, it means that it is going to have N number of foreign keys in this table.

So think about this one: we have Supplier, Project, and Part. A supplier supplies a specific part to a certain project, okay? So it's a ternary relationship. And if I want to create a table for Supply, the Supply table will include Sname from Supplier as a foreign key, Projname from Project as a foreign key, and Partno from Part as a foreign key as well. So three of them together will constitute my minimal key. So it will look like this: we will have still separate tables for Supplier, Project, and Part, but for the Supply information, we are keeping Sname, Projname, Partno, and Quantity. So we keep this data, and we can infer later on who is going to supply to which project and in which quantity later on.

This is a summary of mapping constructs and constraints. On the left-hand side, you can see the ER model, and on the right-hand side, you can see the summary of how we can turn a specific type in the ER model into a relational model:
- Entity type is turned into an entity relation.
- 1:1 relationship type will be turned into relational model with a foreign key, or relationship relation, or merged; and merging actually totally depends on total participation.
- 1:N relationship type is turned into a model with a foreign key or relationship relation.
- M:N relationship type is always a relationship relation, so it means that the relationship will be kept in a separate table with two foreign keys.
- N-ary relationship type, like M:N, will end up as a separate relation where we will have N foreign keys.
- Simple attribute will be represented as an attribute in relational model.
- Composite attribute will be resolved into a set of simple component attributes. For example, if Name comprises three fields, you are going to see these three fields in the end rather than seeing just one attribute.
- Multivalued attribute will turn into a relation and a foreign key.
- Value set means the domain of the relational model.
- Key attribute corresponds to the primary or secondary keys.

So your task is: you are going to study this ER diagram, and based on the case study requirements, you are required to first specify the cardinality ratio for each relationship, and then you are required to turn it into relational tables. Later on, we are going to discuss in the classroom how we are going to turn them into relational mapping.
```

</details>
