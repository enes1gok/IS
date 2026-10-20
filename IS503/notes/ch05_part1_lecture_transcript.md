# Chapter 5 (Part 1) — Lecture Video Transcript & Study Notes

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Topic:** The Relational Data Model & Relational Database Constraints — Formal Relational Theory, Domains, Tuples, Cartesian Products, Superkeys vs. Keys, Entity Integrity, Referential Integrity (Foreign Keys), Semantic Constraints, and Update Operations (INSERT, DELETE, MODIFY Violations & Repair Policies)  
> **Associated Slides:** [Ch05-The Relational Data Model and Relational Database Constraints.pdf](../slides/Ch05-The%20Relational%20Data%20Model%20and%20Relational%20Database%20Constraints.pdf) (40 slides, based on Elmasri & Navathe 6th/7th Ed.)  
> **Slide-by-Slide Notes:** [ch05_relational_data_model_slides.md](ch05_relational_data_model_slides.md)  
> **Master Study Guide:** [week_05_relational_data_model_and_constraints.md](week_05_relational_data_model_and_constraints.md)  
> **Prerequisites:** [Chapter 3 (Part 1)](ch03_part1_lecture_transcript.md), [Chapter 3 (Part 2)](ch03_part2_lecture_transcript.md), [Chapter 4 (EER)](ch04_lecture_transcript.md)  
> **Next Chapter (ER/EER-to-Relational Mapping):** [Chapter 6 (Part 1) Slide Notes](ch06_part1_er_to_relational_mapping_slides.md) | [Week 6 Master Guide](week_06_er_and_eer_to_relational_mapping.md)  

---

