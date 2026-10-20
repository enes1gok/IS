# Week 5: The Relational Data Model & Relational Database Constraints

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Textbook Reference:** Ramez Elmasri & Shamkant B. Navathe, *Fundamentals of Database Systems*, Chapter 5 (The Relational Data Model and Relational Database Constraints)  
> **Associated Slides:** [Ch05-The Relational Data Model and Relational Database Constraints.pdf](../slides/Ch05-The%20Relational%20Data%20Model%20and%20Relational%20Database%20Constraints.pdf) (40 slides, Prof. Dr. Tuğba Taşkaya Temizel)  
> **Slide-by-Slide Notes:** [ch05_relational_data_model_slides.md](ch05_relational_data_model_slides.md)  
> **Lecture Video Transcript & Study Notes:** [ch05_part1_lecture_transcript.md](ch05_part1_lecture_transcript.md)  
> **Prerequisite Knowledge:** Conceptual Data Modeling ([Ch. 3 ER](ch03_part1_er_model_slides.md) & [Ch. 4 EER](ch04_eer_model_slides.md))

---

## 1. 🎯 Executive Context & The "Why It Matters" Angle

Prior to 1970, enterprise data systems relied on **hierarchical** (tree-structured, e.g., IBM IMS) and **network** (graph-structured, e.g., CODASYL DBTG) database models. In these legacy architectures, logical data representation was inextricably entangled with physical storage pointers, record hashing, and disk block addresses. A programmer writing a query had to navigate physical disk paths manually (`GET FIRST`, `GET NEXT WITHIN PARENT`). If a database administrator added a secondary index or reorganized a file on disk, existing application software broke immediately.

In June 1970, mathematician and computer scientist **Dr. Edgar F. Codd** published his revolutionary paper:
> *"A Relational Model of Data for Large Shared Data Banks"*, Communications of the ACM.

Codd proposed abstracting data completely away from physical hardware structures into a mathematically rigorous formalism: **relations based on first-order predicate logic and set theory**.

```mermaid
flowchart TD
    subgraph Conceptual["1. Conceptual Schema (ER / EER)"]
        ER["Entities, Relationships, Attributes, Multiplicities"]
    end
    subgraph Logical["2. Logical Schema (Relational Model)"]
        RM["Relations, Tuples, Domains, Integrity Constraints (PK, FK)"]
    end
    subgraph Physical["3. Physical Storage Engine"]
        PHY["B+ Trees, Heap Files, Hash Indexes, Disk Pages"]
    end
    Conceptual -->|"Mapping (Ch. 6)"| Logical
    Logical -->|"DBMS Engine Abstraction (Physical Data Independence)"| Physical
```

Mastery of Chapter 5 establishes the bedrock for:
1. **ER-to-Relational Mapping (Chapter 6):** Translating abstract conceptual entity types and diamond relationships into concrete relations and foreign keys.
2. **Relational Algebra & SQL (Chapters 7 & 8):** Performing mathematical set transformations and declarative queries.
3. **Normalization Theory (Chapters 10 & 11):** Diagnosing update anomalies and decomposing schemas into optimal normal forms (BCNF, 3NF).

---

## 2. 🧠 Mathematical Foundations of the Relational Model

### 2.1 Domains, Tuples, and Cartesian Products
* **Domain ($D$):** A set of atomic (indivisible) scalar values with an associated data type and format.
  $$\text{dom}(A) = \{v \in \mathbb{U} \mid \text{valid}(v)\}$$
* **Relation Schema ($R$):** Denoted $R(A_1, A_2, \dots, A_n)$, where $R$ is the relation name and $A_i$ are attribute names designating the semantic role played by domain $\text{dom}(A_i)$.
* **Arity (Degree):** The number of attributes $n = |R|$.
* **Cartesian Product:** The universe of all conceivable ordered tuples formed from the domains:
  $$\mathcal{U} = \text{dom}(A_1) \times \text{dom}(A_2) \times \dots \times \text{dom}(A_n) = \{\langle v_1, v_2, \dots, v_n \rangle \mid v_i \in \text{dom}(A_i)\}$$
* **Relation State ($r(R)$):** A finite subset of the Cartesian product:
  $$r(R) \subseteq \text{dom}(A_1) \times \text{dom}(A_2) \times \dots \times \text{dom}(A_n)$$
  where $|r(R)| = m$ represents the current **cardinality** (number of tuples) of the relation.

---

### 2.2 Mathematical Sets vs. SQL Tables
While relational theory is built on mathematical sets, commercial SQL implements **multisets (bags)**:

| Theoretical Relational Model | Commercial SQL Implementation | Architectural Consequence |
| :--- | :--- | :--- |
| Tuples in a relation are strictly distinct (no duplicate tuples) | Tables permit duplicate rows unless a `PRIMARY KEY` or `UNIQUE` constraint is enforced | SQL allows `SELECT` queries to return bags unless `DISTINCT` is specified |
| Tuples are completely unordered ($\{t_1, t_2\} = \{t_2, t_1\}$) | Stored rows have physical disk ordering (heap order or clustered index order) | SQL queries require an explicit `ORDER BY` clause to guarantee deterministic sorting |
| Attributes in a tuple are mapped by attribute name | Columns are often referenced by 1-based index (e.g., `ORDER BY 1, 2`) | Relational independence requires accessing columns exclusively by name |
| Values are strictly atomic (First Normal Form) | Standard scalar types, but modern SQL supports JSON, arrays, and composite XML | Pure relational operations require flattening composite attributes |

---

## 3. 🛡️ The Hierarchy of Relational Integrity Constraints

Integrity constraints are declarative assertions that prevent databases from entering invalid or inconsistent states.

```mermaid
flowchart TD
    IC["Relational Integrity Constraints"]
    IC --> DC["1. Domain Constraints<br>(Data type, range, atomic values)"]
    IC --> KC["2. Key Constraints<br>(Superkey uniqueness & minimality)"]
    IC --> EC["3. Entity Integrity<br>(Primary key attributes CANNOT be NULL)"]
    IC --> RC["4. Referential Integrity<br>(Foreign keys reference valid primary keys or NULL)"]
    IC --> SC["5. Semantic / Enterprise Constraints<br>(Business rules, CHECK, ASSERTIONs, Triggers)"]
```

### 3.1 Superkeys vs. Candidate Keys vs. Primary Keys

Let $SK \subseteq R$ be a subset of attributes of relation schema $R$:
1. **Superkey ($SK$):**
   $$\forall t_1, t_2 \in r(R), \quad (t_1 \ne t_2) \implies (t_1[SK] \ne t_2[SK])$$
   *Uniqueness Property:* No two distinct tuples can ever agree on all attributes in $SK$.
2. **Key ($K$):** A superkey that satisfies the **minimality property**:
   $$\forall A \in K, \quad (K \setminus \{A\}) \text{ is NOT a superkey}$$
   Removing any attribute destroys the uniqueness property.
3. **Candidate Key:** Any minimal key of $R$.
4. **Primary Key ($PK$):** One candidate key chosen by the database architect as the primary logical identifier for tuples in $R$.

> [!NOTE]
> **Mathematical Theorem on Keys:**
> - Every key is a superkey.
> - Not every superkey is a key.
> - If $K$ is a key, any superset $S \supset K$ is guaranteed to be a superkey, but can never be a key.

---

### 3.2 Entity Integrity: The Prohibition of NULLs in Primary Keys

$$\forall t \in r(R), \quad \forall A \in PK(R), \quad t[A] \ne \text{NULL}$$

* **Why does Entity Integrity prohibit NULL?**
  Primary keys provide the fundamental logical identity of an individual real-world entity. In set theory, an element without an identity cannot be differentiated from other elements. If a primary key contained NULL, we could not distinguish multiple tuples with NULL keys, nor could child relations reference those tuples via foreign keys.

---

### 3.3 Referential Integrity & Foreign Keys

Referential integrity governs the logical relationships between relations:
* Let $R_1$ be the **referencing relation** and $R_2$ be the **referenced relation**.
* A set of attributes $FK \subseteq R_1$ is a **Foreign Key** referencing $PK(R_2)$ if:
  1. Attributes in $FK$ share the identical domains as attributes in $PK(R_2)$.
  2. For every tuple $t_1 \in r_1(R_1)$, either:
     $$t_1[FK] = t_2[PK] \quad \text{for some tuple } t_2 \in r_2(R_2)$$
     $$\text{OR } t_1[FK] = \langle \text{NULL}, \dots, \text{NULL} \rangle$$

```mermaid
erDiagram
    EMPLOYEE {
        char(9) Ssn PK
        varchar(15) Fname
        varchar(15) Lname
        int Dno FK "References DEPARTMENT(Dnumber)"
        char(9) Super_ssn FK "References EMPLOYEE(Ssn)"
    }
    DEPARTMENT {
        int Dnumber PK
        varchar(15) Dname
        char(9) Mgr_ssn FK "References EMPLOYEE(Ssn)"
    }
    EMPLOYEE ||--o{ DEPARTMENT : "works for"
    DEPARTMENT ||--o| EMPLOYEE : "managed by"
    EMPLOYEE |o--o{ EMPLOYEE : "supervises"
```

---

## 4. ⚡ Update Operations & Constraint Repair Policies

Relational states mutate via three primitive operations: $\text{INSERT}$, $\text{DELETE}$, and $\text{UPDATE}$ (or $\text{MODIFY}$).

### 4.1 Update Hazard Matrix

