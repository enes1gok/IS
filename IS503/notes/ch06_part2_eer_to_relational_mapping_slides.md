# Chapter 6 (Part 2) — Relational Database Design by EER-to-Relational Mapping

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch06 part2-EERtoRelation.pdf](../slides/Ch06%20part2-EERtoRelation.pdf) (17 slides, based on Elmasri & Navathe 6th/7th Ed., Chapter 7/9)  
> **Master Study Guide:** [week_06_er_and_eer_to_relational_mapping.md](week_06_er_and_eer_to_relational_mapping.md)  
> **Previous Part:** [ch06_part1_er_to_relational_mapping_slides.md](ch06_part1_er_to_relational_mapping_slides.md) (7-Step ER Mapping Algorithm)  
> **Prerequisites:** [Chapter 4 EER Modeling](ch04_eer_model_slides.md)

---

## Table of Contents
1. [Overview & Architectural Challenge of EER Mapping](#overview--architectural-challenge-of-eer-mapping)
2. [Step 8: Mapping of Specialization or Generalization](#step-8-mapping-of-specialization-or-generalization)
   - [Rule 1 (Option 8A): Multiple Relations — Superclass and Subclasses](#rule-1-option-8a-multiple-relations--superclass-and-subclasses)
   - [Rule 2 (Option 8B): Multiple Relations — Subclass Relations Only](#rule-2-option-8b-multiple-relations--subclass-relations-only)
   - [Rule 3 (Option 8C): Single Relation with One Type Attribute](#rule-3-option-8c-single-relation-with-one-type-attribute)
   - [Rule 4 (Option 8D): Single Relation with Multiple Type (Boolean) Attributes](#rule-4-option-8d-single-relation-with-multiple-type-boolean-attributes)
3. [Comparative Decision Matrix: The 4 Specialization Mapping Options](#comparative-decision-matrix-the-4-specialization-mapping-options)
4. [Mapping Shared Subclasses (Specialization Lattices & Multiple Inheritance)](#mapping-shared-subclasses-specialization-lattices--multiple-inheritance)
5. [Step 9: Mapping of Categories (Union Types)](#step-9-mapping-of-categories-union-types)
   - [The Surrogate Key Mandate](#the-surrogate-key-mandate)
   - [Motor Vehicle Registration Case Study](#motor-vehicle-registration-case-study)
6. [In-Class Exercise: Car Dealer Specialization Mapping](#in-class-exercise-car-dealer-specialization-mapping)
7. [Summary](#summary)

---

## Overview & Architectural Challenge of EER Mapping
*(Slides 1–3)*

The Enhanced Entity-Relationship (EER) model introduces conceptual constructs that have **no direct counterparts in the standard relational model**:
* Subclasses and superclasses ($IS\text{-}A$ hierarchies).
* Disjoint ($d$) vs. Overlapping ($o$) constraints.
* Total ($\text{double line}$) vs. Partial ($\text{single line}$) completeness constraints.
* Multiple inheritance (shared subclasses in lattices).
* Union types (categories connecting heterogeneously keyed superclasses).

Because relational tables cannot natively express object inheritance, relational architects must choose between **normalizing across multiple tables** (requiring relational joins at query time) or **denormalizing into wide tables** (introducing potential `NULL` storage overhead and constraint complexity).

---

## Step 8: Mapping of Specialization or Generalization
*(Slides 3–11)*

Let $C$ be a superclass with attributes $\{k, a_1, \dots, a_n\}$ and primary key $k$. Let $\{S_1, S_2, \dots, S_m\}$ be the $m$ subclasses of $C$. Elmasri & Navathe formulate **four alternative mapping options/rules**:

```mermaid
flowchart TD
    Disjoint{"Is the Specialization Disjoint or Overlapping?"}
    Disjoint -->|Disjoint| Total{"Is it Total or Partial?"}
    Disjoint -->|Overlapping| OvType{"Table Design Preference"}
    
    Total -->|Total| R2["Rule 2: Subclass relations ONLY<br>(L1...Lm, No superclass table)"]
    Total -->|Partial or Total| R1["Rule 1: Superclass + Subclasses<br>(L and L1...Lm with FK=k)"]
    Total -->|Few Subclass Attributes| R3["Rule 3: Single Relation + 1 Type Col<br>(L with Type discriminator)"]
    
    OvType -->|Normalize / Avoid Nulls| R1
    OvType -->|Avoid Joins| R4["Rule 4: Single Relation + m Booleans<br>(L with flag1, flag2... flagm)"]
```

---

### Rule 1 (Option 8A): Multiple Relations — Superclass and Subclasses
*(Slides 3–4)*

![Rule 1 Specialization Mapping (Slide 4)](../slides/figures/ch06-part2_p04.jpg)

* **Applicability:** **Universally valid** for *any* specialization constraint combination:
  - Disjoint or Overlapping.
  - Total or Partial.
* **Algorithm:**
  1. Create a relation $L$ for superclass $C$ with attributes:
     $$\text{Attrs}(L) = \{k, a_1, \dots, a_n\} \quad \text{and} \quad PK(L) = k$$
  2. Create a relation $L_i$ for each subclass $S_i$ ($1 \le i \le m$) with attributes:
     $$\text{Attrs}(L_i) = \{k\} \cup \{\text{specific attributes of } S_i\} \quad \text{and} \quad PK(L_i) = k$$
  3. Enforce referential integrity:
     $$L_i.k \xrightarrow{FK} L.k \quad (\text{with } \text{ON DELETE CASCADE})$$

#### University Example (`PERSON` Hierarchy, Slide 4):
* Superclass $C = \text{PERSON}$:
  $$\text{PERSON}(\underline{\text{Ssn}}, \text{Name}, \text{Sex}, \text{Address}, \text{Birth\_date})$$
* Subclasses $S_1 = \text{EMPLOYEE}$, $S_2 = \text{ALUMNUS}$, $S_3 = \text{STUDENT}$:
  $$\text{EMPLOYEE}(\underline{\text{Ssn}}, \text{Salary})$$
  $$\text{ALUMNUS}(\underline{\text{Ssn}})$$
  $$\text{ALUMNUS\_DEGREES}(\underline{\text{Ssn}, \text{Year}, \text{Degree}}, \text{Major})$$
  $$\text{STUDENT}(\underline{\text{Ssn}}, \text{Major\_dept})$$

---

### Rule 2 (Option 8B): Multiple Relations — Subclass Relations Only
*(Slides 5–6)*

![Rule 2 Specialization Mapping (Slide 6)](../slides/figures/ch06-part2_p06.jpg)

* **Strict Applicability Preconditions:**
  1. **Total Completeness:** Every entity in superclass $C$ must belong to at least one subclass ($\text{double line}$).
  2. **Disjointness Constraint:** Subclasses must be mutually exclusive ($d$).
  > [!CAUTION]
  > If applied to an *overlapping* specialization, the same entity would be duplicated across multiple tables with separate copies of inherited attributes, causing dangerous update anomalies! If applied to a *partial* specialization, entities belonging to no subclass would be lost completely!
* **Algorithm:**
  - Do **not** create a table for superclass $C$.
  - Create a relation $L_i$ for each subclass $S_i$ containing **both its specific attributes and all inherited superclass attributes**:
    $$\text{Attrs}(L_i) = \{k, a_1, \dots, a_n\} \cup \{\text{specific attributes of } S_i\} \quad \text{and} \quad PK(L_i) = k$$

#### Employee Example (Slide 6):
Specialization of `EMPLOYEE` into `STAFF`, `FACULTY`, `STUDENT_ASSISTANT` (Disjoint, Total):
* $\text{STAFF}(\underline{\text{Ssn}}, \text{Salary}, \text{Position})$
* $\text{FACULTY}(\underline{\text{Ssn}}, \text{Salary}, \text{Rank})$
* $\text{STUDENT\_ASSISTANT}(\underline{\text{Ssn}}, \text{Salary}, \text{Percent\_time})$
* *(No `EMPLOYEE` table is created!)*

---

### Rule 3 (Option 8C): Single Relation with One Type Attribute
*(Slides 7–8)*

![Rule 3 Specialization Mapping (Slide 8)](../slides/figures/ch06-part2_p08.jpg)

* **Applicability Preconditions:**
  - Must be **Disjoint ($d$)**.
  - Can be total or partial.
  - Subclasses should have **few specific attributes** to avoid excessive `NULL` space waste.
* **Algorithm:**
  - Create a single relation $L$ containing:
    1. All superclass attributes: $\{k, a_1, \dots, a_n\}$.
    2. All specific attributes of *all* subclasses: $\bigcup_{i=1}^m \{\text{attributes of } S_i\}$.
    3. Exactly one **discriminating type attribute** $t$ whose domain is $\{S_1, S_2, \dots, S_m\}$ (or `NULL`/None if partial).
    $$PK(L) = k$$

#### Employee Example (Slide 8):
$$\text{EMPLOYEE}(\underline{\text{Ssn}}, \text{Salary}, \text{Employee\_type}, \text{Position}, \text{Rank}, \text{Percent\_time})$$
* If `Employee_type = 'Staff'`: `Position` is populated, `Rank` and `Percent_time` are `NULL`.
* If `Employee_type = 'Faculty'`: `Rank` is populated, `Position` and `Percent_time` are `NULL`.
* If `Employee_type = 'Student_Assistant'`: `Percent_time` is populated, others are `NULL`.

---

### Rule 4 (Option 8D): Single Relation with Multiple Type (Boolean) Attributes
*(Slides 9–10)*

![Rule 4 Specialization Mapping (Slide 10)](../slides/figures/ch06-part2_p10.jpg)

* **Applicability:**
  - **Overlapping ($o$)** specializations (can also be used for disjoint, but ideal for overlapping).
  - Can be total or partial.
* **Algorithm:**
  - Create a single unified relation $L$ containing:
    1. All superclass attributes: $\{k, a_1, \dots, a_n\}$.
    2. All specific attributes of all subclasses.
    3. Exactly $m$ **boolean flag attributes** $\{t_1, t_2, \dots, t_m\}$, where $t_i \in \{\text{TRUE}, \text{FALSE}\}$ indicates whether the entity belongs to subclass $S_i$.

#### Example:
An employee can be simultaneously a `MANAGER`, an `ENGINEER`, and an `AUTHOR`:
$$\text{EMPLOYEE}(\underline{\text{Ssn}}, \text{Name}, \dots, \text{Is\_Manager}, \text{Bonus}, \text{Is\_Engineer}, \text{License}, \text{Is\_Author}, \text{Royalties})$$

---

## Comparative Decision Matrix: The 4 Specialization Mapping Options

| Mapping Option | Tables Created | Disjoint / Overlapping | Total / Partial | Joins Required? | Storage Trade-off |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Rule 1 (8A)**<br>Superclass + Subclasses | $m + 1$ | Either ($d$ or $o$) | Either (Total or Partial) | **Yes** (Joins required to reconstruct subclasses) | Normalized; zero wasted space for nulls. |
| **Rule 2 (8B)**<br>Subclasses only | $m$ | **Disjoint only** | **Total only** | **No** (Direct queries on subclass tables) | Fast subclass queries; dangerous if schema constraints change. |
| **Rule 3 (8C)**<br>Single table + 1 Type | $1$ | **Disjoint only** | Either | **No** (Zero joins) | Many `NULL`s if subclasses have distinct attributes. |
| **Rule 4 (8D)**<br>Single table + $m$ Booleans| $1$ | **Overlapping** (or $d$) | Either | **No** (Zero joins) | Many `NULL`s; handles arbitrary overlap gracefully. |

---

## Mapping Shared Subclasses (Specialization Lattices & Multiple Inheritance)
*(Slide 12)*

![Mapping Specialization Lattice (Slide 12)](../slides/figures/ch06-part2_p12.jpg)

* A **shared subclass** is a subclass with more than one superclass (multiple inheritance).
* *Rule:* A shared subclass must inherit attributes and relationships from **all** its superclasses.
* If Rule 1 (Option 8A) is used:
  - Create a table for the shared subclass with primary key $k$ (the common primary key inherited from the root superclass).
  - The shared subclass relation contains foreign keys pointing to **all immediate parent superclass relations**.
* *Example (University DB, Slide 12):*
  - Root: `PERSON(Ssn, ...)`
  - Subclasses: `EMPLOYEE(Ssn, ...)`, `STUDENT(Ssn, ...)`
  - Shared Subclass: `STUDENT_ASSISTANT(Ssn, Percent_time, ...)`
  - Constraints: $\text{STUDENT\_ASSISTANT.Ssn} \xrightarrow{FK} \text{EMPLOYEE.Ssn}$ and $\text{STUDENT\_ASSISTANT.Ssn} \xrightarrow{FK} \text{STUDENT.Ssn}$.

---

## Step 9: Mapping of Categories (Union Types)
*(Slides 13–16)*

### The Surrogate Key Mandate
* A **Category (Union Type)** $C$ represents a collection of entities that is a subset of the **UNION of two or more distinct superclasses**:
  $$C \subseteq (S_1 \cup S_2 \cup \dots \cup S_k)$$
* **The Critical Problem:** The defining superclasses $S_1, \dots, S_k$ frequently have **different, incompatible primary keys**!
  - E.g., `PERSON` has key `Ssn`, `BANK` has key `Bname`, `COMPANY` has key `Cname`.
* **The Solution (Slide 13):**
  - We **must invent a new surrogate key** (artificial surrogate identifier, e.g., `Owner_id`) to identify entities in the category.
  - Add this surrogate key as a foreign key attribute in each of the defining superclass relations!

![Motor Vehicle Registration EER Diagram (Slide 15)](../slides/figures/ch06-part2_p15.jpg)

---

### Motor Vehicle Registration Case Study
*(Slides 15–16)*

![Motor Vehicle Relational Schema (Slide 16)](../slides/figures/ch06-part2_p16.jpg)

* Category `OWNER` is a union of `PERSON`, `BANK`, and `COMPANY`.
* Category `REGISTERED_VEHICLE` is a union of `CAR` and `TRUCK`.
* Because `CAR` and `TRUCK` already share a common identifier `Vehicle_id`, `Vehicle_id` serves as the primary key of `REGISTERED_VEHICLE` without requiring a new surrogate key.

#### Final Relational Schemas (Slide 16):
1. $\text{PERSON}(\underline{\text{Ssn}}, \text{Driver\_license\_no}, \text{Name}, \text{Address}, \text{Owner\_id})$
2. $\text{BANK}(\underline{\text{Bname}}, \text{Baddress}, \text{Owner\_id})$
3. $\text{COMPANY}(\underline{\text{Cname}}, \text{Caddress}, \text{Owner\_id})$
4. $\text{OWNER}(\underline{\text{Owner\_id}})$
5. $\text{REGISTERED\_VEHICLE}(\underline{\text{Vehicle\_id}}, \text{License\_plate\_number})$
6. $\text{CAR}(\underline{\text{Vehicle\_id}}, \text{Cstyle}, \text{Cmake}, \text{Cyear})$
7. $\text{TRUCK}(\underline{\text{Vehicle\_id}}, \text{Tmake}, \text{Tmodel}, \text{Tonnage}, \text{Tyear})$
8. $\text{OWNS}(\underline{\text{Owner\_id}, \text{Vehicle\_id}}, \text{Purchase\_date}, \text{Lien\_or\_regular})$

---

## In-Class Exercise: Car Dealer Specialization Mapping
*(Slide 17)*

![Car Dealer Exercise (Slide 17)](../slides/figures/ch06-part2_p17.jpg)

### Problem Specification
Consider an EER schema for a dealership with superclass `VEHICLE(VIN, Make, Model, Year, Price)` and subclasses `CAR(NumDoors)`, `TRUCK(Tonnage, FourWheelDrive)`, `SUV(NumPassengers)`. The specialization is **Disjoint ($d$)** and **Total**. Map this specialization using all four options:

1. **Option 8A (Rule 1):**
   - $\text{VEHICLE}(\underline{\text{VIN}}, \text{Make}, \text{Model}, \text{Year}, \text{Price})$
   - $\text{CAR}(\underline{\text{VIN}}, \text{NumDoors})$
   - $\text{TRUCK}(\underline{\text{VIN}}, \text{Tonnage}, \text{FourWheelDrive})$
   - $\text{SUV}(\underline{\text{VIN}}, \text{NumPassengers})$
2. **Option 8B (Rule 2):** (Valid because disjoint & total)
   - $\text{CAR}(\underline{\text{VIN}}, \text{Make}, \text{Model}, \text{Year}, \text{Price}, \text{NumDoors})$
   - $\text{TRUCK}(\underline{\text{VIN}}, \text{Make}, \text{Model}, \text{Year}, \text{Price}, \text{Tonnage}, \text{FourWheelDrive})$
   - $\text{SUV}(\underline{\text{VIN}}, \text{Make}, \text{Model}, \text{Year}, \text{Price}, \text{NumPassengers})$
3. **Option 8C (Rule 3):**
   - $\text{VEHICLE}(\underline{\text{VIN}}, \text{Make}, \text{Model}, \text{Year}, \text{Price}, \text{VehicleType}, \text{NumDoors}, \text{Tonnage}, \text{FourWheelDrive}, \text{NumPassengers})$
   - `VehicleType` $\in \{\text{'CAR'}, \text{'TRUCK'}, \text{'SUV'}\}$.
4. **Option 8D (Rule 4):**
   - $\text{VEHICLE}(\underline{\text{VIN}}, \text{Make}, \text{Model}, \text{Year}, \text{Price}, \text{IsCar}, \text{NumDoors}, \text{IsTruck}, \text{Tonnage}, \text{FourWheelDrive}, \text{IsSUV}, \text{NumPassengers})$

---

## Summary
* **Specialization/Generalization Mapping** gives database designers 4 standard implementation options, balancing join performance against table width and `NULL` values.
* **Categories (Union Types)** require careful primary key analysis: if superclasses have different keys, a **surrogate key** is mandatory.