## Table of Contents
1. [Lecture Overview & Context](#lecture-overview--context)
2. [1. Historical Foundation & Codd's Relational Revolution](#1-historical-foundation--codds-relational-revolution)
3. [2. Informal Tabular Concepts vs. Formal Mathematical Model](#2-informal-tabular-concepts-vs-formal-mathematical-model)
   - [2.1 Terminology Mapping](#21-terminology-mapping)
   - [2.2 The STUDENT Relation Example](#22-the-student-relation-example)
   - [2.3 Natural vs. Artificial (Surrogate) Keys](#23-natural-vs-artificial-surrogate-keys)
4. [3. Mathematical Formalism: Domains, Tuples, and Cartesian Products](#3-mathematical-formalism-domains-tuples-and-cartesian-products)
   - [3.1 Attribute Domains and Semantic Roles](#31-attribute-domains-and-semantic-roles)
   - [3.2 Tuples, Notation, and Degree (Arity)](#32-tuples-notation-and-degree-arity)
   - [3.3 Relation State as a Subset of Cartesian Product](#33-relation-state-as-a-subset-of-cartesian-product)
   - [3.4 The 2-Attribute Binary Cartesian Product Walkthrough](#34-the-2-attribute-binary-cartesian-product-walkthrough)
5. [4. Characteristics of Relations & Tuple Notation](#4-characteristics-of-relations--tuple-notation)
   - [4.1 Atomicity & Indivisibility (First Normal Form — 1NF)](#41-atomicity--indivisibility-first-normal-form--1nf)
   - [4.2 Semantics of the NULL Value](#42-semantics-of-the-null-value)
   - [4.3 Tuple Component and Sub-tuple Notation ($t[A_i]$, $t[A_u, A_v, A_w]$)](#43-tuple-component-and-sub-tuple-notation-tai-tau-av-aw)
6. [5. Relational Integrity Constraints](#5-relational-integrity-constraints)
   - [5.1 Domain Constraints](#51-domain-constraints)
   - [5.2 Superkeys vs. Keys (Minimal Superkeys)](#52-superkeys-vs-keys-minimal-superkeys)
   - [5.3 Candidate Keys and Primary Key Selection](#53-candidate-keys-and-primary-key-selection)
   - [5.4 Relational Database Schema Definition](#54-relational-database-schema-definition)
   - [5.5 Entity Integrity Constraint](#55-entity-integrity-constraint)
   - [5.6 Referential Integrity (Foreign Key) Constraints](#56-referential-integrity-foreign-key-constraints)
7. [6. COMPANY Database Walkthrough: Referential Integrity Arcs](#6-company-database-walkthrough-referential-integrity-arcs)
   - [6.1 The Relational Schema](#61-the-relational-schema)
   - [6.2 Audit of Every Referential Arc](#62-audit-of-every-referential-arc)
   - [6.3 Populated Database State & Cross-Table References](#63-populated-database-state--cross-table-references)
8. [7. Semantic (Enterprise) Integrity Constraints](#7-semantic-enterprise-integrity-constraints)
9. [8. Update Operations & Dealing with Constraint Violations](#8-update-operations--dealing-with-constraint-violations)
   - [8.1 Overview of Update Operations](#81-overview-of-update-operations)
   - [8.2 INSERT Operations & Potential Violations](#82-insert-operations--potential-violations)
   - [8.3 DELETE Operations & Violation Repair Actions (RESTRICT, CASCADE, SET NULL)](#83-delete-operations--violation-repair-actions-restrict-cascade-set-null)
   - [8.4 MODIFY / UPDATE Operations](#84-modify--update-operations)
   - [8.5 Summary Matrix of Constraint Violations & Enforcement Actions](#85-summary-matrix-of-constraint-violations--enforcement-actions)
10. [9. In-Class Exercise 5.15 Walkthrough (Student Textbook Schema)](#9-in-class-exercise-515-walkthrough-student-textbook-schema)
11. [10. Key Takeaways & Exam Pitfalls](#10-key-takeaways--exam-pitfalls)
12. [11. Full Verbatim Lecture Transcript](#11-full-verbatim-lecture-transcript)

---

## Lecture Overview & Context

This lecture marks the crucial transition in **IS 503** from **Conceptual Data Modeling** (ER / EER in Chapters 3 and 4) to the **Logical Relational Data Model** (Chapter 5, based on Elmasri & Navathe). Prof. Dr. Tuğba Taşkaya Temizel guides students through:
1. **The Mathematical Foundations of Relations:** How Dr. Edgar F. Codd applied set theory and Cartesian products to decouple logical querying from physical hardware pointers.
2. **Formal vs. Informal Terminology:** Translating intuitive tables, rows, and columns into formal relations, tuples, domains, and schemas.
3. **The Exact Theory of Keys:** Mathematical distinction between superkeys, minimal candidate keys, and primary keys, and why superkeys become indispensable during schema normalization.
4. **Relational Integrity Constraints:** The three core structural constraints (Key, Entity Integrity, Referential Integrity / Foreign Keys) plus Domain and Semantic/Enterprise rules.
5. **Architectural Audit of the COMPANY Database:** Tracing all directed referential integrity arcs, recursive manager relationships (`Super_ssn`), and weak entity dependencies.
6. **Update Anomalies & DBMS Repair Actions:** Handling constraint violations during `INSERT`, `DELETE`, and `MODIFY` operations via `RESTRICT`, `CASCADE`, and `SET NULL`.
7. **Preparation for In-Class Exercise 5.15:** Analyzing foreign key dependencies across courses, enrollments, book adoptions, and textbooks.

---

## 1. Historical Foundation & Codd's Relational Revolution

Prior to 1970, enterprise database systems relied heavily on **hierarchical** (tree-structured, e.g., IBM IMS) and **network** (graph-structured, e.g., CODASYL DBTG) data models. In these legacy architectures, database access code was inextricably bound to physical storage pointers and disk record layouts. If an engineer added a secondary index or reorganized record clustering on disk, existing software applications broke immediately.

In June 1970, **Dr. Edgar F. Codd** (mathematician and researcher at IBM San Jose Research Laboratory) published his seminal paper:
> *"A Relational Model of Data for Large Shared Data Banks"*, Communications of the ACM (Vol. 13, No. 6, June 1970).

```mermaid
flowchart LR
    A["Legacy Data Models<br>(Hierarchical / Network)"] -->|"Tangled with physical disk pointers & records"| B["Zero Physical Data Independence<br>(Application code breaks on disk reorganizations)"]
    C["Dr. E.F. Codd (1970)<br>IBM Research Paper"] -->|"Mathematical relations based on set theory"| D["Full Physical Data Independence<br>(Declarative access decoupled from storage)"]
    D --> E["1981 ACM A.M. Turing Award<br>& Modern SQL DBMS Industry"]
```

### Why Codd's Paper Revolutionized the Field
* **Mathematical Foundation:** Codd treated data management not as pointer chasing across disk blocks, but as mathematical relations governed by **first-order predicate logic** and **set theory**.
* **Physical Data Independence:** Logical queries specify *what* data to retrieve rather than *how* or from *which disk block* to navigate to it. The DBMS internal storage engine handles indexes, B+ trees, and hashing invisibly.
* **Turing Award Recognition:** For this theoretical breakthrough, Dr. Codd received the prestigious **ACM A.M. Turing Award** in 1981.
* **Commercial SQL Reality:** In commercial practice, the relational model is implemented through **SQL** (Structured Query Language). While pure relational theory operates strictly on mathematical sets (distinct elements, unordered), commercial SQL implements **multisets (bags)** to improve operational performance and permit duplicates unless constrained.

---

## 2. Informal Tabular Concepts vs. Formal Mathematical Model

### 2.1 Terminology Mapping

The relational model excels because it offers an intuitive tabular view to human users and developers, while maintaining a rigorous mathematical definition underneath:

| Informal Concept | Formal Relational Model Term | Mathematical Meaning / Operational Intuition |
| :--- | :--- | :--- |
| **Table** | **Relation** | A mathematical subset of the Cartesian product of attribute domains: $r(R) \subseteq \text{dom}(A_1) \times \dots \times \text{dom}(A_n)$. |
| **Row** / Record | **Tuple** | An ordered list of $n$ values: $t = \langle v_1, v_2, \dots, v_n \rangle$, representing a single real-world entity or relationship instance. |
| **Column Header** | **Attribute Name** | The name of a role played by a given domain in relation schema $R$. |
| **Data Type / Permitted Values** | **Domain** | The underlying pool of atomic, scalar values from which attribute values are drawn. |
| **Table Definition (Structure)** | **Relation Schema** | Denoted $R(A_1, A_2, \dots, A_n)$, specifying the relation name $R$ and its attributes. |
| **Populated Table (Current Rows)** | **Relation State** | Denoted $r(R) = \{t_1, t_2, \dots, t_m\}$, the set of valid tuples currently stored in relation $R$ at a given snapshot in time. |

---

### 2.2 The STUDENT Relation Example

![Figure 5.1 — STUDENT Relation Example (Slide 6)](../slides/figures/ch05_p06.jpg)

The instructor demonstrates these definitions using the `STUDENT` table:
* **Relation Schema:**
  $$\text{STUDENT}(\text{Name}, \underline{\text{SSN}}, \text{Home\_phone}, \text{Address}, \text{Office\_phone}, \text{Age}, \text{GPA})$$
* **Degree (Arity):** $n = 7$ attributes.
* **Relation State:** Contains 5 tuples ($m = 5$), each representing a distinct student entity.
* **Key Attribute:** `SSN` uniquely identifies each student row in the table.

---

### 2.3 Natural vs. Artificial (Surrogate) Keys

The instructor highlights a frequent practical database design decision:
* **Natural Key:** A real-world attribute that inherently identifies the entity (e.g., Social Security Number, National Identity Number, or Student Number assigned by METU Student Affairs).
* **Artificial / Surrogate Key:** A system-generated sequential integer or UUID (e.g., auto-incrementing row ID starting at 1 and progressing to infinity: $1, 2, 3, \dots, \infty$).
  * *Instructor Note:* Surrogate keys are frequently introduced when natural keys are composite, excessively long, or subject to privacy constraints, giving each row a compact, immutable integer identity.

---

## 3. Mathematical Formalism: Domains, Tuples, and Cartesian Products

```mermaid
flowchart TD
    subgraph Domains["Attribute Domains"]
        D1["dom(A₁) = {0, 1}"]
        D2["dom(A₂) = {a, b, c}"]
    end
    
    subgraph Cartesian["Cartesian Product: dom(A₁) × dom(A₂)"]
        CP["Universe of ALL Possible Combinations (2 × 3 = 6)<br>⟨0, a⟩, ⟨0, b⟩, ⟨0, c⟩, ⟨1, a⟩, ⟨1, b⟩, ⟨1, c⟩"]
    end
    
    subgraph State["Relation State r(R) ⊆ dom(A₁) × dom(A₂)"]
        RS["Actual Populated Database State (Subset)<br>{ ⟨0, a⟩, ⟨0, b⟩, ⟨1, c⟩ }<br>Cardinality |r(R)| = 3, Degree = 2"]
    end
    
    D1 & D2 --> CP
    CP -->|"Subset Selection"| RS
```

### 3.1 Attribute Domains and Semantic Roles

A **Domain** $D$ is a set of atomic, indivisible values. A domain is formally specified by:
* A data type (e.g., integer, character string, date, boolean).
* A semantic specification and formatting rules.

*Examples:*
* $\text{dom}(\text{CustomerID}) = \text{6-digit integer}$ ($100000 \le x \le 999999$).
* $\text{dom}(\text{Address}) = \text{character string with maximum 40 characters}$.
* $\text{dom}(\text{Phone}) = \text{character string conforming to area code + telephone format}$.

> [!IMPORTANT]
> **Attribute as a Role Played by a Domain:**  
> An attribute name $A_i$ designates the *semantic role* played by domain $D$ in schema $R$.  
> **Multiple attributes can share the exact same domain:** For instance, in an `INVOICE` relation, both `Invoice_Date` and `Payment_Date` draw from the domain `DATE`, but they signify completely different business events.

---

### 3.2 Tuples, Notation, and Degree (Arity)

* A **Tuple** $t$ is an ordered list of $n$ values enclosed in angle brackets:
  $$t = \langle v_1, v_2, \dots, v_n \rangle \quad \text{where each } v_j \in \text{dom}(A_j) \cup \{\text{NULL}\}$$
* An **$n$-tuple** contains exactly $n$ values.
  * *Example:* A row in `CUSTOMER` is a **4-tuple**:
    $$t = \langle 105492, \text{'Ali Yilmaz'}, \text{'Cankaya Ankara'}, \text{'0312-555-1234'} \rangle$$
* **Degree (Arity):** The number of attributes $n = |R|$ in the relation schema.
* **Cardinality:** The current number of tuples $m = |r(R)|$ in the relation state.

---

### 3.3 Relation State as a Subset of Cartesian Product

Formally, given a relation schema $R(A_1, A_2, \dots, A_n)$, a relation state $r(R)$ is a mathematical **subset of the Cartesian product** of the domains of all its attributes:

$$r(R) \subseteq \text{dom}(A_1) \times \text{dom}(A_2) \times \dots \times \text{dom}(A_n)$$

The Cartesian product $\prod_{i=1}^n \text{dom}(A_i)$ represents the **maximum possible state space**—every theoretically conceivable combination of values that could ever exist. The actual database state $r(R)$ at any moment in time is a tiny, valid subset reflecting real-world facts.

---

### 3.4 The 2-Attribute Binary Cartesian Product Walkthrough

The instructor presents a concrete educational example to demystify the Cartesian product:

Suppose relation schema $R$ contains two attributes: $A_1$ and $A_2$.
* $\text{dom}(A_1) = \{0, 1\}$ (e.g., a medical binary indicator: illness absent `0` or present `1`).
* $\text{dom}(A_2) = \{a, b, c\}$ (e.g., patient category code).

#### Step 1: Compute the Cartesian Product
$$\text{dom}(A_1) \times \text{dom}(A_2) = \{(0, a), (0, b), (0, c), (1, a), (1, b), (1, c)\}$$
* The maximum possible number of tuples that could ever be stored in relation $R$ is:
  $$|\text{dom}(A_1)| \times |\text{dom}(A_2)| = 2 \times 3 = 6$$

#### Step 2: Establish Boundary Conditions
* Can $A_1$ ever take the value $2$ or $3$? **No.** That violates the domain constraint $\text{dom}(A_1)$.
* Can $A_2$ ever take the value $d$ or $e$? **No.** That violates the domain constraint $\text{dom}(A_2)$.
* Can the relation state contain 7 tuples? **No.** The Cartesian product limits the universe to at most 6 distinct tuples.

#### Step 3: Current Populated Relation State
A valid relation state $r(R)$ at a given moment might be:
$$r(R) = \{(0, a), (0, b), (1, c)\}$$
* Here, $|r(R)| = 3$ (cardinality is 3, a 3-tuple state of 2-tuples).

---

## 4. Characteristics of Relations & Tuple Notation

### 4.1 Atomicity & Indivisibility (First Normal Form — 1NF)

Every value in a tuple must be **atomic** (indivisible) relative to the relational engine:
* A tuple component cannot contain a list, a set, or a nested relation (no repeating groups).
* *Instructor Guidance on Normalization:* You should never overload an attribute by packing multiple separate business meanings into a single string (e.g., storing `"Ankara-06-TR"` in one field). Such design shortcuts lead directly to update anomalies and must be decomposed during normalization.

---

### 4.2 Semantics of the NULL Value

The relational model includes a special marker **NULL** representing:
1. **Unknown Value:** The value exists, but is currently missing or unrecorded (e.g., a student's home phone number is not provided).
2. **Inapplicable Value:** The attribute does not apply to this specific entity (e.g., `Apartment_Number` for a single-family villa, or `College_Degree` for an elementary school child).
3. **Withheld / Private Value:** The data exists but cannot be disclosed.

---

### 4.3 Tuple Component and Sub-tuple Notation ($t[A_i]$, $t[A_u, A_v, A_w]$)

* **Single Component:** Let $t \in r(R)$. The value of attribute $A_i$ in tuple $t$ is denoted:
  $$t[A_i] \quad \text{or} \quad t.A_i$$
* **Sub-tuple:** The projection of tuple $t$ onto an ordered list of attributes $\langle A_u, A_v, A_w \rangle$ is denoted:
  $$t[A_u, A_v, A_w] = \langle t[A_u], t[A_v], t[A_w] \rangle$$

---

## 5. Relational Integrity Constraints

Relational constraints are formal rules that must hold for **all valid relation states** in a database.

```mermaid
flowchart TD
    Constraints["Relational Constraints"]
    
    subgraph SingleRelation["Single-Relation Constraints"]
        DC["1. Domain Constraints<br>(Values ∈ dom(A) ∪ {NULL})"]
        KC["2. Key Constraints<br>(Superkey uniqueness & minimal key)"]
        EC["3. Entity Integrity Constraint<br>(PK attributes cannot contain NULL)"]
    end
    
    subgraph InterRelation["Inter-Relation Constraints"]
        RC["4. Referential Integrity Constraint<br>(Foreign Key references existing PK or NULL)"]
    end
    
    subgraph Enterprise["Application-Level"]
        SC["5. Semantic Integrity Constraints<br>(CHECK, Assertions, Triggers, e.g. Max 56 hrs/wk)"]
    end
    
    Constraints --> SingleRelation
    Constraints --> InterRelation
    Constraints --> Enterprise
```

---

### 5.1 Domain Constraints

Every value $v$ appearing in a tuple $t$ under attribute $A$ must belong to the domain $\text{dom}(A)$, or be NULL (if NULL is permissible for attribute $A$):
$$\forall t \in r(R), \quad t[A] \in \text{dom}(A) \cup \{\text{NULL}\}$$

---

### 5.2 Superkeys vs. Keys (Minimal Superkeys)

The distinction between a **superkey** and a **minimal key** is a cornerstone of relational database theory and normalization:

```mermaid
flowchart TD
    subgraph SK["Superkey (SK)"]
        SKDef["Satisfies Uniqueness Property ONLY:<br>∀ t₁, t₂ ∈ r(R), (t₁ ≠ t₂) ⟹ (t₁[SK] ≠ t₂[SK])"]
        
        subgraph K["Key (Minimal Superkey)"]
            KDef["Satisfies BOTH:<br>1. Uniqueness Property<br>2. Minimality Property (Removing ANY attribute breaks uniqueness)"]
        end
    end
```

#### Mathematical Definitions:
1. **Superkey ($SK$):** A subset of attributes $SK \subseteq R$ satisfying the **uniqueness property**:
   $$\forall t_1, t_2 \in r(R), \quad (t_1 \ne t_2) \implies (t_1[SK] \ne t_2[SK])$$
   * No two distinct tuples in any valid relation state can ever have the exact same combination of values for $SK$.
2. **Key ($K$):** A superkey that additionally satisfies the **minimality property**:
   $$\forall A \in K, \quad (K \setminus \{A\}) \text{ is NOT a superkey}$$
   * Removing even a single attribute from $K$ completely destroys the uniqueness property.

#### The Instructor's Real-World Examples:

##### Example 1: The EMPLOYEE Table
* Attribute `SSN` is a **key** (minimal superkey). You cannot remove `SSN` and still identify the row uniquely.
* The combination $\{\text{SSN}, \text{Name}\}$ is a **superkey**, but **NOT a minimal key**:
  * If you know the SSN and employee name (`"123, Ali"` vs. `"456, Veli"`), it certainly identifies the row uniquely.
  * However, `Name` is completely redundant! If you remove `Name`, `SSN` alone still identifies the tuple.
  * Therefore, $\{\text{SSN}, \text{Name}\}$ is a superkey, but not a key.

##### Example 2: The CAR Relation Schema

![CAR Table Candidate Keys (Slide 20)](../slides/figures/ch05_p20.jpg)

$$\text{CAR}(\text{State}, \text{Reg\#}, \text{Serial\#}, \text{Make}, \text{Model}, \text{Year})$$

* **Candidate Key 1:** $\{\text{State}, \text{Reg\#}\}$ (composite key — both attributes required).
* **Candidate Key 2:** $\{\text{Serial\#}\}$ (single-attribute key).
* Both are minimal keys (and therefore also superkeys).
* **Superkey (non-minimal):** $\{\text{Serial\#}, \text{Make}\}$ is a superkey, but **NOT a key**, because removing `Make` leaves `Serial#`, which already identifies the tuple uniquely.
* **Why can't `Make` be a key?**
  * The instructor points out duplicates in the `Make` column (e.g., multiple `"Oldsmobile"` cars).
  * If a query asks for the car where `Make = 'Oldsmobile'`, the DBMS returns multiple tuples. You cannot distinguish which car is being referenced.

#### Fundamental Theorems on Keys:
1. **Every key is a superkey, but not every superkey is a key.**
2. **Any superset of a key is guaranteed to be a superkey.**
3. **A minimal superkey is a key.**

> [!TIP]
> **Why do we need superkeys if keys are minimal?**  
> Prof. Temizel emphasizes: *In schema normalization and legacy database audits, we rarely know in advance whether a given set of attributes is minimal. We start with the assumption that a candidate identifier is a superkey, and we systematically test for redundant attributes to prune it down to a minimal key.*

---

### 5.3 Candidate Keys and Primary Key Selection

* **Candidate Keys:** When a relation schema has multiple minimal keys, each is termed a **candidate key** (e.g., in `CAR`, both $\{\text{State}, \text{Reg\#}\}$ and $\{\text{Serial\#}\}$ are candidate keys).
* **Primary Key ($PK$):** The database architect designates exactly one candidate key as the official identifier of tuples.
  * In schema notation, the primary key attributes are **underlined**.
* **Selection Heuristics:**
  1. **Storage Minimality:** Choose the candidate key with the smallest total byte size or fewest attributes (e.g., choosing single-attribute integer `Serial#` over composite string $\{\text{State}, \text{Reg\#}\}$).
  2. **Immutability:** Choose an identifier whose values never or rarely change.
* *Critical Designer Rule:* Although only the primary key is underlined, the designer **must record all candidate keys**, because normal form validation (3NF, BCNF) requires inspecting all candidate keys, not just the primary key!

---

### 5.4 Relational Database Schema Definition

A **relational database schema** $S$ is a set of relation schemas that belong to the same enterprise database, along with a set of integrity constraints ($IC$):

$$S = \{R_1, R_2, \dots, R_m\} \quad \text{and} \quad IC$$

A database state $DB$ of $S$ is the collection of relation states:
$$DB = \{r_1(R_1), r_2(R_2), \dots, r_m(R_m)\}$$
The database state is **valid** if and only if each $r_i$ satisfies all constraints in $IC$.

---

### 5.5 Entity Integrity Constraint

The primary key attributes $PK$ of each relation schema $R$ in $S$ cannot contain NULL values in any tuple:

$$\forall t \in r(R), \quad \forall A \in PK, \quad t[A] \ne \text{NULL}$$

* If the primary key is composite, **no component attribute of the primary key may be NULL**.
* **Theoretical Rationale:** Primary key values are the fundamental mechanism for distinguishing individual tuples in a relation. If a primary key attribute were NULL, the DBMS could no longer determine tuple identity or resolve references to that row.

---

### 5.6 Referential Integrity (Foreign Key) Constraints

Unlike key and entity integrity (which constrain a single relation in isolation), **referential integrity is an inter-relational constraint** governing relationships between two relations:

```mermaid
sequenceDiagram
    participant R1 as Referencing Relation R₁ (e.g. EMPLOYEE)
    participant R2 as Referenced Relation R₂ (e.g. DEPARTMENT)
    
    Note over R1, R2: Referential Integrity Rule:
    Note over R1: R₁.FK must either match an existing R₂.PK or be NULL
    
    R1->>R2: Dno = 5 (Matches Dnumber = 5 in DEPARTMENT) ✅ Valid
    R1->>R2: Dno = NULL (Employee not yet assigned to any department) ✅ Valid
    R1--xR2: Dno = 99 (No department 99 exists in DEPARTMENT!) ❌ Violation!
```

#### Formal Definition:
Let relation schemas $R_1$ (referencing relation) and $R_2$ (referenced relation) have attributes such that a subset $FK \subseteq R_1$ references primary key $PK_2 \subseteq R_2$:
1. Attributes in $FK$ have the same domain(s) as the primary key attributes $PK_2$.
2. For every tuple $t_1 \in r_1(R_1)$, either:
   $$t_1[FK] = \text{NULL} \quad \text{or} \quad \exists t_2 \in r_2(R_2) \text{ such that } t_1[FK] = t_2[PK_2]$$

#### Instructor's Core Design Insights:
* **The "Database Islands" Warning:** If you add an attribute (like `SSN` in a dependent table) without establishing an explicit foreign key reference to `EMPLOYEE`, you create isolated data islands. Duplicated attributes without relational links cause catastrophic inconsistencies.
* **Creation Sequencing:** The referenced relation and its primary key instance must exist *before* a referencing tuple can point to it. You cannot assign an employee to Department 2 if Department 2 has not yet been inserted into `DEPARTMENT`.
* **Permissibility of NULL Foreign Keys:** A foreign key value *can* be NULL (unless constrained by `NOT NULL`). For example, when a new employee is hired but has not yet been allocated to a specific department, `Dno` is set to NULL.

---

## 6. COMPANY Database Walkthrough: Referential Integrity Arcs

### 6.1 The Relational Schema

![COMPANY Relational Schema (Slide 23)](../slides/figures/ch05_p23.jpg)

The standard COMPANY relational database schema consists of 6 relation schemas:
* $\text{EMPLOYEE}(\text{Fname}, \text{Minit}, \text{Lname}, \underline{\text{Ssn}}, \text{Bdate}, \text{Address}, \text{Sex}, \text{Salary}, \text{Super\_ssn}, \text{Dno})$
* $\text{DEPARTMENT}(\underline{\text{Dname}}, \underline{\text{Dnumber}}, \text{Mgr\_ssn}, \text{Mgr\_start\_date})$ *(both Dname and Dnumber are candidate keys; Dnumber is selected as PK)*
* $\text{DEPT\_LOCATIONS}(\underline{\text{Dnumber}, \text{Dlocation}})$
* $\text{PROJECT}(\text{Pname}, \underline{\text{Pnumber}}, \text{Plocation}, \text{Dnum})$
* $\text{WORKS\_ON}(\underline{\text{Essn}, \text{Pno}}, \text{Hours})$
* $\text{DEPENDENT}(\underline{\text{Essn}, \text{Dependent\_name}}, \text{Sex}, \text{Bdate}, \text{Relationship})$

---

### 6.2 Audit of Every Referential Arc

![Referential Integrity Constraints Diagram for COMPANY (Slide 30)](../slides/figures/ch05_p30.jpg)

In relational schema diagrams, referential integrity constraints are represented as **directed arcs originating from the foreign key attributes in the referencing relation and terminating at the primary key of the referenced relation**:

```mermaid
flowchart TD
    EMP["EMPLOYEE<br><u>Ssn</u>, Super_ssn, Dno"]
    DEPT["DEPARTMENT<br><u>Dnumber</u>, Mgr_ssn"]
    DEPT_LOC["DEPT_LOCATIONS<br><u>Dnumber</u>, <u>Dlocation</u>"]
    PROJ["PROJECT<br><u>Pnumber</u>, Dnum"]
    WORKS["WORKS_ON<br><u>Essn</u>, <u>Pno</u>"]
    DEP["DEPENDENT<br><u>Essn</u>, <u>Dependent_name</u>"]
    
    EMP -->|"1. Super_ssn (Recursive: Boss)"| EMP
    EMP -->|"2. Dno (Works For)"| DEPT
    DEPT -->|"3. Mgr_ssn (Manages)"| EMP
    DEPT_LOC -->|"4. Dnumber"| DEPT
    PROJ -->|"5. Dnum (Controls)"| DEPT
    WORKS -->|"6. Essn"| EMP
    WORKS -->|"7. Pno"| PROJ
    DEP -->|"8. Essn (Identifying FK)"| EMP
```

#### Detailed Breakdown of Each Arc:
1. **`EMPLOYEE.Super_ssn` $\to$ `EMPLOYEE.Ssn` (Recursive Self-Reference):**
   * Represents the 1:N recursive supervision relationship.
   * `Super_ssn` points back to `Ssn` within the same `EMPLOYEE` table.
   * The top-level executive (CEO / President) has `Super_ssn = NULL`.
2. **`EMPLOYEE.Dno` $\to$ `DEPARTMENT.Dnumber`:**
   * Represents the 1:N "works for" relationship connecting an employee to their department.
3. **`DEPARTMENT.Mgr_ssn` $\to$ `EMPLOYEE.Ssn`:**
   * Represents the 1:1 "manages" relationship. The department manager must be an existing employee.
4. **`DEPT_LOCATIONS.Dnumber` $\to$ `DEPARTMENT.Dnumber`:**
   * Result of mapping the multivalued attribute `Locations` of `DEPARTMENT` into a separate relation.
5. **`PROJECT.Dnum` $\to$ `DEPARTMENT.Dnumber`:**
   * Identifies the controlling department for each project.
6. **`WORKS_ON.Essn` $\to$ `EMPLOYEE.Ssn`:**
   * First half of the M:N relationship junction table. Ensures project assignments reference valid employees.
7. **`WORKS_ON.Pno` $\to$ `PROJECT.Pnumber`:**
   * Second half of the M:N relationship junction table. Ensures project assignments reference valid projects.
8. **`DEPENDENT.Essn` $\to$ `EMPLOYEE.Ssn`:**
   * Identifying foreign key of the weak entity type `DEPENDENT`. If the employee tuple is deleted, dependent records cannot remain independently.

---

### 6.3 Populated Database State & Cross-Table References

![Populated Database State for COMPANY (Slide 33)](../slides/figures/ch05_p33.jpg)

The populated database state represents the union of all relation states:
$$DB = \{r(\text{EMPLOYEE}), r(\text{DEPARTMENT}), r(\text{DEPT\_LOCATIONS}), r(\text{PROJECT}), r(\text{WORKS\_ON}), r(\text{DEPENDENT})\}$$
Every single tuple in the database satisfies all 8 referential integrity arcs simultaneously.

---

## 7. Semantic (Enterprise) Integrity Constraints

**Semantic integrity constraints** (also called business rules or enterprise constraints) reflect application-specific logic that cannot be expressed purely through keys, entity integrity, or foreign keys:
* *Example:* "An employee may not work more than 56 hours per week across all assigned projects."
* *Example:* "A department manager's salary must be greater than the salary of all subordinates in that department."
* *Example:* "No employee under the age of 18 may be assigned to Project X."

### How Semantic Constraints are Implemented:
* Cannot be visualized as structural arrows in basic relational schema diagrams.
* Implemented in modern SQL DBMS engines via:
  1. Column/Table `CHECK` constraints (e.g., `CHECK (Hours <= 56)`).
  2. SQL `CREATE ASSERTION` (general declarative assertions over multiple tables).
  3. Active database **Triggers** (`BEFORE INSERT/UPDATE`) and stored procedures.

---

## 8. Update Operations & Dealing with Constraint Violations

### 8.1 Overview of Update Operations

The state of a relational database changes dynamically through three fundamental operations:
1. **`INSERT`:** Adds a new tuple $t$ to relation $R$.
2. **`DELETE`:** Removes an existing tuple $t$ from relation $R$.
3. **`MODIFY` (UPDATE):** Changes values of one or more attributes in an existing tuple $t$ of $R$.

Whenever an update operation is executed, the DBMS must ensure that the new database state does not violate any relational constraints.

---

### 8.2 INSERT Operations & Potential Violations

An `INSERT` operation can potentially violate **any of the four core constraints**:
1. **Domain Constraint:** If an inserted attribute value does not belong to the domain (e.g., entering letter `'D'` when domain is `{'A', 'B', 'C'}`).
2. **Key Constraint:** If the primary key (or candidate key) value in the new tuple already exists in an existing tuple in the relation.
3. **Entity Integrity:** If the primary key attribute value is NULL.
4. **Referential Integrity:** If a foreign key attribute value references a primary key that does not exist in the referenced relation (e.g., inserting an employee with `Dno = 99` when Department 99 does not exist).

*Remedy for INSERT Violations:* The DBMS **rejects** (aborts) the operation and returns an error.

---

### 8.3 DELETE Operations & Violation Repair Actions (RESTRICT, CASCADE, SET NULL)

A `DELETE` operation **can only violate Referential Integrity**!
*(Deleting a tuple can never violate domain constraints, key uniqueness, or entity integrity within that same table).*

A referential integrity violation occurs when the tuple being deleted has a primary key that is currently referenced by foreign keys in other relations.

```mermaid
flowchart TD
    DEL["Attempting to DELETE a Referenced Tuple<br>(e.g., Delete Department 5)"]
    
    DEL --> R["Option 1: RESTRICT (Reject)<br>DBMS aborts delete operation if referencing records exist.<br>Default behavior in standard SQL."]
    DEL --> C["Option 2: CASCADE<br>DBMS automatically deletes all referencing tuples!<br>⚠️ Dangerous: Deleting department propagates to delete projects, etc."]
    DEL --> SN["Option 3: SET NULL / SET DEFAULT<br>DBMS updates referencing foreign keys to NULL or a default value.<br>(e.g. Set employees' Dno to NULL or to default general dept 1)"]
```

#### The Three Repair Options in Detail:
1. **`RESTRICT` (Reject Deletion):**
   * The DBMS refuses to delete the tuple as long as referencing tuples exist.
   * *Example:* If you attempt to delete Department 5, the DBMS blocks the operation because employees and projects still reference `Dnumber = 5`.
2. **`CASCADE` (Propagate Deletion):**
   * The DBMS automatically deletes all referencing tuples in child tables.
   * *Instructor Warning on Cascading:* Prof. Temizel warns designers to exercise extreme caution:
     > *"If an employee leaves the company and you delete their record, do you want to delete all projects they worked on? Absolutely not! You might cascade-delete their `WORKS_ON` or `DEPENDENT` entries, but the `PROJECT` itself must remain intact. Improper cascading destroys corporate data."*
3. **`SET NULL` (or `SET DEFAULT`):**
   * The DBMS sets the foreign key attributes of all referencing tuples to `NULL` (or a designated default value).
   * *Example:* If Department 5 is closed, the `Dno` of all employees who worked in Department 5 is updated to `NULL` (or set to a default general department `1`), keeping the employees in the database while decoupling them from the closed department.

---

### 8.4 MODIFY / UPDATE Operations

The violations caused by a `MODIFY` operation depend strictly on which attribute is being modified:
1. **Updating an Ordinary Attribute:**
   * Can only violate **Domain Constraints** and `NOT NULL` rules.
2. **Updating a Foreign Key Attribute:**
   * Can violate **Referential Integrity** if the new FK value does not exist in the referenced relation.
3. **Updating a Primary Key Attribute:**
   * Updating a primary key is conceptually equivalent to a **`DELETE` followed by an `INSERT`**:
     * The delete phase on the old PK value may violate referential integrity in referencing tables (governed by `ON UPDATE RESTRICT`, `CASCADE`, or `SET NULL`).
     * The insert phase with the new PK value may violate key uniqueness, entity integrity (no NULL), or domain constraints.

---

### 8.5 Summary Matrix of Constraint Violations & Enforcement Actions

| Operation | Domain Constraint | Key Constraint | Entity Integrity | Referential Integrity | DBMS Enforcement Options |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`INSERT`** | ⚠️ Can violate | ⚠️ Can violate | ⚠️ Can violate | ⚠️ Can violate | **Reject** insertion (default) |
| **`DELETE`** | ❌ No | ❌ No | ❌ No | ⚠️ Can violate | **RESTRICT** (reject), **CASCADE** (propagate delete), or **SET NULL / DEFAULT** |
| **`MODIFY` (Regular Col)** | ⚠️ Can violate | ❌ No | ❌ No | ❌ No | **Reject** update |
| **`MODIFY` (Foreign Key)** | ⚠️ Can violate | ❌ No | ❌ No | ⚠️ Can violate | **Reject** update |
| **`MODIFY` (Primary Key)** | ⚠️ Can violate | ⚠️ Can violate | ⚠️ Can violate | ⚠️ Can violate | Treated as **DELETE + INSERT**; apply `ON UPDATE CASCADE / RESTRICT / SET NULL` |

---

## 9. In-Class Exercise 5.15 Walkthrough (Student Textbook Schema)

![In-Class Exercise 5.15 Schema (Slide 40)](../slides/figures/ch05_p40.jpg)

At the conclusion of the lecture, Prof. Temizel assigns **Exercise 5.15** for students to study and prepare for next week's collaborative workshop.

### Schema Specification:
1. $\text{STUDENT}(\underline{\text{SSN}}, \text{Name}, \text{Major}, \text{Bdate})$
2. $\text{COURSE}(\underline{\text{Course\#}}, \text{Cname}, \text{Dept})$
3. $\text{ENROLL}(\underline{\text{SSN}, \text{Course\#}, \text{Quarter}}, \text{Grade})$
4. $\text{BOOK\_ADOPTION}(\underline{\text{Course\#}, \text{Quarter}, \text{Book\_ISBN}})$
5. $\text{TEXT}(\underline{\text{Book\_ISBN}}, \text{Book\_Title}, \text{Publisher}, \text{Author})$

### Referential Integrity Arcs:
* $\text{ENROLL.SSN} \xrightarrow{FK} \text{STUDENT.SSN}$
* $\text{ENROLL.Course\#} \xrightarrow{FK} \text{COURSE.Course\#}$
* $\text{BOOK\_ADOPTION.Course\#} \xrightarrow{FK} \text{COURSE.Course\#}$
* $\text{BOOK\_ADOPTION.Book\_ISBN} \xrightarrow{FK} \text{TEXT.Book\_ISBN}$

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

## 10. Key Takeaways & Exam Pitfalls

1. **Relation vs. Table:** A relation is a set of tuples with no duplicates and no order; a SQL table is a multiset (bag) with physical row ordering unless constrained.
2. **Superkey vs. Minimal Key:**
   * Every key is a superkey.
   * Adding any attribute to a key yields a superkey, but **never** a minimal key.
   * `Make` alone cannot be a key in `CAR` because duplicate makes exist (`"Oldsmobile"`).
3. **Entity Integrity:** Primary key attributes **cannot be NULL**, whether single-attribute or composite.
4. **Referential Integrity:** Foreign keys can be NULL (if an employee has not yet been assigned a department), but if non-NULL, they **must** reference an existing primary key in the referenced relation.
5. **Updating Primary Keys:** Always remember that modifying a PK is internally executed as a **DELETE followed by an INSERT**, meaning it inherits the full hazard profile of both operations.

---

## 11. Full Verbatim Lecture Transcript

<details>
<summary>Click to expand / collapse the full verbatim lecture transcript</summary>

```text
Hello everyone, in today's lecture we are going to learn relational data model and relational database constraints. First of all, we are going to see the basic concepts and also the database schemas, and we are going to see what are the problems with respect to operations and dealing with constraint violations.

So the relational model of data is based on the concept of a relation. The strength of the relational approach to data management comes from the formal foundation provided by the theory of relations. So we will review the essentials of the formal relational model in this chapter, and in practice, there is a standard model based on SQL. We are going to do this SQL later on.

A relation is a mathematical concept based on the ideas of sets. The model was first proposed by Dr. E.F. Codd of IBM Research in 1970 in the following paper, and this paper caused a major revolution in the field of database management and earned Dr. Codd the ACM Turing Award.

Informally, a relation looks like a table of values. A relation typically contains a set of rows, and the data elements in each row represent certain facts that correspond to a real-world entity and relationship. In the formal model, rows are called tuples. Each column has a column header that gives an indication of the meaning of the data items in that column, and in the formal model, the column header is called an attribute name.

So here we see an example: it's just like you create a table in Excel, right? So we have the relation name, so it actually corresponds to the schema name we have studied before. Here we have Student, and we have the attributes which are defined as columns: Name, Social Security Number, Phone Number, Address, Office Number, Age, and GPA score. Tuples correspond to rows, as you can see, and we have the instances.

In each table, we have a key of the relation. So each row has a value of the data item that uniquely identifies that row in the table; it's called the key. In the Student table, Social Security Number is the key. If you think about our system, your student number will be the key.

Sometimes row IDs or sequential numbers are assigned as key to identify the rows in a table. They are called artificial key or surrogate key. They actually start such as like from 1, and they are actually incremented by 1 and go up to infinite.

The schema or description of a relation is denoted with capital R, and we have A1, A2 corresponding to attributes. So R is the name of the relation, and the attributes of the relation are A1, A2, and An. So for example, we have Customer relation, and Customer has Customer ID, Customer Name, Address, and Phone Number.

Each attribute has a domain or a set of values with values. For example, domain of Customer ID is a 6-digit number. So when you define it in the relational table, you have to define, for example, Address is character string like 40 characters, or Phone Number again has a specific number of digits. These are called domains.

A tuple is an ordered set of values enclosed in the angle brackets. Each value is derived from an appropriate domain. A row in the Customer relation is a 4-tuple and consists of the four values. For example, as you can see, we start with the Customer ID, followed by the Name, the Address, and the Telephone Number. This is called a 4-tuple as it has four values. A tuple, in other words, a row in the Customer relation. A relation is a set of such tuples.

Each attribute is the name of a role played by a domain D in the schema R. The attribute name designates the role played by a domain in a relation. For example, attribute Customer Name is defined over the domain of character strings of max length 25. So the role played by strings in the Customer relation is the name of a customer. Several attributes may have the same domain. The domain Date may be used to define two attributes named Invoice Date or Payment Date with different meanings.

A relation state, small r of the schema capital R(A1, A2, ..., An), is a set of n-tuples where each n-tuple ti is an ordered list of n values, and each vj is an element of the domain Aj or NULL. A relation state is a subset of the Cartesian product of the domains of all attributes in R. So the Cartesian product gives the largest possible state.

So if you just look at this example with here, the state of Student contains tuple 1, tuple 2, 3, 4, and 5. So it means that it includes all these five, you know, tuples. In other words, we call it it has five 7-tuples; 7 here corresponds to the number of attributes.

Now we are going to actually dig into the Cartesian product issue more. Assume that we have a relation comprising two attributes, and in relation schema we have domain A1 comprising 0 and 1—so it's actually like whether you have an illness or not, okay? Or it could be A2, the domain could be a, b, c; so it's categories contributing, right? So it takes either one of these values.

So when it comes to relation, you know the sets, all the possible combinations could be either the instances—in other words, the tuple will have (0, a), (0, b), (0, c), (1, a), (1, b), or (1, c). There is no possibility that a specific row will take another value, okay? So you can actually have up to six number of tuples based on these domains. So the relation state, small r, will be the subset of or equal to the domain of A1 Cartesian product of domain A2.

In other words, there are only six possibilities we can see in the specific relation; we can't see more. For example, we can't see A1 will take 2 or 3, or domain A2 cannot be d or e; it can only take 3 values. Therefore, the state of that specific relation can be up to six or less. Maybe you will have only (0, a) or (0, b), okay?

So as you can see here, the set, the view in that relation at the moment could be (0, a), (0, b), or (1, c). So this is just one possible state or population or extension r of the relation R defined over A1 and A2. So it has three 2-tuples.

Formally, given R(A1, A2, ..., An), the small r, the state, could be the subset and equal to the Cartesian product of the included attribute domains, okay? So this capital R is the schema of the relation. When we actually refer to R before the parenthesis, it refers to the name of the relation, and within the parenthesis, we are seeing the attributes of the relation. And when we actually make use of small r, it specifies a specific state or value or population of the relation capital R.

So definitions in summary: we have, for example, table, and formally it's relation. If you think about an Excel table, we have column header; formally in relational databases, it corresponds to attribute. All possible column values correspond to the domain. The row corresponds to tuple formally, and table definition corresponds to schema of relation. A populated table corresponds to the state of the relation in formal terms.

So we are going to study characteristics of relations. Values in a tuple: all values are considered atomic, indivisible. So each value in a tuple must be from the domain of the attribute for that column. In other words, it means the following: the values that you have chosen in an attribute should not be divisible. You should not actually put a lot of meaning into a specific attribute. We are going to actually later on study normalization; that is also a bad practice.

A special NULL value is used to represent values that are unknown or inapplicable to certain tuples. So from now on, we are going to refer to component values of a tuple t by t[Ai] or t.Ai. This is the value vi of attribute Ai for tuple t. So similarly, t[Au, Av, Aw] refers to the sub-tuple of t containing the values of attributes Au, Av, Aw respectively in t.

Constraints are conditions that must hold on all valid relation states. So there are three main types of constraints in the relational model:
1. Key constraints
2. Entity integrity constraints
3. Referential integrity constraints

Another implicit constraint is the domain constraint: every value in a tuple must be from the domain of this attribute, or it could be NULL if allowed for that attribute. So in other words, if there is a specific category for that attribute, it cannot be something other than that attribute value. So we call this the domain constraint.

Now we are going to study all these three constraints, like key, entity integrity, and referential integrity constraints.

First, I would like to clarify two terms: the first one is a superkey. A superkey is the set of attributes of R with the following condition: when you're actually working with the relation, no tuples having the superkey will have the same value, and they will still identify the individual tuples.

A key is the minimal superkey. A key is a superkey K such that removal of any attribute from K results in a set of attributes that is not a superkey.

Let me show you an example: if you remember our employee example, we had Social Security Number as the key, right? So this is our primary key, but it's also a minimal key, because I can't actually discard any attribute from it, right? However, Social Security Number and Name together, they could actually be called like a superkey. In other words, if I just remove Name from this superkey, it is going to still identify the same tuples, right? So if you think about it, Social Security Number still identifies the tuples uniquely, but when I have like Ali, Veli, if I add their names, they will still point out to the same tuples. So it won't change the meaning; it won't change the identification, okay?

So you may actually wonder why we need superkeys and minimal keys. We are going to use superkeys in the normalization process a lot, because we may end up with a bad design, or maybe we are working with older databases. So it doesn't matter; your assumption to begin with always is that the key that you are dealing with has a possibility that it can be a superkey, okay? Or maybe it won't be the key at all. Therefore, this meaning is important.

Another example: consider the Car relation schema. We have State, Registration Number, Serial Number, Make, Model, Year. So it has two keys: the first one we have State and Registration Number, and key 2 is Serial Number. Don't forget that each minimal key can be also called as a superkey as well, okay? So both are also superkeys of Car. But Serial Number and Make is a superkey, but not a key! Because Serial Number is the minimal key, okay? Whenever I add different attributes on top of it, it will not change the fact that it is still going to identify the same tuple, okay? But it will be a superkey; this Make will be redundant. So when I remove this one, it still is able to identify the tuple.

So in general, any key is a superkey, but not vice versa. Any set of attributes that includes a key is a superkey. A minimal superkey is the key.

So we can see the Car set in this example: we have License Plate Number, Engine Serial Number, Make, and Model. License Plate Number uniquely identifies this tuple and that one and that one. This is the key; this is my minimal key. So on top of it, let's actually choose Make, because there are some duplications in the Make field, like Oldsmobile and so forth.

So when I actually use the key License Plate Number and Make together, Texas ABC and so forth together, again this is going to identify the same tuple. If I use this one together with Oldsmobile, it's going to identify the same tuple as well. I can't use Make as a key, right? Because Oldsmobile, when I actually try to refer to a tuple where Make is Oldsmobile, it's going to return me two tuples! I don't know which one I am referring to. But when I actually combine it with the license number, I can easily identify the tuples uniquely.

If a relation has several candidate keys, one is chosen to be the primary key, and the primary key attributes are underlined. So that's what I'm referring to: there could be other ones, the candidate keys. In your ER diagram, if you are obliged to do so, you can actually just note them down, okay?

So consider the Car relation schema: we have the Serial Number, but of course I know that the other two, State and Registration Number, could be a potential candidate key, but I just underline only one of them. But you have to write them down somewhere, because in the normalization step, you have to work with all the keys, not only the primary key! We are actually working with both primary keys and candidate keys.

So the primary key value is used to uniquely identify each tuple in a relation, so it provides tuple identity. And generally, the rule is to choose as primary key the smallest of the candidate keys in terms of size. In the previous one, in Car, I chose Serial Number because it was the smaller one; I didn't choose the other one. It is also used to reference the tuple from another tuple.

So in the relational database schema, we have a set S of relational schemas that belong to the same database. This is just for reminding you: S is the name of the whole database schema, and we have relations, in other words tables, and these are the names of the individual relational schemas within the database S.

So this is the final COMPANY database schema. As you can see, all the entities actually transformed into a relational table, but some of the relations are missing, right? Like being a manager, or the projects worked for, and so forth. So in this lecture and also in the subsequent one, we are going to learn how to transform the ER model, the design story, to a relational model.

Previously I mentioned that we have to take into consideration integrity issues as well. Relational database inherently provides this capability, but also we have to be very careful when it comes to design, because we can still make those errors in terms of the integrity constraints.

The first one we are going to study is the entity integrity: the primary key attributes PK of each relational schema R in S cannot have NULL values in any tuple of small r of R, okay? So in other words, when there is a key, it cannot be NULL, okay? Null is not allowed in any of these attributes if you select an attribute as a key, because primary key values are used to identify individual tuples. So you can't actually leave them NULL, because we can no longer identify them uniquely. So the attributes which are defined as the key are not allowed to have NULL values.

Now the second issue we are going to discuss is referential integrity: a constraint involving two relations, unlike the previous constraints that involve a single relation. So this is used to specify a relationship among tuples in two relations: the referencing relation and the referenced relation.

Informally, a tuple in relation R1 that refers to another relation R2 must refer to an existing tuple in R2. Think about the following: department number of Employee gives the department number where the employee works. Therefore, the value of Dno in every Employee tuple must match the Dnumber value of some tuple in the Department relation.

The other example would be: think about Employee. Once we enter an employee in our relation, in our table, for example, it should have Social Security Number, assume that it is just 1, Ali, and so on. Once we enter a specific employee, we can start defining other relations, other things. We can attribute other things to this specific employee. For example, once we enter it, we can define dependents; we can enter his or her entry in the Dependent table. So we will have like Social Security Number 1, and here we will have dependent name Ayse, and so forth. But here it will be, assume that it's defined like Essn, the employee dependent number, but this is coming from that one, okay?

We are not actually creating a new attribute from scratch! Once we actually enter this attribute, we are just specifying that this attribute is referencing the Social Security Number defined in the Employee table. In relational database design, we must all do that, because if you just drop that one and you actually create Social Security Number without even referencing to the Employee table, it means that you are creating something like islands, okay? So you have to connect them somehow. You should not actually duplicate the attributes, but you have to refer to them properly.

So if you just go back to the example in the slides, for example, we have Employee and Department, and this was what it was referring to, okay? In Employee, we had the Dno attribute, which is actually referring to the Dnumber in the Department table. But don't forget that Dnumber is first defined in Department! So here, Department will be just, for example, like here 1: we first create a department, maybe this is just a clothing department, okay? So once it's actually defined, then you can actually assign employees to that specific department. You can't actually assign an employee to an unknown department, okay? It should be valid. So if there is only department 1, it can only take values of 1; it can't actually take 2, because 2 is not present in the Department table. So therefore you have to establish that link, okay?

So here, referencing relation is this one, because it is doing a referencing operation, and the referenced relation here is called R2, okay? So R1 is referencing R2; R2 is actually referenced by R1.

So for the statement of constraint: the value in the foreign key column—this is what we are actually calling like foreign key; in the Employee table, department number is the foreign key—can be either a value of the existing primary key value in the referenced relation R2, or it could be NULL. In other words, for an employee, employee's Dno may be NULL because you actually hired the employee, but yet you didn't assign him to any department yet. So it could be actually created with NULL, but later on you can assign that employee to a department. But this Dno should be one of the values among the Department table.

Each relational schema can be displayed as a row of attribute names, and the name of the relation is written above the attribute names. The primary key attribute will be underlined, and the foreign key referential integrity constraint is displayed as a directed arc from the foreign key attributes to the referenced table. So this is actually what we have learned, okay? This should be actually always shown properly in your design when you are working in your project or in your assignment.

So this is what I was referring to, okay? These are the referential integrity constraints displayed on the COMPANY relational database schema. So let's work it together, okay?

Look: many of them actually point to the SSN in Employee, right? Because this is the first time it was created in the Employee table; therefore, it's the referenced relation in Social Security Number. In terms of Social Security Number, look: for example, here in WORKS_ON, we have Essn, but we have to establish this link. We have to say that Essn is coming from that one. So in other words, if you have SSN 1, 2, 3 in WORKS_ON, when you establish that link, it only allows to enter 1, 2, or 3; it cannot allow you to enter 4 or 5 and so forth.

Again, likewise in here: DEPENDENT.Essn is again coming from the Social Security Number from the Employee table.

Look: all the Social Security Numbers in Employee are the referenced attribute. Here, Super_ssn: look, it's actually referencing itself! So if you remember, it was a recursive relationship. In other words, it's actually showing the fact that this shows the boss of the employee, okay, the manager of the employee.

And here, Dno is referencing here: Dnumber here first is created in Department, and these values actually should be followed by the referencing relation. Likewise in DEPT_LOCATIONS, likewise in PROJECT, and so forth.

And let's actually look at other ones: look, even this one, DEPT_LOCATIONS table actually is making use of Dnumber. And we have Pnumber: here in WORKS_ON, we have Pno, but it's actually referencing to the Pnumber defined in Project, because this is the first time project is entered in the relation. So it's actually referencing towards the first point it was entered in the database.

So I'm pretty sure that you will have numerous questions at this stage, for example, how we ended up with Social Security Number and Dnumber in here, or likewise Mgr_ssn, for example, or Mgr_start_date was defined as part of the relations and so forth. Just put them aside at the moment; just stick to the fact that referential integrity constraints should be defined and should be shown properly in the schema. We are going to learn the other things later on.

The other type of constraint is the semantic integrity constraint. It's based on application semantics and cannot be expressed by the model per se, like the maximum number of hours per employee for all projects he or she works on is 56 hours per week. We can use the constraint specification language to handle this problem, or SQL actually allows you to create triggers or assertions to express some of these. So you can't actually use them or show them in the ER diagram or relational diagrams; we can actually implement them only later on by using these solutions.

Populated database states: each relation will have many tuples in its current relational state. Relational database state is a union of all the individual relation states. Whenever the database is changed, a new state arises.

Basic operations for changing the database:
1. Inserting a new tuple in a relation
2. Deleting an existing tuple from a relation
3. Modifying an attribute from an existing tuple

These can be addressed easily by using relational algebra or SQL.

So this actually shows populated database state for COMPANY. When you carry out update operations on relations, you have to follow the referential integrity constraints carefully. It also relies heavily on your design or how you actually implemented referential integrity in your database, because when you insert a tuple, for example, a project or so forth, there could be other tables which could be affected from this insert operation, or likewise delete operation.

Assume that you have an employee who left the company and he was already working on specific projects, okay? You can actually have different alternatives: maybe you can actually delete all the tuples related to his entry, maybe the project and so forth, but this should not end with the project entry being deleted from your database for good, okay! The project information should be there, but only the entries which are related to WORKS_ON, for example, how many hours a certain employee worked on a certain project, they have to remain, or you can delete other entries as well. But these actually are reflected by how you design your relational schema. If you didn't do the referential integrity correctly, when you perform this operation, you will end up with a lot of problems.

In case of integrity violation, several actions can be taken: you can restrict operation, you can reject operation, or you can do the cascade operation. In the later stages of the course, you are going to actually learn how to deal and act with certain database management systems. For example, when you create your tables, you have to choose whether an insert or delete operation happens, whether it's going to be cascaded—in other words, for example, if you delete an employee, are you going to still let the system delete all the projects or anything that he has worked so far in the company in the database by using cascade operation? Or maybe you would prefer choosing no action, so it means that all the things will remain as they are, but you are going to actually do no actions. You can also reject operations as well, or you can actually set NULL. For example, that employee is no longer there, so you can actually set NULLs in the corresponding fields in the affected tables.

So let's see possible violations for each operation:

INSERT may violate any of the constraints:
- Domain constraints, if any of the attribute values provided for the new tuple is not of the specified attribute domain. So maybe you have only a, b, c categories, but you are not allowed to choose d.
- Key constraint, if the value of a key attribute in a new tuple already exists in another tuple in a relation. So you insert the tuple, and by coincidence, you actually choose the Social Security Number which is defined as the key against a duplicate of the existing ones. So it may violate, but you don't allow it to do that.
- Referential integrity, if a foreign key value in the new tuple references a primary key value that does not exist in the referenced relation. So you insert an employee which has its foreign key Dno, if you remember, and it was pointing towards Dnumber in the Department table. So you choose a Dno in the Employee table which is not validly present in the original Department table, okay? So this actually affects the referential integrity negatively.
- Entity integrity, if the primary key value is NULL in the new tuple. So this actually violates the operation.

DELETE may violate only the referential integrity, if the primary key value of the tuple being deleted is referenced from other tuples in the database. It can be remedied by several actions: restrict, cascade, or set NULL. So you can reject deletion (restrict), or cascade (propagate the deletion into referencing tuples), or set NULL.

So if, for example, you close a certain department, right? So you delete an entry from the Department table. So it is possible that there are certain projects or employees who are working in that department. So the solution could be the following: you can actually assign it to a default number, maybe to 1, and 1 in your system may mean that it is a specific general departmental category. So you can actually change it to a default value, or if it's not part of the primary key, the changed value could be also NULL when you delete a specific entry which is actually a foreign key in the referencing one.

MODIFY may violate domain constraints and NOT NULL constraints on an attribute being modified. Any of the other constraints may also be violated depending on the attribute being updated:
- Updating the primary key is similar to a DELETE followed by an INSERT, okay? So you, for example, change the Social Security Number of an employee. In other words, it's like deleting that employee and you're inserting a new employee with the updated value. So therefore, you need to specify similar options to delete.
- Updating the foreign key may violate referential integrity.
- Updating an ordinary attribute can only violate domain constraints.

So in summary, we have seen all the concepts, definitions, characteristics of relations, and so forth.

So this is the exercise: what I'm asking you to do is to study this exercise, and next week we are going to work on this example together.
```

</details>