| Operation | Target Relation | Domain Violation | Key Violation | Entity Integrity | Referential Integrity |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`INSERT`** | Referencing ($R_1$) | ⚠️ Value out of type | ⚠️ Duplicate PK | ⚠️ NULL in PK | ⚠️ Non-existent FK target |
| **`INSERT`** | Referenced ($R_2$) | ⚠️ Value out of type | ⚠️ Duplicate PK | ⚠️ NULL in PK | 🟢 Safe |
| **`DELETE`** | Referencing ($R_1$) | 🟢 Safe | 🟢 Safe | 🟢 Safe | 🟢 Safe |
| **`DELETE`** | Referenced ($R_2$) | 🟢 Safe | 🟢 Safe | 🟢 Safe | ⚠️ Children reference deleted PK |
| **`UPDATE` (PK)**| Referenced ($R_2$) | ⚠️ Type mismatch | ⚠️ Duplicate PK | ⚠️ Set to NULL | ⚠️ Children orphaned |
| **`UPDATE` (FK)**| Referencing ($R_1$) | ⚠️ Type mismatch | 🟢 Safe | 🟢 Safe | ⚠️ New FK does not exist |

---

### 4.2 Declarative Enforcement Policies for Foreign Key Violations

When a referenced tuple $t_2 \in R_2$ is deleted or has its primary key altered, existing child tuples in referencing relation $R_1$ become invalid. SQL provides three declarative repair mechanisms:

```mermaid
flowchart TD
    DEL["DELETE tuple from DEPARTMENT (e.g. Dnumber = 5)"]
    DEL --> R["RESTRICT / NO ACTION<br>(Default: Abort transaction if employees exist in Dept 5)"]
    DEL --> C["CASCADE<br>(Automatically DELETE all employees working in Dept 5)"]
    DEL --> S["SET NULL / SET DEFAULT<br>(Keep employees, but update EMPLOYEE.Dno = NULL)"]
```

1. **`RESTRICT` (or `NO ACTION`):**
   - Strictly rejects the delete or update operation if any dependent child tuples exist.
   - *Best for:* Preventing accidental destruction of active enterprise entities (e.g., cannot delete an active department while employees are assigned to it).
2. **`CASCADE`:**
   - Propagates the operation down the dependency graph.
   - Deleting a parent automatically deletes all dependent child records.
   - *Best for:* Weak entities and composite components (e.g., deleting an `EMPLOYEE` cascades to delete their `DEPENDENT` and `WORKS_ON` tuples).
3. **`SET NULL` (or `SET DEFAULT`):**
   - Automatically sets the foreign key attributes of all dependent child tuples to `NULL` (or a configured default).
   - *Requires:* Foreign key attribute must not have a `NOT NULL` constraint.
   - *Best for:* Optional associations (e.g., deleting a department sets `EMPLOYEE.Dno = NULL` until reassignment).

---

## 5. 🎯 High-Yield Exam & Quiz Preparation Questions

### Question 1 (Theoretical Proof: Keys vs Superkeys)
* **Prompt:** Let $R(A, B, C, D, E)$ be a relation schema. Suppose $\{A, B\}$ is a candidate key. Is $\{A, B, C\}$ a candidate key? Is it a superkey? Explain formally.
* **Master Solution:**
  - $\{A, B, C\}$ is **definitely a superkey** because it contains the key $\{A, B\}$ as a subset. By definition of superkeys, since no two tuples can agree on $\{A, B\}$, no two tuples can agree on $\{A, B, C\}$.
  - $\{A, B, C\}$ is **NOT a candidate key** because it violates the **minimality property**. Removing attribute $C$ yields $\{A, B\}$, which is still unique. Therefore, $\{A, B, C\}$ is a non-minimal superkey.

### Question 2 (Entity Integrity Edge Cases)
* **Prompt:** A database architect defines relation `PROJECT_ASSIGNMENT(ProjID, EmpSSN, Role, Hours)` with composite primary key `{ProjID, EmpSSN}`. A new intern joins the team before an official SSN is issued. Can the administrator insert `('P101', NULL, 'Intern', 20)`?
* **Master Solution:**
  - **No.** This insert directly violates the **Entity Integrity Constraint**.
  - In a composite primary key, **every constituent attribute** is strictly prohibited from holding a `NULL` value. No part of a primary key may be null.

### Question 3 (Delete Anomaly Resolution)
* **Prompt:** In the COMPANY database, `WORKS_ON(Essn, Pno, Hours)` has foreign keys `Essn` referencing `EMPLOYEE.Ssn` and `Pno` referencing `PROJECT.Pnumber`. If an architect specifies `ON DELETE SET NULL` for `Essn`, will SQL accept this table definition?
* **Master Solution:**
  - **No.** In `WORKS_ON`, `Essn` is part of the composite primary key `(Essn, Pno)`.
  - By Entity Integrity, primary key attributes cannot contain `NULL`. Specifying `ON DELETE SET NULL` on an attribute that belongs to the primary key creates an impossible, self-contradictory constraint. The only valid deletion policies for primary key foreign keys are `ON DELETE CASCADE` or `ON DELETE RESTRICT`.
