# Chapter 1 — Introduction and Conceptual Modeling

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch01.pdf](../slides/Ch01.pdf) (30 slides, based on Elmasri & Navathe)  
> **Companion Study Guide:** [week_01_introduction_and_conceptual_modeling.md](week_01_introduction_and_conceptual_modeling.md)

---

## Table of Contents
1. [Course Information](#course-information)
2. [Basic Definitions](#basic-definitions)
3. [Example: A University Database](#example-a-university-database)
4. [Typical DBMS Functionality](#typical-dbms-functionality)
5. [Main Characteristics of the Database Approach](#main-characteristics-of-the-database-approach)
6. [Motivation for Using a DBMS](#motivation-for-using-a-dbms)
7. [Advantages of Using the Database Approach](#advantages-of-using-the-database-approach)
8. [Additional Implications of the Database Approach](#additional-implications-of-the-database-approach)
9. [Extending Database Capabilities](#extending-database-capabilities)
10. [When NOT to Use a DBMS](#when-not-to-use-a-dbms)

---

## Course Information
*(Slides 1–3)*

### Grading
| Component | Weight |
| :--- | :---: |
| Assignments | 25% |
| Quizzes *(one of the lowest grades is discarded)* | 25% |
| Final | 30% |
| Project | 20% |

* **Mini Assignments** — one of the lowest grades is discarded; their average is graded as **one quiz**.

### Logistics
* **Contact:** ttemizel@metu.edu.tr
* **Teaching Assistant:** Yağmur Kara — yagmurk@metu.edu.tr
* Course materials are on **ODTUClass**; assignments are uploaded there.
* **Course book:** Ramez Elmasri, *Fundamentals of Database Systems*. Slides are mostly based on Elmasri's presentations.
* **Videos:** Lectures are recorded; you are supposed to watch them **before** coming to class — the course uses a **flipped learning** approach.
* The course collaborates with **DataCamp Classroom**; some training assignments will be given there.

### Syllabus (as listed on Slide 3)
1. Introduction to Conceptual Modeling
2. Database System Concepts and Architecture
3. Database Modeling using the Entity-Relationship (ER) and Extended ER (EER)
4. The Relational Data Model and Relational Database Constraints
5. Relational Database Design by ER-to-Relational Mapping
6. EER-to-Relational Mapping
7. The Relational Algebra
8. SQL
9. SQL Programming
10. Functional Dependencies and Normalization for Relational Databases
11. Relational Database Design Algorithms and Further Dependencies
12. Introduction to Transaction Processing Concepts and Theory

---

## Basic Definitions
*(Slide 5)*

| Term | Definition |
| :--- | :--- |
| **Data** | Known facts that can be recorded and have an implicit meaning. |
| **Database** | A collection of related data. |
| **Mini-world** | Some part of the real world about which data is stored in a database (e.g., student grades and transcripts at a university). |
| **Database Management System (DBMS)** | A software package/system to facilitate the creation and maintenance of a computerized database. |
| **Database System** | The DBMS software together with the data itself. Sometimes, the applications are also included. |

---

## Example: A University Database
*(Slides 6–9)*

**Mini-world:** part of a UNIVERSITY environment.

**Some mini-world entities:** `STUDENT`s, `COURSE`s, `SECTION`s (of courses), (academic) `DEPARTMENT`s, `INSTRUCTOR`s.

### Sample data

**STUDENT**

| Name | StudentNumber | Class | Major |
| :--- | :---: | :---: | :---: |
| Smith | 17 | 1 | CS |
| Brown | 8 | 2 | CS |

**SECTION**

| SectionIdentifier | CourseNumber | Semester | Year | Instructor |
| :---: | :--- | :--- | :---: | :--- |
| 85 | MATH2410 | Fall | 98 | King |
| 92 | CS1310 | Fall | 98 | Anderson |
| 102 | CS3320 | Spring | 99 | Knuth |
| 112 | MATH2410 | Fall | 99 | Chang |
| 119 | CS1310 | Fall | 99 | Anderson |
| 135 | CS3380 | Fall | 99 | Stone |

**GRADE_REPORT**

| StudentNumber | SectionIdentifier | Grade |
| :---: | :---: | :---: |
| 17 | 112 | B |
| 17 | 119 | C |
| 8 | 85 | A |
| 8 | 92 | A |
| 8 | 102 | B |
| 8 | 135 | A |

### Some mini-world relationships
* `SECTION`s are of specific `COURSE`s
* `STUDENT`s take `SECTION`s
* `COURSE`s have prerequisite `COURSE`s
* `INSTRUCTOR`s teach `SECTION`s
* `COURSE`s are offered by `DEPARTMENT`s
* `STUDENT`s major in `DEPARTMENT`s

> **Note:** The above could be expressed in the **Entity-Relationship (ER) data model**.

---

## Typical DBMS Functionality
*(Slides 10–11)*

* **Define** a database — in terms of data types, structures and constraints.
* **Construct or Load** the database on a secondary storage medium.
* **Manipulate** the database — querying, generating reports, insertions, deletions and modifications to its content.
* **Concurrent Processing and Sharing** by a set of users and programs — yet keeping all data valid and consistent.

---

## Main Characteristics of the Database Approach
*(Slides 12–19)*

### Internal storage format example (Slide 13)
A database that stores student information keeps an internal record description such as:

| Data Item Name | Starting Position in Record | Length in Characters (bytes) |
| :--- | :---: | :---: |
| Name | 1 | 30 |
| StudentNumber | 31 | 4 |
| Class | 35 | 4 |
| Major | 39 | 4 |

### Characteristics
1. **Self-describing nature of a database system**
   * A DBMS **catalog** stores the description of the database. This description is called **meta-data**.
   * This allows the DBMS software to work with different databases.
2. **Insulation between programs and data** — called **program-data independence**.
   * Allows changing data storage structures and operations without having to change the DBMS access programs.
3. **Data Abstraction**
   * A **data model** is used to hide storage details and present users with a conceptual view of the database.
4. **Support of multiple views of the data**
   * Each user may see a different view of the database, which describes only the data of interest to that user.
5. **Sharing of data and multiuser transaction processing**
   * Allows a set of concurrent users to retrieve and update the database.
   * **Concurrency control** within the DBMS guarantees that each transaction is correctly executed or completely aborted.
   * **OLTP** (Online Transaction Processing) is a major part of database applications.

### Example of a view (Slide 17)
One view for those who want to see the **transcript** of students:

| StudentName | CourseNumber | Grade | Semester | Year | SectionId |
| :--- | :--- | :---: | :--- | :---: | :---: |
| Smith | CS1310 | C | Fall | 99 | 119 |
| Smith | MATH2410 | B | Fall | 99 | 112 |
| Brown | MATH2410 | A | Fall | 98 | 85 |
| Brown | CS1310 | A | Fall | 98 | 92 |
| Brown | CS3320 | B | Spring | 99 | 102 |
| Brown | CS3380 | A | Fall | 99 | 135 |

> The transcript view is *derived* by combining `STUDENT`, `SECTION`, and `GRADE_REPORT` — it is not stored separately.

---

## Motivation for Using a DBMS
*(Slide 20)*

**Why use a database system instead of a file?** Because of the characteristics of the database approach:
* Self-describing nature of a database system
* Insulation between programs and data
* Sharing of data and multiuser transaction processing
* Support of multiple views of the data

---

## Advantages of Using the Database Approach
*(Slides 21–25)*

### 1. Enforcing integrity constraints
* E.g., the value of the `Class` data item within each `STUDENT` record must be an integer between 1 and 5.
* The value of `Name` must be a string of no more than 30 alphabetic characters.

### 2. Controlling redundancy in data storage and in development and maintenance efforts
* **Redundancy** = the same data is stored in more than one file (duplication of data in different files), leading to a waste of space and possible integrity errors.
* **Hazards of redundancy:**
  1. **Duplication of space and effort of maintenance** — e.g., an update to "grade" should be reflected in all places where grade is stored.
  2. **Prone to inconsistencies**
     * You may forget to update all places where "grade" is stored.
     * Data may still be inconsistent because updates are applied independently by each user group — e.g., group 1 enters the grade as **A** and group 2 erroneously enters it as **B**.
* **Solution:** Store each logical data item in only one place — **data normalization**.

### 3. Other advantages
* Sharing of data among multiple users.
* Restricting unauthorized access to data.
* Providing persistent storage for program objects.
* Providing storage structures for efficient query processing.

---

## Additional Implications of the Database Approach
*(Slides 26–27)*

* **Potential for enforcing standards** — crucial for the success of database applications in large organizations. Standards refer to data item names, display formats, screens, report structures, meta-data (description of data), etc.
* **Reduced application development time** — the incremental time to add each new application is reduced.
* **Flexibility to change data structures** — the database structure may evolve as new requirements are defined.
* **Availability of up-to-date information** — very important for online transaction systems such as airline, hotel, and car reservations.
* **Economies of scale** — by consolidating data and applications across departments, wasteful overlap of resources and personnel can be avoided.

---

## Extending Database Capabilities
*(Slide 28)*

New functionality is being added to DBMSs in the following areas:
* Scientific applications
* Image storage and management
* Audio and video data management
* Data mining
* Spatial data management
* Time series and historical data management

These give rise to new research and development in incorporating new data types, complex data structures, new operations, and storage and indexing schemes in database systems.

---

## When NOT to Use a DBMS
*(Slides 29–30)*

### Main inhibitors (costs) of using a DBMS
* High initial investment and possible need for additional hardware.
* Overhead for providing generality, security, concurrency control, recovery, and integrity functions.

### When a DBMS may be **unnecessary**
* The database and applications are simple, well defined, and not expected to change.
* There are stringent real-time requirements that may not be met because of DBMS overhead.
* Access to data by multiple users is not required.

### When **no DBMS may suffice**
* The database system is not able to handle the complexity of data because of modeling limitations.
* The database users need special operations not supported by the DBMS.
