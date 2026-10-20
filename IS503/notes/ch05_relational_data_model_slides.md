# Chapter 5 — The Relational Data Model and Relational Database Constraints

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch05-The Relational Data Model and Relational Database Constraints.pdf](../slides/Ch05-The%20Relational%20Data%20Model%20and%20Relational%20Database%20Constraints.pdf) (40 slides, based on Elmasri & Navathe 6th/7th Ed.)  
> **Related Master Guide:** [week_05_relational_data_model_and_constraints.md](week_05_relational_data_model_and_constraints.md)  
> **Lecture Video Transcript & Study Notes:** [ch05_part1_lecture_transcript.md](ch05_part1_lecture_transcript.md)  
> **Prerequisites:** [Chapter 3 — ER Modeling](ch03_part1_er_model_slides.md), [Chapter 4 — EER Modeling](ch04_eer_model_slides.md)

---

## Table of Contents
1. [Chapter Outline](#chapter-outline)
2. [Relational Model Concepts & History](#relational-model-concepts--history)
3. [Informal vs. Formal Relational Terminology](#informal-vs-formal-relational-terminology)
4. [Mathematical Formal Definitions](#mathematical-formal-definitions)
   - [Domain](#domain)
   - [Relation Schema](#relation-schema)
   - [Tuple & Relation State](#tuple--relation-state)
   - [Characteristics & Notation](#characteristics--notation)
5. [Relational Integrity Constraints](#relational-integrity-constraints)
   - [Domain Constraints](#domain-constraints)
   - [Superkeys and Keys](#superkeys-and-keys)
   - [Candidate Keys & Primary Key Selection](#candidate-keys--primary-key-selection)
   - [Entity Integrity Constraint](#entity-integrity-constraint)
   - [Referential Integrity (Foreign Key) Constraint](#referential-integrity-foreign-key-constraint)
   - [Semantic Integrity Constraints](#semantic-integrity-constraints)
6. [The Relational Database Schema (COMPANY Database Example)](#the-relational-database-schema-company-database-example)
7. [Update Operations & Dealing with Constraint Violations](#update-operations--dealing-with-constraint-violations)
   - [INSERT Violations & Remedies](#insert-violations--remedies)
   - [DELETE Violations & Options (RESTRICT, CASCADE, SET NULL)](#delete-violations--options-restrict-cascade-set-null)
   - [MODIFY / UPDATE Violations](#modify--update-violations)
8. [In-Class Exercise 5.15 (Student Enrollment & Textbooks)](#in-class-exercise-515-student-enrollment--textbooks)
9. [Summary](#summary)

---

## Chapter Outline
*(Slide 2)*

1. **Relational Model Concepts:** Mathematical sets, relations, domains, schemas, tuples, states.
2. **Relational Model Constraints and Relational Database Schemas:** Key constraints, entity integrity, referential integrity (foreign keys).
3. **Update Operations and Dealing with Constraint Violations:** INSERT, DELETE, MODIFY operations and enforcement policies (RESTRICT, CASCADE, SET NULL).

---

## Relational Model Concepts & History
*(Slides 3–4)*

* The relational model of data represents data as a collection of relations based on formal mathematical set theory.
* **The Breakthrough:** Proposed by **Dr. Edgar F. Codd** (IBM Research) in his seminal 1970 paper:
  > *"A Relational Model of Data for Large Shared Data Banks"*, Communications of the ACM (June 1970).
* Dr. Codd's paper introduced declarative data access, decoupling applications from physical storage representations (physical data independence) and earning him the **ACM A.M. Turing Award** in 1981.
* In commercial practice, the relational model is universally implemented via **SQL** (Structured Query Language), which adopts the core relational paradigm with minor practical adjustments (such as multisets/bags instead of pure sets).

---

## Informal vs. Formal Relational Terminology
*(Slides 5, 7, 14)*

The power of the relational model lies in its ability to bridge intuitive, tabular user interfaces with rigorous mathematical set theory:

| Informal Concept | Formal Relational Term | Description / Intuition |
| :--- | :--- | :--- |
| **Table** | **Relation** | A two-dimensional structure representing an entity or relationship type |
| **Row** | **Tuple** | An ordered list of attribute values representing a single entity occurrence |
| **Column Header** | **Attribute Name** | The name of a role played by a given domain in the relation schema |
| **Data Type / Valid Values** | **Domain** | The underlying pool of atomic values from which attribute values are drawn |
| **Table Definition** | **Relation Schema** | $R(A_1, A_2, \dots, A_n)$ specifying relation name and attributes |
| **Populated Table** | **Relation State** | $r(R) = \{t_1, t_2, \dots, t_m\}$, the set of current tuples at a point in time |

![Figure 5.1 — STUDENT Relation Example (Slide 6)](../slides/figures/ch05_p06.jpg)

---

## Mathematical Formal Definitions
*(Slides 8–13, 15–16)*

### Domain
* A **domain** $D$ is a set of atomic (indivisible) values.
* Defined with a data type and semantic format:
  $$\text{dom}(\text{Cust-id}) = \{x \in \mathbb{Z} \mid 100000 \le x \le 999999\}$$
  $$\text{dom}(\text{Cust-name}) = \text{varchar}(25)$$
* Multiple attributes can share the same domain: e.g., `Invoice_Date` and `Payment_Date` both draw from domain `DATE`.

### Relation Schema
* Denoted by $R(A_1, A_2, \dots, A_n)$, where:
  - $R$ is the relation name.
  - $A_1, A_2, \dots, A_n$ are attributes.
  - Each attribute $A_i$ represents the role played by domain $\text{dom}(A_i)$ in schema $R$.
* **Degree (Arity):** The number of attributes $n$ in the schema.

### Tuple & Relation State
* An $n$-tuple $t$ is an ordered list of $n$ values:
  $$t = \langle v_1, v_2, \dots, v_n \rangle \quad \text{where each } v_i \in \text{dom}(A_i) \cup \{\text{NULL}\}$$
* **Relation State $r(R)$:** A mathematical subset of the Cartesian product of the attribute domains:
  $$r(R) \subseteq \text{dom}(A_1) \times \text{dom}(A_2) \times \dots \times \text{dom}(A_n)$$
* **Cardinality:** The number of tuples $|r(R)| = m$ currently stored in the relation.

#### Concrete Formal Example (Slide 12)
Let $R(A_1, A_2)$ with:
$$\text{dom}(A_1) = \{0, 1\}, \quad \text{dom}(A_2) = \{a, b, c\}$$
The Cartesian product has $2 \times 3 = 6$ possible tuples:
$$\text{dom}(A_1) \times \text{dom}(A_2) = \{\langle 0,a \rangle, \langle 0,b \rangle, \langle 0,c \rangle, \langle 1,a \rangle, \langle 1,b \rangle, \langle 1,c \rangle\}$$
A valid relation state $r(R)$ is any subset, e.g.:
$$r(R) = \{\langle 0, a \rangle, \langle 0, b \rangle, \langle 1, c \rangle\}$$

### Characteristics & Notation (Slides 15–16)
1. **Ordering of Tuples:** Tuples have **no order** in a relation. $r(R)$ is a mathematical set, not an array.
2. **Ordering of Values:** In the formal model, values in a tuple are ordered; in practice, attribute names map values without position dependence.
3. **Atomic Values (First Normal Form):** Composite and multivalued attributes are disallowed. Every attribute must hold a single atomic value.
4. **NULL Values:** Represent unknown, missing, or inapplicable attribute values.
5. **Component Notation:**
   - $t[A_i]$ or $t.A_i$ denotes the value of attribute $A_i$ in tuple $t$.
   - $t[A_u, A_v, \dots, A_w]$ denotes a subtuple of projected values.

---

## Relational Integrity Constraints
*(Slides 17–28)*

Integrity constraints are declarative business conditions that must hold true for **every valid relation state** $r(R)$.

```text
Relational Integrity Constraints
├── Implicit / Domain Constraints (Atomic values, data types)
├── Key Constraints (Superkey, Key, Candidate Key, Primary Key)
├── Entity Integrity (No NULL values in Primary Key)
├── Referential Integrity (Foreign Keys referencing valid Primary Keys)
└── Semantic Integrity Constraints (Business logic, Check assertions, Triggers)
```

### Key Constraints (Slides 18–21)
* **Superkey ($SK$):** A set of attributes of $R$ such that no two distinct tuples in any valid state $r(R)$ share identical values:
  $$\forall t_1, t_2 \in r(R), \; t_1 \ne t_2 \implies t_1[SK] \ne t_2[SK]$$
* **Key ($K$):** A **minimal** superkey. A superkey $K$ is a key if removing any single attribute $A \in K$ destroys the uniqueness property:
  $$K \text{ is a key} \iff K \text{ is a superkey} \land \forall A \in K, (K \setminus \{A\}) \text{ is NOT a superkey}$$
* **Candidate Keys:** If a relation possesses multiple minimal keys, each is a candidate key.
* **Primary Key ($PK$):** One candidate key designated as the default tuple identifier. Its attributes are **underlined** in schema diagrams.
  - *Selection heuristic:* Choose the candidate key with the smallest storage footprint and fewest composite attributes.

![CAR Table Candidate Keys (Slide 20)](../slides/figures/ch05_p20.jpg)

*Example:* `CAR(State, Reg#, SerialNo, Make, Model, Year)`
- $\text{Key}_1 = \{\text{State}, \text{Reg\#}\}$
- $\text{Key}_2 = \{\text{SerialNo}\}$
- $\{\text{SerialNo}, \text{Make}\}$ is a superkey, but **not a key** (redundant attribute `Make`).

---

### Entity Integrity Constraint
*(Slide 24)*

> [!IMPORTANT]
> **Entity Integrity Rule:**
> No primary key attribute $PK$ of any relation schema $R$ can contain a `NULL` value in any tuple of $r(R)$:
> $$\forall t \in r(R), \quad t[PK] \ne \text{NULL}$$
> If $PK$ is composite, **none** of its constituent attributes may be `NULL`.
>
> *Rationale:* Primary keys provide the fundamental logical identity of an individual real-world entity. A NULL key would mean an entity cannot be identified or differentiated from other entities.

---

### Referential Integrity (Foreign Key) Constraint
*(Slides 25–28)*

A constraint involving two relations: the **referencing relation** $R_1$ and the **referenced relation** $R_2$.

* Tuples in $R_1$ contain a set of attributes $FK$ (Foreign Key) that reference the primary key attributes $PK$ of $R_2$.
* **Formal Definition:** A foreign key constraint from $R_1.FK$ to $R_2.PK$ requires that:
  1. Attributes in $FK$ have the same domain(s) as primary key attributes $PK$.
  2. For every tuple $t_1 \in r_1(R_1)$, either:
     - $t_1[FK]$ matches the primary key value $t_2[PK]$ of some existing tuple $t_2 \in r_2(R_2)$, or
     - $t_1[FK]$ is `NULL` (if nulls are allowed on $FK$).
* **Graphical Representation:** A directed arc drawn from the foreign key attributes $R_1.FK$ pointing to the referenced primary key $R_2.PK$.

---

### Semantic Integrity Constraints
*(Slide 31)*

* Constraints dictated by business application logic that cannot be expressed purely through domain, key, or referential integrity rules.
* *Example:* *"The maximum number of hours an employee works across all projects cannot exceed 56 hours per week."*
* Specified using SQL `CHECK` constraints, schema-level `ASSERTION` statements, or active `TRIGGER` rules (Event-Condition-Action).

---

## The Relational Database Schema (COMPANY Database Example)
*(Slides 22–23, 29–30, 32–33)*

A relational database schema $S = \{R_1, R_2, \dots, R_m\}$ is a set of relation schemas representing an integrated database.

![COMPANY Database Relational Schema (Slide 23)](../slides/figures/ch05_p23.jpg)

### The 6 Relational Schemas of the COMPANY Database
1. $\text{EMPLOYEE}(\underline{\text{Ssn}}, \text{Fname}, \text{Minit}, \text{Lname}, \text{Bdate}, \text{Address}, \text{Sex}, \text{Salary}, \text{Super\_ssn}, \text{Dno})$
2. $\text{DEPARTMENT}(\underline{\text{Dnumber}}, \text{Dname}, \text{Mgr\_ssn}, \text{Mgr\_start\_date})$
3. $\text{DEPT\_LOCATIONS}(\underline{\text{Dnumber}, \text{Dlocation}})$
4. $\text{PROJECT}(\underline{\text{Pnumber}}, \text{Pname}, \text{Plocation}, \text{Dnum})$
5. $\text{WORKS\_ON}(\underline{\text{Essn}, \text{Pno}}, \text{Hours})$
6. $\text{DEPENDENT}(\underline{\text{Essn}, \text{Dependent\_name}}, \text{Sex}, \text{Bdate}, \text{Relationship})$

![Referential Integrity Constraints Diagram (Slide 30)](../slides/figures/ch05_p30.jpg)

### Referential Integrity Constraints (Foreign Keys)
* $\text{EMPLOYEE.Super\_ssn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$ (recursive foreign key)
* $\text{EMPLOYEE.Dno} \xrightarrow{FK} \text{DEPARTMENT.Dnumber}$
* $\text{DEPARTMENT.Mgr\_ssn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$
* $\text{DEPT\_LOCATIONS.Dnumber} \xrightarrow{FK} \text{DEPARTMENT.Dnumber}$
* $\text{PROJECT.Dnum} \xrightarrow{FK} \text{DEPARTMENT.Dnumber}$
* $\text{WORKS\_ON.Essn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$
* $\text{WORKS\_ON.Pno} \xrightarrow{FK} \text{PROJECT.Pnumber}$
* $\text{DEPENDENT.Essn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$

![Populated Database State for COMPANY (Slide 33)](../slides/figures/ch05_p33.jpg)

---

## Update Operations & Dealing with Constraint Violations
*(Slides 34–38)*

The relational database state changes through three fundamental update operations:
1. $\text{INSERT}$: Adds a new tuple to a relation.
2. $\text{DELETE}$: Removes an existing tuple from a relation.
3. $\text{MODIFY}$ (or $\text{UPDATE}$): Alters values in an existing tuple.

### Constraint Violation Summary Matrix
| Constraint | INSERT | DELETE | MODIFY (PK) | MODIFY (FK) | MODIFY (Ordinary) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Domain Constraint** | ❌ Can violate | — | — | — | ❌ Can violate |
| **Key Constraint** | ❌ Can violate | — | ❌ Can violate | — | — |
| **Entity Integrity** | ❌ Can violate | — | ❌ Can violate | — | — |
| **Referential Integrity**| ❌ Can violate | ❌ Can violate | ❌ Can violate | ❌ Can violate | — |

---

### INSERT Violations & Remedies (Slide 36)
* **Domain violation:** Inserting a negative salary or invalid date $\implies$ Reject the insert.
* **Key violation:** Inserting an `Ssn` that already exists in `EMPLOYEE` $\implies$ Reject the insert.
* **Entity Integrity violation:** Leaving primary key `Ssn` as `NULL` $\implies$ Reject the insert.
* **Referential Integrity violation:** Inserting an employee with `Dno = 99` when Department 99 does not exist $\implies$ Reject the insert or insert Department 99 first.

---

### DELETE Violations & Options (Slide 37)
A delete operation **cannot** violate domain, key, or entity integrity. It can **only** violate referential integrity (when other tuples reference the primary key of the tuple being deleted).

When deleting tuple $t$ from referenced relation $R_2$ causes referential integrity violations:
1. **RESTRICT (or REJECT):**
   - The default behavior.
   - Refuses to execute the deletion and issues an error if any foreign keys currently reference $t[PK]$.
2. **CASCADE:**
   - Automatically deletes all referencing tuples in child relations.
   - *Example:* Deleting an `EMPLOYEE` automatically cascades to delete all their records in `WORKS_ON` and `DEPENDENT`.
3. **SET NULL (or SET DEFAULT):**
   - Modifies the referencing foreign key values in child relations to `NULL` (or a designated default value).
   - *Example:* Deleting a `DEPARTMENT` sets `Dno` to `NULL` for all employees who worked in that department.

---

### MODIFY / UPDATE Violations (Slide 38)
* Updating an ordinary attribute (e.g., `Address`) can only violate domain constraints.
* Updating a **foreign key** is equivalent to an insert on the referencing side; it can violate referential integrity.
* Updating a **primary key** is conceptually equivalent to deleting the old tuple and inserting a new one. It can violate key constraints, entity integrity, and referential integrity (can cascade to update referencing foreign keys via `ON UPDATE CASCADE`).

---

## In-Class Exercise 5.15 (Student Enrollment & Textbooks)
*(Slide 40)*

![In-Class Exercise 5.15 (Slide 40)](../slides/figures/ch05_p40.jpg)

### Problem Specification
Consider the following relation schemas for a university database:
* $\text{STUDENT}(\underline{\text{SSN}}, \text{Name}, \text{Major}, \text{Bdate})$
* $\text{COURSE}(\underline{\text{Course\#}}, \text{Cname}, \text{Dept})$
* $\text{ENROLL}(\underline{\text{SSN}, \text{Course\#}, \text{Quarter}}, \text{Grade})$
* $\text{BOOK\_ADOPTION}(\underline{\text{Course\#}, \text{Quarter}, \text{Book\_ISBN}})$
* $\text{TEXT}(\underline{\text{Book\_ISBN}}, \text{Book\_Title}, \text{Publisher}, \text{Author})$

### Architectural Solution & Foreign Key Arcs
1. **`ENROLL` Foreign Keys:**
   - $\text{ENROLL.SSN} \xrightarrow{FK} \text{STUDENT.SSN}$
   - $\text{ENROLL.Course\#} \xrightarrow{FK} \text{COURSE.Course\#}$
2. **`BOOK_ADOPTION` Foreign Keys:**
   - $\text{BOOK\_ADOPTION.Course\#} \xrightarrow{FK} \text{COURSE.Course\#}$
   - $\text{BOOK\_ADOPTION.Book\_ISBN} \xrightarrow{FK} \text{TEXT.Book\_ISBN}$

```text
STUDENT (SSN, Name, Major, Bdate)
   ▲
   │ FK
ENROLL (SSN, Course#, Quarter, Grade)
          │ FK
          ▼
COURSE (Course#, Cname, Dept)
   ▲
   │ FK
BOOK_ADOPTION (Course#, Quarter, Book_ISBN)
                                    │ FK
                                    ▼
                             TEXT (Book_ISBN, Book_Title, Publisher, Author)
```

---

## Summary
*(Slide 39)*
* Relational model represents data as formal relations (subsets of domain Cartesian products).
* Strict integrity rules:
  1. **Domain:** atomic values within defined types.
  2. **Key:** uniqueness + minimality.
  3. **Entity Integrity:** primary keys never null.
  4. **Referential Integrity:** foreign keys reference valid primary keys or remain null.
* Update operations must be governed by declarative repair policies: `RESTRICT`, `CASCADE`, `SET NULL`.
