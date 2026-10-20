# Chapter 6 (Part 1) — Relational Database Design by ER-to-Relational Mapping

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch06 part1-ERtoREL.pdf](../slides/Ch06%20part1-ERtoREL.pdf) (27 slides, based on Elmasri & Navathe 6th/7th Ed., Chapter 7/9)  
> **Master Study Guide:** [week_06_er_and_eer_to_relational_mapping.md](week_06_er_and_eer_to_relational_mapping.md)  
> **Lecture Video Transcript & Study Notes:** [ch06_part1_lecture_transcript.md](ch06_part1_lecture_transcript.md)  
> **Next Part:** [ch06_part2_eer_to_relational_mapping_slides.md](ch06_part2_eer_to_relational_mapping_slides.md) (EER Mapping)  
> **Prerequisites:** [Chapter 3 ER Model](ch03_part1_er_model_slides.md), [Chapter 5 Relational Model](ch05_relational_data_model_slides.md)

---

## Table of Contents
1. [Overview & The 7-Step Mapping Pipeline](#overview--the-7-step-mapping-pipeline)
2. [Step 1: Mapping of Regular (Strong) Entity Types](#step-1-mapping-of-regular-strong-entity-types)
3. [Step 2: Mapping of Weak Entity Types](#step-2-mapping-of-weak-entity-types)
4. [Step 3: Mapping of Binary 1:1 Relationship Types](#step-3-mapping-of-binary-11-relationship-types)
   - [Approach 1: Foreign Key Approach (Preferred)](#approach-1-foreign-key-approach-preferred)
   - [Approach 2: Merged Relation Option](#approach-2-merged-relation-option)
   - [Approach 3: Cross-Reference (Relationship Relation) Option](#approach-3-cross-reference-relationship-relation-option)
5. [Step 4: Mapping of Binary 1:N Relationship Types](#step-4-mapping-of-binary-1n-relationship-types)
6. [Step 5: Mapping of Binary M:N Relationship Types](#step-5-mapping-of-binary-mn-relationship-types)
7. [Step 6: Mapping of Multivalued Attributes](#step-6-mapping-of-multivalued-attributes)
8. [Step 7: Mapping of N-ary Relationship Types](#step-7-mapping-of-n-ary-relationship-types)
9. [Summary Correspondence Table (ER $\longleftrightarrow$ Relational Model)](#summary-correspondence-table-er-longleftrightarrow-relational-model)
10. [In-Class Movie Database Exercise](#in-class-movie-database-exercise)

---

## Overview & The 7-Step Mapping Pipeline
*(Slides 2–3)*

Logical database design systematically translates a conceptual ER schema into a set of normalized relational schemas. The standard algorithm consists of **7 sequential steps**:

```mermaid
flowchart TD
    S1["Step 1: Regular Entity Types<br>(Create base relations)"] --> S2["Step 2: Weak Entity Types<br>(Owner PK + Partial Key)"]
    S2 --> S3["Step 3: Binary 1:1 Relationships<br>(Foreign Key / Merge / Cross-Ref)"]
    S3 --> S4["Step 4: Binary 1:N Relationships<br>(FK placed on N-side)"]
    S4 --> S5["Step 5: Binary M:N Relationships<br>(New relation with composite PK)"]
    S5 --> S6["Step 6: Multivalued Attributes<br>(New relation with Parent PK + Attribute)"]
    S6 --> S7["Step 7: N-ary Relationships (Degree > 2)<br>(New relation with n Foreign Keys)"]
```

![Figure 7.1 / 9.1 — COMPANY ER Schema Diagram (Slide 4)](../slides/figures/ch06-part1_p04.jpg)

---

## Step 1: Mapping of Regular (Strong) Entity Types
*(Slides 3–5)*

* For each regular (strong) entity type $E$ in the ER schema, create a relation $R$ that includes all the simple attributes of $E$.
* **Composite attributes:** Flattened into their simple component attributes.
  - E.g., `Name(Fname, Minit, Lname)` in `EMPLOYEE` is mapped as three separate columns: `Fname`, `Minit`, `Lname`.
* **Primary Key ($PK$):** Choose one of the key attributes of $E$ as the primary key of $R$.
  - If the chosen key is composite, the set of simple attributes forming it forms the composite primary key.
* **Note:** Multivalued attributes and complex relationships are **ignored** in this initial step.

![Mapping Strong Entities (Slide 5)](../slides/figures/ch06-part1_p05.jpg)

### COMPANY Example (Strong Entities Created):
* $\text{EMPLOYEE}(\underline{\text{Ssn}}, \text{Fname}, \text{Minit}, \text{Lname}, \text{Bdate}, \text{Address}, \text{Sex}, \text{Salary})$
* $\text{DEPARTMENT}(\underline{\text{Dnumber}}, \text{Dname})$
* $\text{PROJECT}(\underline{\text{Pnumber}}, \text{Pname}, \text{Plocation})$

---

## Step 2: Mapping of Weak Entity Types
*(Slides 6–7)*

* For each weak entity type $W$ with owner entity type $E$, create a relation $R$.
* Include all simple attributes (or simple components of composite attributes) of $W$ as attributes of $R$.
* **Foreign Key ($FK$):** Include the primary key attribute(s) of the relation corresponding to the owner entity type $E$ as foreign key attributes in $R$.
* **Primary Key ($PK$):** The primary key of $R$ is the composite combination of:
  $$\{PK(E)\} \cup \{\text{Partial Key of } W\}$$
* **Referential Integrity Rule:** The foreign key referencing the owner relation must specify `ON DELETE CASCADE` because weak entities are existence-dependent on their owners.

![Mapping Strong and Weak Entities (Slide 7)](../slides/figures/ch06-part1_p07.jpg)

### COMPANY Example:
* Weak entity type `DEPENDENT` with owner `EMPLOYEE` and partial key `Dependent_name`:
  $$\text{DEPENDENT}(\underline{\text{Essn}, \text{Dependent\_name}}, \text{Sex}, \text{Bdate}, \text{Relationship})$$
  - Foreign key: $\text{DEPENDENT.Essn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$.

---

## Step 3: Mapping of Binary 1:1 Relationship Types
*(Slides 8–13)*

For each binary 1:1 relationship type $R$ connecting entity types $S$ and $T$, choose one of three implementation strategies:

```mermaid
flowchart TD
    Choice{"1:1 Participation Pattern"}
    Choice -->|"One side Total, One side Partial<br>(e.g. MANAGES)"| A1["Approach 1: Foreign Key Approach<br>(Put FK in relation with TOTAL participation)"]
    Choice -->|"Both sides Total<br>(e.g. PERSON & PASSPORT)"| A2["Approach 2: Merged Relation Option<br>(Combine S and T into a single table)"]
    Choice -->|"Both sides Partial<br>or rare associations"| A3["Approach 3: Cross-Reference / Relation Option<br>(Create separate relationship table)"]
```

### Approach 1: Foreign Key Approach (Most Common, Slides 8–10)
1. Choose one relation (say $S$) and include the primary key of $T$ as a foreign key in $S$.
2. Include all simple attributes of relationship type $R$ in $S$.
3. **The Heuristic Rule:** Choose the entity type with **total participation** in $R$ to play the role of $S$.
   - *Rationale:* Placing the foreign key in the total participation relation eliminates `NULL` values in the foreign key column!
   - *Example (`MANAGES`):* Every department has a manager (total participation on `DEPARTMENT`), but not every employee manages a department (partial on `EMPLOYEE`).
   - $\implies$ Place `Mgr_ssn` and `Mgr_start_date` inside `DEPARTMENT`:
     $$\text{DEPARTMENT}(\underline{\text{Dnumber}}, \text{Dname}, \text{Mgr\_ssn}, \text{Mgr\_start\_date})$$
   - *Negative alternative:* If placed in `EMPLOYEE`, 95% of employee records would hold `NULL` in `Managed_dno` and `Mgr_start_date`.

### Approach 2: Merged Relation Option (Slide 11)
* Merge $S$, $T$, and $R$ into a single combined relation schema.
* *When to apply:* When **both entity types have total participation** and do not participate independently in many other relationships.
* *Example:* `PERSON` and `IDENTITY_CARD`:
  $$\text{PERSON\_ID}(\underline{\text{ID\#}}, \text{Name}, \text{PassportID}, \text{MotherName})$$

### Approach 3: Cross-Reference / Relationship Relation Option (Slides 12–13)
* Create a dedicated relation $R$ to represent the relationship.
* Include the primary keys of both $S$ and $T$ as foreign keys in $R$. One of the foreign keys serves as the primary key of $R$ (or both can be unique).
* *When to apply:* When both participations are partial, and instances of the relationship are infrequent, avoiding nulls entirely in both main tables.

---

## Step 4: Mapping of Binary 1:N Relationship Types
*(Slides 14–17)*

* For each regular binary 1:N relationship type $R$ between entity types $S$ (at the $N$-side) and $T$ (at the $1$-side):
  1. Identify the relation $S$ representing the entity type at the **$N$-side** (many-side).
  2. Include the primary key of relation $T$ as a **foreign key** in $S$.
  3. Include any simple attributes of relationship type $R$ as attributes of $S$.
* *Why on the $N$-side?*
  Because each entity on the $N$-side is related to at most one entity on the $1$-side, the foreign key value is single-valued and fits perfectly in a single row without repeating groups!

![Mapping 1:1 and 1:N Relationships (Slide 17)](../slides/figures/ch06-part1_p17.jpg)

### COMPANY Examples:
* **`WORKS_FOR` (1:N between `DEPARTMENT` and `EMPLOYEE`):**
  - $N$-side is `EMPLOYEE`. Include `Dno` in `EMPLOYEE` referencing `DEPARTMENT(Dnumber)`.
* **`CONTROLS` (1:N between `DEPARTMENT` and `PROJECT`):**
  - $N$-side is `PROJECT`. Include `Dnum` in `PROJECT` referencing `DEPARTMENT(Dnumber)`.
* **`SUPERVISION` (1:N recursive on `EMPLOYEE`):**
  - Include `Super_ssn` in `EMPLOYEE` referencing `EMPLOYEE(Ssn)`.

---

## Step 5: Mapping of Binary M:N Relationship Types
*(Slides 18–20)*

* For each regular binary M:N relationship type $R$ between entity types $S$ and $T$:
  1. Create a **new relation** $R$ (relationship relation / junction table).
  2. Include the primary keys of $S$ and $T$ as foreign keys in $R$.
  3. The **primary key of $R$** is the combination of both foreign keys:
     $$PK(R) = \{FK(S), FK(T)\}$$
  4. Include any simple attributes of relationship type $R$ as attributes of $R$.

![Mapping M:N WORKS_ON Relationship (Slide 20)](../slides/figures/ch06-part1_p20.jpg)

### COMPANY Example (`WORKS_ON`):
* M:N between `EMPLOYEE` and `PROJECT` with attribute `Hours`:
  $$\text{WORKS\_ON}(\underline{\text{Essn}, \text{Pno}}, \text{Hours})$$
  - $\text{Essn} \xrightarrow{FK} \text{EMPLOYEE(Ssn)}$
  - $\text{Pno} \xrightarrow{FK} \text{PROJECT(Pnumber)}$

---

## Step 6: Mapping of Multivalued Attributes
*(Slides 21–22)*

* In the formal relational model, First Normal Form (1NF) strictly prohibits multivalued attributes (lists/sets within a cell).
* For each multivalued attribute $A$ of entity type $E$:
  1. Create a **new relation** $R$.
  2. Include an attribute corresponding to $A$, plus the primary key $K$ of entity $E$ as a foreign key in $R$.
  3. The **primary key of $R$** is the composite combination:
     $$PK(R) = \{K, A\}$$
  4. If $A$ is composite, include all its simple components.

### COMPANY Example (`DEPT_LOCATIONS`):
* `DEPARTMENT` has multivalued attribute `{Locations}`:
  $$\text{DEPT\_LOCATIONS}(\underline{\text{Dnumber}, \text{Dlocation}})$$
  - $\text{Dnumber} \xrightarrow{FK} \text{DEPARTMENT(Dnumber)}$.

### Employee Skills Example (Slide 22):
* Entity `EMPLOYEE` with multivalued `{Skill}`:
  $$\text{EMPLOYEE}(\underline{\text{Employee\_ID}}, \text{Employee\_Name}, \text{Employee\_Address})$$
  $$\text{EMPLOYEE\_SKILL}(\underline{\text{Employee\_ID}, \text{Skill}})$$

---

## Step 7: Mapping of N-ary Relationship Types
*(Slides 23–25)*

* For each $n$-ary relationship type $Q$ where degree $n > 2$:
  1. Create a **new relation** $R$ to represent $Q$.
  2. Include as foreign key attributes in $R$ the primary keys of all $n$ participating entity types.
  3. Include any descriptive attributes of the $n$-ary relationship type.
  4. **Primary Key ($PK$):** Usually the combination of all $n$ foreign keys, unless specific cardinality constraints specify that a subset forms the key.

![Mapping Ternary SUPPLY Relationship (Slide 25)](../slides/figures/ch06-part1_p25.jpg)

### Ternary Example (`SUPPLY`):
* Connects `SUPPLIER` (`Sname`), `PART` (`Partno`), and `PROJECT` (`Projname`) with attribute `Quantity`:
  $$\text{SUPPLY}(\underline{\text{Sname}, \text{Partno}, \text{Projname}}, \text{Quantity})$$
  - Three foreign keys referencing the three participating relations.

---

## Summary Correspondence Table (ER $\longleftrightarrow$ Relational Model)
*(Slide 26)*

| ER Model Construct | Relational Model Equivalent | Implementation Mechanism |
| :--- | :--- | :--- |
| **Entity type** | Entity relation | Table with primary key |
| **1:1 relationship type** | Foreign key in total participant, or merge, or relationship table | Foreign key with `UNIQUE` constraint |
| **1:N relationship type** | Foreign key in the $N$-side relation | Foreign key column(s) |
| **M:N relationship type** | Relationship relation (Junction table) | Table with composite PK of two foreign keys |
| **$n$-ary relationship type** | Relationship relation | Table with $n$ foreign keys |
| **Simple attribute** | Column / Attribute | Column with domain |
| **Composite attribute** | Flattened set of simple columns | Exploded into atomic columns |
| **Multivalued attribute** | Separate child relation | Child table with composite PK `(Parent_PK, Attribute)` |
| **Value set** | Domain | Data type / Check constraint |
| **Key attribute** | Primary Key | `PRIMARY KEY` constraint |

---

## In-Class Movie Database Exercise
*(Slide 27)*

![Movie Database ER Exercise (Slide 27)](../slides/figures/ch06-part1_p27.jpg)

### Scenario Walkthrough & Solution
Consider an ER diagram for a movie production system:
1. `MOVIE` entity (strong): `Title`, `Year`, `Length`, `Plot_summary`. Candidate key `(Title, Year)`.
2. `DIRECTOR` entity (strong): `Director_ID`, `Name`, `Birth_date`.
3. `ACTOR` entity (strong): `Actor_ID`, `Name`, `Birth_date`.
4. `DIRECTS` (1:N relationship from `DIRECTOR` to `MOVIE`):
   - $N$-side is `MOVIE`. Place `Director_ID` as FK in `MOVIE`.
5. `ACTS_IN` (M:N relationship between `ACTOR` and `MOVIE` with attribute `Role`):
   - Create junction table `CASTING(Title, Year, Actor_ID, Role)` with composite PK `(Title, Year, Actor_ID)`.
6. Multivalued attribute `{Genre}` on `MOVIE`:
   - Create separate relation `MOVIE_GENRE(Title, Year, Genre)` with composite PK `(Title, Year, Genre)`.
