# Chapter 3 (Part 1) — Data Modeling Using the Entity-Relationship (ER) Model

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch03-part1.pdf](../slides/Ch03-part1.pdf) (43 slides, based on Elmasri & Navathe)  
> **Lecture Video Transcript:** [ch03_part1_lecture_transcript.md](ch03_part1_lecture_transcript.md)  
> **Continued in:** [ch03_part2_er_constraints_slides.md](ch03_part2_er_constraints_slides.md)

---

## Table of Contents
1. [Chapter Outline](#chapter-outline)
2. [Overview of the Database Design Process](#overview-of-the-database-design-process)
3. [Notations for Data Modeling](#notations-for-data-modeling)
4. [ER Model Concepts: Entities and Attributes](#er-model-concepts-entities-and-attributes)
5. [Types of Attributes](#types-of-attributes)
6. [Entity Types and Key Attributes](#entity-types-and-key-attributes)
7. [Displaying an Entity Type in ER Diagrams](#displaying-an-entity-type-in-er-diagrams)
8. [Entity Set](#entity-set)
9. [Example: COMPANY Database](#example-company-database)
10. [Relationships and Relationship Types](#relationships-and-relationship-types)
11. [Recursive Relationship Types](#recursive-relationship-types)
12. [Weak Entity Types](#weak-entity-types)
13. [Attributes of Relationship Types](#attributes-of-relationship-types)

---

## Chapter Outline
*(Slide 2)*

* Overview of Database Design Process
* ER Model Concepts
  * Entities and Attributes
  * Entity Types, Value Sets, and Key Attributes
  * Relationships and Relationship Types
  * Weak Entity Types
  * Roles and Attributes in Relationship Types

---

## Overview of the Database Design Process
*(Slides 3–7)*

![Figure 3.1 — Main phases of database design (Slide 3)](../slides/figures/ch03-part1_p03.jpg)

**Flow (Figure 3.1):**

```mermaid
flowchart TD
    MW["Miniworld"] --> RCA["Requirements Collection and Analysis"]
    RCA --> FR["Functional Requirements"]
    RCA --> DR["Data Requirements"]
    FR --> FA["Functional Analysis"]
    FA --> HLT["High-Level Transaction Specification"]
    DR --> CD["Conceptual Design"]
    CD --> CS["Conceptual Schema (high-level data model)"]
    CS --> LD["Logical Design (Data Model Mapping)"]
    LD --> LS["Logical (Conceptual) Schema (data model of a specific DBMS)"]
    LS --> PD["Physical Design"]
    PD --> IS["Internal Schema"]
    HLT --> APD["Application Program Design"]
    HLT --> PD
    LS --> APD
    APD --> TI["Transaction Implementation"]
    IS --> TI
    TI --> AP["Application Programs"]
```

* Everything **above** Logical Design is **DBMS-independent**; Logical Design and below is **DBMS-specific**.

### Conceptual vs. Logical vs. Physical ERD (Slides 4–6)
| ERD | Description |
| :--- | :--- |
| **Conceptual ERD** | Models information gathered from business requirements. Entities and relationships are defined around the business' need. |
| **Logical ERD** | Also models information from business requirements, but is more complex — column types are set. Setting column types is *optional* and, if done, is to aid business analysis; it has nothing to do with database creation yet. |
| **Physical ERD** | The actual design blueprint of a relational database. Represents how data should be structured and related in a **specific DBMS**, so the conventions and restrictions of that DBMS must be considered. |

<details>
<summary>Slide figures: conceptual / logical / physical ERD examples</summary>

![Conceptual ERD (Slide 4)](../slides/figures/ch03-part1_p04.jpg)
![Logical ERD (Slide 5)](../slides/figures/ch03-part1_p05.jpg)
![Physical ERD (Slide 6)](../slides/figures/ch03-part1_p06.jpg)

</details>

### Features by data model level (Slide 7)
| Feature | Conceptual | Logical | Physical |
| :--- | :---: | :---: | :---: |
| Entity names | ✓ | ✓ | |
| Entity relationships | ✓ | ✓ | |
| Attributes | | ✓ | |
| Primary keys | | ✓ | ✓ |
| Foreign keys | | ✓ | ✓ |
| Table names | | | ✓ |
| Column names | | | ✓ |
| Column data types | | | ✓ |

---

## Notations for Data Modeling
*(Slides 8–9)*

* OMT
* IDEF
* Bachman
* **Chen** *(used for the examples in this presentation)*
* Martin
* UML
* **Crow's Foot**

Slide 9 compares Chen's notation (entity, weak entity, relationship, identifying relationship, associative entity, attribute, key attribute, weak key attribute, derived attribute, multivalued attribute, mandatory/optional participation) with Crow's Foot notation (zero or more, one or more, one and only one, zero or one; M:1, M:M, 1:1 line endings).

![Chen vs. Crow's Foot notation cheat sheet (Slide 9)](../slides/figures/ch03-part1_p09.jpg)

---

## ER Model Concepts: Entities and Attributes
*(Slide 10)*

* **Entities** are specific objects or things in the mini-world that are represented in the database.
  * E.g., the EMPLOYEE John Smith, the Research DEPARTMENT, the PROJECT P1.
* **Attributes** are properties used to describe an entity.
  * E.g., an EMPLOYEE entity may have the attributes Name, SSN, Address, BirthDate.
* A specific entity will have a **value** for each of its attributes.
  * E.g., Name = 'John Smith', SSN = '123456789', Address = '731 Fondren, Houston, TX', BirthDate = '09-JAN-55'.
* Each attribute has a **value set** (or data type) associated with it — e.g., integer, string, subrange, enumerated type, …

---

## Types of Attributes
*(Slides 11–14)*

| Type | Definition | Example | Chen notation |
| :--- | :--- | :--- | :--- |
| **Simple** | Each entity has a single atomic value for the attribute. | SSN, Gender | Oval |
| **Composite** | Composed of several components; composition may form a hierarchy where some components are themselves composite. | `Address(Apt#, House#, Street, City, State, ZipCode, Country)`, `Name(FirstName, MiddleName, LastName)` | Oval with component ovals attached |
| **Multi-valued** | An entity may have multiple values for that attribute. Denoted with `{}`. | `{PreviousDegrees}` of a STUDENT | Double oval |
| **Derived** | Value is calculated (derived) from other attributes; need not be physically stored. | `EMP_AGE` = integer difference between current date and birth date | Dashed oval |

* Composite and multi-valued attributes may be **nested arbitrarily** (rare in practice).
  * E.g., `{PreviousDegrees(College, Year, Degree, Field)}` — a **composite multi-valued** attribute: multiple PreviousDegrees values can exist, each with four sub-components.

![Example of a composite attribute (Slide 13)](../slides/figures/ch03-part1_p13.jpg)

---

## Entity Types and Key Attributes
*(Slides 15–17)*

* Entities with the same basic attributes are grouped or typed into an **entity type** (e.g., EMPLOYEE, PROJECT).
  * A company employing hundreds of employees stores similar information about each; these entities share the same attributes, but each has its own value(s).
  * An entity type defines a collection (set) of entities that have the same attributes, and is described by its **name and attributes**.
* **Key attribute:** an attribute for which each entity must have a **unique** value.
  * E.g., `TCKimlikNO` of EMPLOYEE.
* A key attribute may be **composite**.
  * `VehicleTagNumber(City, Number)` is a key of the CAR entity type.
* An entity type may have **more than one key**.
  * CAR may have two keys: `VehicleIdentificationNumber` (VIN) and `VehicleTagNumber(City, Number)` (license plate).
* Each key is **underlined**.

---

## Displaying an Entity Type in ER Diagrams
*(Slide 18)*

* Entity type → **rectangle**
* Attributes → **ovals**, each connected to its entity type
* Components of a composite attribute → connected to the oval of the composite attribute
* Key attribute → **underlined**
* Multivalued attribute → **double oval**

**Example — CAR:** `CAR(Registration(Number, State), Vehicle_id, Make, Model, Year, {Color})`
* Two keys: `Registration` (composite: State, Number) and `Vehicle_id` — both underlined.
* `Color` is multivalued (double oval).

![CAR entity type with two keys (Slide 18)](../slides/figures/ch03-part1_p18.jpg)

---

## Entity Set
*(Slides 19–20)*

* Each entity type has a collection of entities stored in the database, called the **entity set** (e.g., the set of all employees).
* The entity set is the **current state** of the entities of that type stored in the database — e.g., 3 CAR entity instances in the entity set for CAR.
* The same name (CAR) is used to refer to both the **entity type** and the **entity set**.

**CAR entity set (Slide 20):**

| Entity | Registration (Number, State) | Vehicle_id | Make | Model | Year | {Color} |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| CAR₁ | (ABC 123, TEXAS) | TK629 | Ford Mustang | convertible | 2004 | {red, black} |
| CAR₂ | (ABC 123, NEW YORK) | WP9872 | Nissan Maxima | 4-door | 2005 | {blue} |
| CAR₃ | (VSY 720, TEXAS) | TD729 | Chrysler LeBaron | 4-door | 2002 | {white, blue} |

> Note that CAR₁ and CAR₂ share the plate number "ABC 123" — only the **composite** (Number, State) is unique.

![Entity type CAR and its entity set (Slide 20)](../slides/figures/ch03-part1_p20.jpg)

---

## Example: COMPANY Database
*(Slides 21–24)*

### Requirements (simplified)
* The company is organized into **DEPARTMENT**s. Each department has a name, number, and an employee who manages the department. We keep track of the start date of the department manager. A department may have several locations.
* Each department controls a number of **PROJECT**s. Each project has a unique name, unique number, and is located at a single location.
* We store each **EMPLOYEE**'s social security number, address, salary, gender, and birthdate.
  * Each employee works for one department but may work on several projects.
  * We keep track of the number of hours per week that an employee currently works on each project.
  * We also keep track of the direct supervisor of each employee.
* Each employee may have a number of **DEPENDENT**s. For each dependent, we keep track of their name, gender, birthdate, and relationship to the employee.

### Initial design of entity types
Four initial entity types: **DEPARTMENT, PROJECT, EMPLOYEE, DEPENDENT**. Initial attributes are derived directly from the requirements.

| Entity | Initial attributes (Figure 3.8) |
| :--- | :--- |
| DEPARTMENT | <u>Name</u>, <u>Number</u>, {Locations}, Manager, Manager_start_date |
| PROJECT | <u>Name</u>, <u>Number</u>, Location, Controlling_department |
| EMPLOYEE | Name(Fname, Minit, Lname), <u>Ssn</u>, Sex, Address, Salary, Birth_date, Department, Supervisor, {Works_on(Project, Hours)} |
| DEPENDENT | Employee, Dependent_name, Sex, Birth_date, Relationship |

![Figure 3.8 — Preliminary design of entity types (Slide 24)](../slides/figures/ch03-part1_p24.jpg)

> Some of these attributes (Manager, Controlling_department, Department, Supervisor, Works_on, Employee) will be **refined into relationships**.

---

## Relationships and Relationship Types
*(Slides 25–34)*

The initial design is typically not complete — some aspects of the requirements are represented as **relationships**. The ER model has three main concepts:
* **Entities** (entity types and entity sets)
* **Attributes** (simple, composite, multivalued)
* **Relationships** (relationship types and relationship sets)

### Definitions
* A **relationship** relates two or more distinct entities with a specific meaning.
  * EMPLOYEE John Smith works on the NZT48 PROJECT.
  * EMPLOYEE Franklin Wong manages the Research DEPARTMENT.
* Relationships of the same type are grouped into a **relationship type**.
  * `WORKS_ON` — EMPLOYEEs and PROJECTs participate.
  * `MANAGES` — EMPLOYEEs and DEPARTMENTs participate.
* The **degree** of a relationship type = number of participating entity types. Both MANAGES and WORKS_ON are **binary**.

<details>
<summary>Slide figures: relationship instances</summary>

![WORKS_FOR N:1 relationship instances (Slide 27)](../slides/figures/ch03-part1_p27.jpg)
![WORKS_ON M:N relationship instances (Slide 28)](../slides/figures/ch03-part1_p28.jpg)

</details>

### Relationship Type vs. Relationship Set
| | Relationship Type | Relationship Set |
| :--- | :--- | :--- |
| **What** | Schema description of a relationship | Current set of relationship instances in the database |
| **Contains** | Relationship name, participating entity types, certain relationship constraints | Instances — each relates one entity from each participating entity type |
| **Analogy** | Like an entity type | Like an entity set (current state) |

* In ER diagrams, a relationship type is a **diamond** connected to the participating entity types by straight lines.

### COMPANY relationship types
Six binary relationship types are identified from the requirements:

| Relationship | Participating entity types |
| :--- | :--- |
| `WORKS_FOR` | EMPLOYEE, DEPARTMENT |
| `MANAGES` | EMPLOYEE, DEPARTMENT |
| `CONTROLS` | DEPARTMENT, PROJECT |
| `WORKS_ON` | EMPLOYEE, PROJECT |
| `SUPERVISION` | EMPLOYEE (as subordinate), EMPLOYEE (as supervisor) |
| `DEPENDENTS_OF` | EMPLOYEE, DEPENDENT |

![Figure 3.2 — ER schema diagram for the COMPANY database (Slide 33)](../slides/figures/ch03-part1_p33.jpg)

### Discussion (Slide 34)
* In the refined design, some attributes from the initial entity types become relationships:
  * Manager of DEPARTMENT → `MANAGES`
  * Works_on of EMPLOYEE → `WORKS_ON`
  * Department of EMPLOYEE → `WORKS_FOR`
  * etc.
* More than one relationship type can exist between the same participating entity types.
  * `MANAGES` and `WORKS_FOR` are distinct relationship types between EMPLOYEE and DEPARTMENT — different meanings and different relationship instances.

---

## Recursive Relationship Types
*(Slides 35–37)*

* Each entity type participating in a relationship type plays a particular **role**. The role name is written on the line connecting the entity and the relationship (e.g., *employee* and *department* roles in WORKS_FOR).
* Role names are **necessary** when the same entity type participates in a relationship type **more than once** with different roles. Such relationship types are called **recursive** relationships.
* **Example: SUPERVISION**
  * EMPLOYEE participates twice, in two distinct roles: **supervisor** (boss) and **supervisee** (subordinate).
  * Each relationship instance relates two distinct EMPLOYEE entities — one in the supervisor role and one in the supervisee role.

![Recursive relationship SUPERVISION (Slide 37)](../slides/figures/ch03-part1_p37.jpg)

---

## Weak Entity Types
*(Slides 38–41)*

* A **weak entity** does not have a key attribute of its own.
  * *Reminder:* a key attribute is one for which each entity must have a unique value — an entity in a set is identified by its key.
* A weak entity must participate in an **identifying relationship type** with an **owner** (identifying) entity type.
  * E.g., the son (a DEPENDENT) of employee 'John X' is identified together with the entity 'John X'.
  * A weak entity cannot be identified without its owner — "I need to know John X to identify his son."
* Weak entities are identified by the combination of:
  1. The particular entity they are related to in the identifying entity type, and
  2. A **partial key** (if one exists) of the weak entity type.
  * E.g., employee 'John X' has two sons; each is identified by the son's name **and** the EMPLOYEE entity John X.

### Example
* DEPENDENT is identified by the dependent's first name **and** the specific EMPLOYEE with whom the dependent is related.
* Name of DEPENDENT is the **partial key** (shown with a dashed underline).
* DEPENDENT is a **weak entity type**; EMPLOYEE is its **identifying entity type** via the identifying relationship type `DEPENDENT_OF`.
* In relational terms (Slide 39): `Employee(Employee_ID, Employee_Name)` has primary key `Employee_ID`; `Dependent(First Name, Employee ID, Gender)` has the **composite primary key** (First Name, Employee ID).

| Notation | Meaning |
| :--- | :--- |
| Double rectangle | Weak entity |
| Double diamond | Identifying relationship |
| Dashed underline | Partial key |
| Double line (weak entity side) | Total participation of the weak entity |

![Owner entity, identifying relationship, weak entity and partial key (Slide 41)](../slides/figures/ch03-part1_p41.jpg)

---

## Attributes of Relationship Types
*(Slides 42–43)*

* A relationship type can have attributes.
  * E.g., `HoursPerWeek` of `WORKS_ON`: its value for each relationship instance describes the number of hours per week that an EMPLOYEE works on a PROJECT.
  * A value of HoursPerWeek depends on a particular **(employee, project) combination** — so it belongs to the relationship, not to either entity.

![Hours attribute of WORKS_ON (Slide 43)](../slides/figures/ch03-part1_p43.jpg)
