# Chapter 2 — Database System Concepts and Architecture

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch02.pdf](../slides/Ch02.pdf) (35 slides, based on Elmasri & Navathe)

---

## Table of Contents
1. [Motivation](#motivation)
2. [Database Contents](#database-contents)
3. [Data Models](#data-models)
4. [Categories of Data Models](#categories-of-data-models)
5. [Schemas versus Instances](#schemas-versus-instances)
6. [Three-Schema Architecture](#three-schema-architecture)
7. [Data Independence](#data-independence)
8. [DBMS Languages](#dbms-languages)
9. [DBMS Interfaces](#dbms-interfaces)
10. [Database System Utilities & Other Tools](#database-system-utilities--other-tools)

---

## Motivation
*(Slide 2)*

* Databases used to be about "boring stuff": employee records, bank records, etc.
* Today, the field covers all the largest sources of data, with many new ideas:
  * Web search
  * Data mining
  * Scientific and medical databases
  * Integrating information
* You may not notice it, but databases are behind almost everything you do on the Web — Google searches, queries at Amazon, eBay, etc.

---

## Database Contents
*(Slide 3)*

* **User data**
* **Metadata** — describes our data
* **Indexes and other overhead data** — tables of data to improve performance of access, how users are interacting with databases, and to track the status of databases
* **Application metadata**

---

## Data Models
*(Slides 4–10)*

**Data Model:** A set of concepts to describe the **structure** of a database, and certain **constraints** that the database should obey.
* Data types, relationships, and constraints that should hold for the data.
* Modeling may be performed in multiple phases of projects.

### Database vs. Files
| Aspect | Files | Database |
| :--- | :--- | :--- |
| **Where the structure is defined** | A file can have a complex inner structure, but its definition is **not within the file** — it lives in the programs that create or use the file. | The data model is **contained in the database** it describes. It travels with the database and is available to any program that uses it. It defines names **and data types**, so a program can adapt itself to the database. |
| **Searching** | A file can be searched sequentially. | You query using the terms that the data model defines. |
| **Modifying** | You must think about details of fields within records. | Changes are stated in terms that reflect the meaning of the data — fewer chances for error. |

**Examples from the slides:**
* *Self-adapting programs:* A program can find out that, in the current database, a price item is a decimal number with eight digits, two to the right of the decimal point; it can then allocate storage for a number of that type.
* *Querying with model terms:* "What orders have been placed for products made by the Shimara Corporation, by customers in New Jersey, with ship dates in the third quarter?"
* *Modifying with model terms:* "Find every stock item with a manufacturer of Presta or Schraeder, and increase its price by 13 percent."

### What makes a Data Model? (Slide 8)
1. **Mathematical representation of data** — how data is contained and how relationships between data are described.
   * Relational model = tables
   * Semi-structured model = trees/graphs
2. **Operations on data** — e.g., update and query operations.
3. **Constraints** — e.g., student numbers start with "e" followed by 7 digits.

### Example: A Relation is a Table (Slide 9)
Relation name: **PainKiller**

| name | manf |
| :--- | :--- |
| Appranax | Abdi İbrahim İlaç San. |
| Advil | Pfizer |
| Aspirin | Bayer Türk Kimya San. |

* Column headers = **attributes**
* Rows = **tuples** (records)

### Data Model Operations (Slide 10)
* Operations for specifying database retrievals and updates by referring to the concepts of the data model.
* May include **basic** operations and **user-defined** operations:
  * Generic operations: insert, delete, modify, retrieve.
  * User-defined operation, e.g., `COMPUTE_GPA` defined on `STUDENT`.

---

## Categories of Data Models
*(Slides 11–13)*

| Category | Also called | Description | Example |
| :--- | :--- | :--- | :--- |
| **Conceptual** | High-level, semantic; entity-based or object-based | Concepts close to the way many users perceive data. Uses **entities, attributes, relationships**. | ER model |
| **Implementation** | Representational | Falls between the other two — balances user views with some computer storage details. | Relational data model |
| **Physical** | Low-level, internal | Describes details of how data is stored in the computer. | Record formats, record orderings |

### Analogy: Designing and building a home (Slide 12)
| Level | Home | Database (home security system example, Slide 13) |
| :--- | :--- | :--- |
| **Conceptual** | Requirements: how many bedrooms, bathrooms (en-suite or not), number of floors, etc. | Business high-level requirements, e.g., what views admins and users will see; what alerts will be generated and sent. |
| **Implementation** | Architecture details the design: where plumbing fixtures will be placed, size of rooms, etc. | Architectural decisions — what type of database (relational, document-based, spatial), features of the design (camera properties, home location, sensor output and type). |
| **Physical** | Builders build your home. | Low-level detailed implementation. |

---

## Schemas versus Instances
*(Slides 14–18)*

* **Relation schema** = relation name and attribute list (optionally with types).
  * `PainKillers(name, manf)`
  * `PainKillers(name: string, manf: string)`
* **Database** = collection of relations.
* **Database schema** = set of all relation schemas in the database.
  * The *description* of a database; specified during database design.
* **Schema Diagram** — a diagrammatic display of (some aspects of) a database schema.
* **Schema Construct** — a component of the schema or an object within the schema, e.g., `STUDENT`, `COURSE`.

Schema diagram example (Slide 15):

```text
STUDENT       (Name, StudentNumber, Class, Major)
SECTION       (SectionIdentifier, CourseNumber, Semester, Year, Instructor)
GRADE_REPORT  (StudentNumber, SectionIdentifier, Grade)
```

* **Database Instance** — the actual data stored in a database at a particular moment in time. Also called **database state** (or occurrence). *(Slide 17 shows the same STUDENT / SECTION / GRADE_REPORT data from Chapter 1 as an instance.)*

### Database Schema vs. Database State (Slide 18)
* **Database State:** the content of a database at a moment in time.
* **Initial Database State:** the database when it is loaded.
* **Valid State:** a state that satisfies the structure and constraints of the database.
* **Distinction:** The database **schema changes very infrequently**. The database **state changes every time the database is updated**.

---

## Three-Schema Architecture
*(Slides 19–26)*

Proposed to support the DBMS characteristics of:
* **Program-data independence**
* **Support of multiple views of the data**

![Three-schema architecture (Slide 21)](../slides/figures/ch02_p21.jpg)

### The three levels
| Level | Schema | Describes | Data model used |
| :--- | :--- | :--- | :--- |
| **Internal** | Internal schema | Physical storage structures and access paths. | Typically a physical data model (managed by the system itself). |
| **Conceptual** | Conceptual schema | Structure and constraints for the **whole database** for a community of users. | A conceptual or an implementation data model. |
| **External** | External schemas | Various **user views** — the part of the database a particular user group is interested in, hiding the rest. | Usually the same data model as the conceptual level. |

### Example: Student affairs system (Slides 22–23)
* **Conceptual level (implementation/conceptual data model: relational):** the system contains `Student`, `Course`, `StudentEnrollCourse` relations. `Course` includes `courseID`, `courseName` attributes — data types are implemented.
* **External level:** views which combine multiple tables (`Student`, `Course`, `StudentEnrollCourse`) for transcript creation, and views designed for security purposes.
* **Conceptual data model (requirements):** each student will see his/her own record; instructors create their courses; students receive their transcripts.

![Three-schema architecture example (Slide 23)](../slides/figures/ch02_p23.jpg)

*(Slides 24–25 reuse the Chapter 1 STUDENT/SECTION/GRADE_REPORT data and the transcript view — the external schema comprises the name and features of the view table.)*

### Mappings (Slide 26)
* Each user group refers to its own external schema.
* The DBMS must transform a request on an external schema into a request on the conceptual schema, and then into a request on the internal schema for processing.
* The processes of transforming requests and results between levels are called **mappings**.
* Programs refer to an external schema and are mapped by the DBMS to the internal schema for execution.

---

## Data Independence
*(Slide 27)*

* When a schema at a lower level is changed, **only the mappings** between this schema and higher-level schemas need to be changed in a DBMS that fully supports data independence.
* The higher-level schemas themselves are unchanged.
* Hence, application programs need not be changed, since they refer to the external schemas.

---

## DBMS Languages
*(Slides 28–30)*

### Data Definition Language (DDL)
* Used by the DBA and database designers to specify the **conceptual schema** of a database.
* In many DBMSs, the DDL is also used to define internal and external schemas (views).
* Examples:
  ```sql
  CREATE DATABASE employees;
  DROP DATABASE employees;
  ```
* In some DBMSs, separate languages are used:
  * **SDL** (Storage Definition Language) → internal schema
  * **VDL** (View Definition Language) → external schemas

### Data Manipulation Language (DML)
* Used to specify database **retrievals and updates**.
* DML commands (data sublanguage) can be **embedded** in a general-purpose programming language (**host language**) such as COBOL, C, or an assembly language.
* Alternatively, **stand-alone** DML commands can be applied directly (**query language**).

### Two main types of DML
| Type | Characteristics | Example |
| :--- | :--- | :--- |
| **High-level / Non-procedural (declarative)** | Set-oriented; specify **what** data to retrieve rather than **how**. | SQL |
| **Low-level / Procedural** | Record-at-a-time; specify **how** to retrieve data; include constructs such as looping. | — |

---

## DBMS Interfaces
*(Slides 31–32)*

* Stand-alone query language interfaces.
* Programmer interfaces for embedding DML in programming languages:
  * Pre-compiler approach
  * Procedure (subroutine) call approach
* User-friendly interfaces:
  * **Menu-based** — popular for browsing on the web
  * **Forms-based** — designed for naïve users
  * **Graphics-based** — point and click, drag and drop, etc.
  * **Natural language** — requests in written English
  * Combinations of the above
* Other interfaces:
  * Speech as input and output
  * Web browser as an interface
  * **Parametric interfaces** (e.g., bank tellers) using function keys
  * Interfaces for DBAs: creating accounts, granting authorizations, setting system parameters, changing schemas or access paths

---

## Database System Utilities & Other Tools
*(Slides 33–35)*

### Utilities
Most DBMSs have utilities that help the DBA manage the database system, e.g.:
* Loading data stored in files into a database (includes data conversion tools)
* Backing up the database periodically (on tape)
* Reorganizing database file structures
* Report generation utilities
* Performance monitoring utilities
* Other functions: sorting, user monitoring, data compression, etc.

### Other tools
* **Data dictionary / repository** — stores schema descriptions and other information such as design decisions, application program descriptions, user information, usage standards, etc.
* **Application development environments and CASE** (computer-aided software engineering) tools — e.g., PowerBuilder (Sybase), Builder (Borland).

**Data dictionary entry example (Slide 35):**

```text
Data Element Name: Patient_Sex
Aliases:           Sex
Description:       A single character code with two possible values:
                     M ... Sex is male
                     F ... Sex is female
Where Used:        Patient-Details
```
