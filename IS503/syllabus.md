# Course Syllabus: IS 503 Database Concepts and Applications

**Institution:** Middle East Technical University (METU)  
**Department / Institute:** METU Informatics Institute, Department of Information Systems  
**Course Code:** IS 503 (Catalog Code: 9010503)  
**Title:** Database Concepts and Applications  
**Course Credits:** 3 METU Credits / 8.0 ECTS  
**Prerequisites:** None  
**Departmental Role:** Core Deficiency Program Course & Doctoral Qualifying Examination (DCE) Subject Area  

---

## 👨‍🏫 Instructor & Teaching Assistant

### Instructor
* **Name / Title:** Prof. Dr. Tuğba Taşkaya Temizel
* **Email:** [ttemizel@metu.edu.tr](mailto:ttemizel@metu.edu.tr)
* **Department:** Information Systems, METU Informatics Institute

### Teaching Assistant
* **Name / Title:** Yağmur Kara
* **Email:** [yagmurk@metu.edu.tr](mailto:yagmurk@metu.edu.tr)

### Online Platforms
* **Course Portal:** [ODTUClass](https://odtuclass.metu.edu.tr/) — All official announcements, lecture slide decks, assignment briefs, and submission portals are maintained on ODTUClass.
* **Hands-on Training:** [DataCamp Classroom](https://www.datacamp.com/) — Integrated training modules and practical interactive SQL assignments.

---

## 🎯 Course Objectives

Students will:
* Comprehend the key concepts of relational database management system.
* Develop skills for efficient database design.
* Understand the role of database management systems in information system design.
* Understand the multi-user database concerns such as concurrency control and recovery.

---

## 📝 Course Content

There will be formal lectures, assignments (4), and a project. Students will submit a proposal at the beginning of the course and during the semester they are required to work on their project and submit necessary reports at intervals.

---

## 🎓 Course Learning Outcomes

Students will:
* **Describe** the properties of a relational database system.
* **Apply** Entity-Relationship (ER) and Extended ER techniques to model a relational database.
* **Implement** an effective relational database such as by applying normal forms and following best practices in ER-to-relational mapping.
* **Conduct** operations using SQL and relational algebra.
* **Differentiate** between concurrency control algorithms.
* **Differentiate** between recovery algorithms.
* **Describe** a single and multi-user database system.
* **Explain** concurrency control problems.

---

## 💡 Instructional Pedagogy & Methods

* **Flipped Learning Approach:**
  * Lecture notes and core concept videos are recorded and made available in advance.
  * Students are expected to watch the video lectures and review the reading materials **before coming to class**.
  * Classroom time is dedicated to interactive discussions, problem-solving workshops, modeling critiques, and quiz sessions.
* **DataCamp Classroom Integration:**
  * Dedicated interactive coursework and exercises will be assigned through DataCamp Classroom to develop practical SQL mastery.
* **Term Project:**
  * Students undertake a comprehensive database design and implementation project simulating real-world engineering lifecycles.

---

## 📊 Grading & Evaluation Scheme

| Component | Weight | Description & Guidelines |
| :--- | :---: | :--- |
| **Final Examination** | **30%** | Comprehensive cumulative examination covering all theoretical, relational, normalization, and transaction concepts. |
| **Quizzes** | **25%** | • Administered regularly to test comprehension under the flipped learning model.<br>• **One lowest quiz grade is discarded**.<br>• **Mini Assignments:** Administered periodically; one lowest mini-assignment grade is discarded, and their average score is graded as equivalent to one quiz. |
| **Assignments** | **25%** | Problem sets, ER/EER modeling exercises, relational mapping challenges, and DataCamp training coursework. |
| **Term Project** | **20%** | Comprehensive database engineering project: requirements specification, conceptual ER/EER design, relational schema mapping, normalization, and full SQL implementation with application integration. |
| **Total** | **100%** | |

---

## 📅 Course Chapter Outline

The syllabus corresponds to the curriculum based on Ramez Elmasri & Shamkant B. Navathe's *Fundamentals of Database Systems*:

| Chapter | Topic Title | Core Concepts & Focus Areas |
| :---: | :--- | :--- |
| **Ch. 1** | **Introduction to Conceptual Modeling** | • Basic definitions: Data, Database, DBMS, Mini-world, Database System<br>• DBMS functionality: Define, construct, manipulate, share & concurrent processing<br>• Characteristics of database approach: Self-describing meta-data, program-data independence, data abstraction, multiple views<br>• Advantages: Enforcing integrity, controlling redundancy, transaction processing<br>• When to use vs. when NOT to use a DBMS |
| **Ch. 2** | **Database System Concepts and Architecture** | • Data models, schemas, and instances<br>• Three-schema architecture (Internal, Conceptual, External) and data independence (logical & physical)<br>• DBMS languages (DDL, DML, VDL) and interfaces<br>• Database system environment, centralized and client-server architectures |
| **Ch. 3** | **Database Modeling using ER & Extended ER (EER)** | • Entity types, entity sets, attributes (simple, composite, multivalued, derived, key)<br>• Relationship types, degree, roles, structural constraints (cardinality ratios: 1:1, 1:N, M:N, participation: total vs. partial)<br>• Weak entity types and identifying relationships<br>• EER concepts: Subclasses, superclasses, specialization, generalization, constraints (disjoint/overlapping, total/partial), and Union types (Categories) |
| **Ch. 4** | **The Relational Data Model & Relational Database Constraints** | • Relational model concepts: Domains, attributes, tuples, relations<br>• Relational constraints: Domain constraints, Key constraints (candidate keys, primary keys), Entity integrity, and Referential integrity (foreign keys)<br>• Update operations (insert, delete, update) and dealing with constraint violations |
| **Ch. 5** | **Relational Database Design by ER-to-Relational Mapping** | • 7-step ER-to-relational mapping algorithm:<br>  1. Regular entity types<br>  2. Weak entity types<br>  3. 1:1 binary relationships (foreign key, merged, cross-reference)<br>  4. 1:N binary relationships<br>  5. M:N binary relationships<br>  6. Multivalued attributes<br>  7. N-ary relationship types |
| **Ch. 6** | **EER-to-Relational Mapping** | • Mapping specialization/generalization options (4 options: multiple relations for superclass/subclass, subclass relations only, single relation with one type attribute, single relation with multiple type flags)<br>• Mapping shared subclasses (multiple inheritance)<br>• Mapping categories (union types) using surrogate keys |
| **Ch. 7** | **The Relational Algebra** | • Unary relational operations: SELECT ($\sigma$), PROJECT ($\pi$), RENAME ($\rho$)<br>• Set theory operations: UNION ($\cup$), INTERSECTION ($\cap$), SET DIFFERENCE ($-$), CARTESIAN PRODUCT ($\times$)<br>• Binary relational operations: JOIN (Theta join, Equijoin, Natural join $\bowtie$), DIVISION ($\div$)<br>• Additional relational operations: Generalized projection, aggregate functions ($\Im$), outer joins (left, right, full) |
| **Ch. 8** | **SQL (Structured Query Language)** | • SQL Schema definition and data types (CREATE TABLE, DROP, ALTER)<br>• Specifying constraints (PRIMARY KEY, UNIQUE, NOT NULL, FOREIGN KEY ON DELETE/UPDATE CASCADE/SET NULL, CHECK)<br>• Basic retrieval queries: SELECT-FROM-WHERE block<br>• Ambiguous attribute names, aliasing, pattern matching (LIKE), set operations, NULL value handling<br>• Nested subqueries, correlated subqueries, EXISTS, IN, ANY, ALL<br>• Aggregate functions (COUNT, SUM, AVG, MIN, MAX), GROUP BY, and HAVING clauses |
| **Ch. 9** | **SQL Programming** | • Database programming techniques & architectures<br>• Embedded SQL, dynamic SQL, SQL CLI, and JDBC/ODBC connections<br>• Database stored procedures and user-defined functions<br>• Active database concepts and Triggers (Event-Condition-Action model)<br>• SQL Views and updatability of views |
| **Ch. 10** | **Functional Dependencies and Normalization** | • Informal design guidelines for relation schemas (clear semantics, reducing redundant values, reducing null values, preventing spurious tuples)<br>• Functional Dependencies (FDs): Definition, inference rules (Armstrong's axioms: reflexivity, augmentation, transitivity)<br>• Normal forms based on primary keys: First Normal Form (1NF), Second Normal Form (2NF), Third Normal Form (3NF)<br>• General definitions of 2NF and 3NF; Boyce-Codd Normal Form (BCNF) |
| **Ch. 11** | **Relational Database Design Algorithms & Further Dependencies** | • Properties of relational decompositions: Non-additive (lossless) join property and Dependency preservation property<br>• Testing for lossless join using matrix algorithm<br>• Algorithms for minimal covers and synthesizing 3NF schemas<br>• Algorithms for BCNF decomposition<br>• Multivalued dependencies (MVDs) and Fourth Normal Form (4NF)<br>• Join dependencies and Fifth Normal Form (5NF) |
| **Ch. 12** | **Introduction to Transaction Processing Concepts & Theory** | • Introduction to transaction processing: Read/Write operations, transaction states (active, partially committed, committed, failed, aborted)<br>• System log and commit point<br>• Desirable properties of transactions: **ACID** (Atomicity, Consistency, Isolation, Durability)<br>• Schedules (histories) of transactions: Conflict serializability, testing via precedence (serialization) graph<br>• Recoverability, cascade-less schedules, and strict schedules |

---

## 📚 Course Textbooks & Reference Materials

### Primary Textbook
* **Ramez Elmasri, Shamkant B. Navathe**, *Fundamentals of Database Systems*, Pearson / Addison-Wesley, 6th/7th Edition.
  * Slides and lecture structures closely follow Elmasri & Navathe's curriculum.

### Supplementary Reference Books
* **Abraham Silberschatz, Henry F. Korth, S. Sudarshan**, *Database System Concepts*, McGraw-Hill, 6th/7th Edition.
* **Raghu Ramakrishnan, Johannes Gehrke**, *Database Management Systems*, McGraw-Hill, 3rd Edition.
* **Hector Garcia-Molina, Jeffrey D. Ullman, Jennifer Widom**, *Database Systems: The Complete Book*, Pearson, 2nd Edition.

---

## 📋 Course Policies

### Attendance & Flipped Classroom Preparation
* Students are required to watch the assigned lecture video recordings and read textbook chapters **prior to each class meeting**.
* In-class activities, problem discussions, and quizzes depend directly on preparation.
* Missing classes directly impacts performance on in-class quizzes (which constitute 25% of the course grade).

### Submissions & Late Work
* All assignment solutions and project deliverables must be submitted via [ODTUClass](https://odtuclass.metu.edu.tr/) before the stated deadlines.
* Interactive DataCamp exercises must be completed within the active classroom assignment windows.
* Late submission policies will be enforced strictly according to department guidelines.

### Quizzes & Mini Assignments Policy
* One lowest quiz grade will be dropped automatically.
* One lowest mini-assignment grade will be dropped automatically, with the remaining mini-assignments averaged together to form one quiz grade.
* Make-up quizzes will **not** be administered, as the lowest drop policy accounts for unavoidable short absences.

### Academic Integrity & Generative AI Policy
* All assignments, quizzes, and project components must represent the original work of the individual student (or designated project team).
* Collaboration is encouraged for conceptual discussions, but code, schema designs, and write-ups must be independently produced.
* Generative AI tools (e.g., ChatGPT, Claude) can be used as learning aids to explore concepts and syntax, but direct verbatim submission of AI-generated materials is strictly prohibited. Students must be prepared to defend and explain any submitted code, design, or query in person.
