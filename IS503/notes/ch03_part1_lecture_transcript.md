# Chapter 3 (Part 1) — Lecture Video Transcript & Study Notes

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Topic:** Entity-Relationship (ER) Modeling — Basic Concepts, Design Phases, Attributes, Relationships & Weak Entities  
> **Associated Slides:** [Ch03-part1.pdf](../slides/Ch03-part1.pdf) (43 slides)  
> **Slide-by-Slide Notes:** [ch03_part1_er_model_slides.md](ch03_part1_er_model_slides.md)  
> **Next Part (Constraints & Cardinality):** [ch03_part2_lecture_transcript.md](ch03_part2_lecture_transcript.md) | [Slide Notes](ch03_part2_er_constraints_slides.md)  

---

## Table of Contents
1. [Lecture Overview & Context](#lecture-overview--context)
2. [1. Overview of the Database Design Process](#1-overview-of-the-database-design-process)
   - [1.1 Functional Requirements vs. Data Requirements](#11-functional-requirements-vs-data-requirements)
   - [1.2 Conceptual, Logical, and Physical Design](#12-conceptual-logical-and-physical-design)
3. [2. Conceptual vs. Logical vs. Physical ERDs (Instagram Example)](#2-conceptual-vs-logical-vs-physical-erds-instagram-example)
4. [3. Data Modeling Notations (Chen vs. Crow's Foot)](#3-data-modeling-notations-chen-vs-crows-foot)
5. [4. Basic ER Concepts: Entities and Attributes](#4-basic-er-concepts-entities-and-attributes)
   - [4.1 Entities, Entity Types, and Entity Sets](#41-entities-entity-types-and-entity-sets)
   - [4.2 Types of Attributes](#42-types-of-attributes)
   - [4.3 Key Attributes & Composite Keys](#43-key-attributes--composite-keys)
6. [5. Requirements Analysis: The COMPANY Database Walkthrough](#5-requirements-analysis-the-company-database-walkthrough)
   - [5.1 The Linguistic Heuristic (Nouns vs. Verbs)](#51-the-linguistic-heuristic-nouns-vs-verbs)
   - [5.2 Initial Draft and Its Critical Flaws](#52-initial-draft-and-its-critical-flaws)
7. [6. Relationships and Relationship Types](#6-relationships-and-relationship-types)
   - [6.1 Definition, Degree, and Instances](#61-definition-degree-and-instances)
   - [6.2 Distinct Relationships Between the Same Entity Types](#62-distinct-relationships-between-the-same-entity-types)
   - [6.3 Recursive Relationships & Role Names](#63-recursive-relationships--role-names)
8. [7. Attributes of Relationships](#7-attributes-of-relationships)
9. [8. Weak Entity Types & Identifying Relationships](#8-weak-entity-types--identifying-relationships)
   - [8.1 Real-World Motivation: METU Healthcare Benefit Case Study](#81-real-world-motivation-metu-healthcare-benefit-case-study)
   - [8.2 Defining Characteristics & Chen Notation](#82-defining-characteristics--chen-notation)
   - [8.3 Critical ER Design Pitfalls (No Key Duplication)](#83-critical-er-design-pitfalls-no-key-duplication)
10. [Full Verbatim Lecture Transcript](#full-verbatim-lecture-transcript)

---

## Lecture Overview & Context

This lecture serves as the foundational introduction to **Conceptual Data Modeling** using the **Entity-Relationship (ER) Model** (based on Elmasri & Navathe, Chapter 3). Prof. Dr. Tuğba Taşkaya Temizel walks through:
1. Why database design separates functional and data requirements.
2. The lifecycle of database modeling (Conceptual $\to$ Logical $\to$ Physical).
3. The core building blocks: Entities, Attributes (simple, composite, multivalued, derived), and Keys.
4. How to analyze requirements using the COMPANY database scenario.
5. Why initial entity-only drafts fail and how relationships resolve redundancy.
6. Recursive relationships, role names, and relationship attributes.
7. Weak entities and partial keys, highlighted with an intuitive real-world case study from METU.

---

## 1. Overview of the Database Design Process

Database design begins with a **Miniworld** (Universe of Discourse) problem. Requirements are collected and divided into two fundamental streams:

```mermaid
flowchart TD
    MW["Miniworld Problem / Business Need"] --> RCA["Requirements Collection & Analysis"]
    
    subgraph DataPath["Data Modeling Track (IS 503 Focus)"]
        RCA --> DR["Data Requirements<br>(What data to store: accounts, products, courses)"]
        DR --> CD["Conceptual Design<br>(Entities & Relationships — DBMS-independent)"]
        CD --> CS["Conceptual Schema<br>(High-Level ER / EER Model)"]
        CS --> LD["Logical Design / Data Model Mapping<br>(Relational Schema, Keys, Column Types)"]
        LD --> LS["Logical Schema<br>(DBMS-Specific: PostgreSQL, Oracle, MySQL)"]
        LS --> PD["Physical Design<br>(Storage structures, indexes, record clustering)"]
        PD --> IS["Internal Schema"]
    end

    subgraph FuncPath["Software Engineering Track (UML / Apps)"]
        RCA --> FR["Functional Requirements<br>(Operations, user interactions, business logic)"]
        FR --> FA["Functional Analysis<br>(Use Cases, High-Level Transaction Spec)"]
        FA --> APD["Application Program Design<br>(Java, Python, PHP architecture)"]
        APD --> TI["Transaction Implementation"]
        TI --> AP["Application Programs"]
    end

    LS -.-> APD
    IS -.-> TI
```

### 1.1 Functional Requirements vs. Data Requirements
* **Functional Requirements:** Describe *what the software does* (operations, business logic, calculations, user workflows). Modeled using UML use cases, activity diagrams, and sequence diagrams; implemented in application code (Python, Java, PHP).
* **Data Requirements:** Describe *what data must be stored persistently* in the system (entities, attributes, structures). Modeled using **Entity-Relationship (ER) Diagrams**; implemented in a DBMS.

### 1.2 Conceptual, Logical, and Physical Design
* **Conceptual Design (DBMS-Independent):** Focuses strictly on the high-level semantic structure of the miniworld (entities, relationships, attributes). Completely independent of whether the target DBMS is MySQL, Oracle, MongoDB, or an XML store.
* **Logical Design (DBMS-Specific):** Maps the conceptual schema to a specific data model (typically the relational model). Column data types, primary keys, and foreign keys are explicitly defined.
* **Physical Design (Internal Schema):** Details file organization, indexing, disk block allocation, and access paths. Handled largely by the DBMS engine and DBAs; invisible to conceptual modeling.

---

## 2. Conceptual vs. Logical vs. Physical ERDs (Instagram Example)

To illustrate the progression, the instructor uses a real-world photo-sharing platform (similar to Instagram):

| Phase | Description & Characteristics | Example in Instagram Scenario |
| :--- | :--- | :--- |
| **Conceptual ERD** | Initial rough sketch capturing business concepts and relationships on paper. **No data types** or implementation details. | Entities identified: `Photo`, `Album`, `Location`, `Comment`, `Tag`. Rough attribute names placed without types. |
| **Logical ERD** | Refined model incorporating business requirements. **Column types are assigned**, primary keys established, and cardinalities sketched. | `Photo(photo_id: INT, upload_date: DATETIME, file_path: VARCHAR)`. Foreign keys and participation constraints indicated. |
| **Physical ERD** | Verified blueprint ready for database implementation in a specific DBMS. Includes storage types, constraints, and intermediate join tables. | Exact vendor data types (`VARCHAR(255)`, `BIGINT AUTO_INCREMENT`), foreign key indexes, constraints, and normalization fixes. |

> [!NOTE]
> In industry practice, this progression is **iterative**, not a rigid waterfall. Designers start with a rough conceptual model and continually elaborate and refine as edge cases emerge.

---

## 3. Data Modeling Notations (Chen vs. Crow's Foot)

* **Chen Notation:** Developed by Peter Chen (1976). Uses geometric shapes:
  * **Rectangle:** Entity type
  * **Oval:** Attribute
  * **Diamond:** Relationship type
  * **Underline:** Primary Key
  * **Double Shapes:** Weak entities / Multivalued attributes / Identifying relationships
  * *Primary notation used in academic literature and this course's lecture slides.*
* **Crow's Foot Notation:** Widely used in modern industry CASE tools (e.g., MySQL Workbench, Erwin, DBeaver). Uses tabular entity boxes with crow's foot branch symbols at relationship endpoints to indicate cardinalities ($0..1$, $1..1$, $0..N$, $1..N$).
* *Students are expected to be fluent in reading both notations.*

---

## 4. Basic ER Concepts: Entities and Attributes

### 4.1 Entities, Entity Types, and Entity Sets

```mermaid
classDiagram
    class EntityType_STUDENT {
        <<Entity Type (Schema)>>
        +student_id: String [Key]
        +name: String
        +department: String
    }

    class EntityInstance_John {
        <<Entity Instance>>
        student_id = "2024001"
        name = "John Smith"
        department = "IS"
    }

    class EntityInstance_Enes {
        <<Entity Instance>>
        student_id = "2024002"
        name = "Enes Gok"
        department = "IS"
    }

    EntityType_STUDENT <|-- EntityInstance_John : Instance of
    EntityType_STUDENT <|-- EntityInstance_Enes : Instance of
```

1. **Entity:** A specific object or thing in the miniworld that has an independent existence (e.g., employee John Smith, research department, student Enes, IS 503 course).
2. **Entity Type:** The schema definition defining a collection of entities that possess the same set of attributes (analogous to a `class` or `type` in object-oriented programming).
3. **Entity Set:** The current collection of entity instances stored in the database at a specific snapshot in time. This set is dynamic and updates in real time whenever records are inserted or deleted.

### 4.2 Types of Attributes

Attributes describe the properties of an entity. Each attribute is bound to a **value set (domain)** such as integers, strings, subranges ($1..10$), or categorical enums (e.g., Gender: `M`, `F`).

| Attribute Type | Definition | Example from Lecture | Chen Notation |
| :--- | :--- | :--- | :--- |
| **Simple (Atomic)** | Cannot be divided into smaller subparts. | `SSN`, `Gender` | Single oval |
| **Composite** | Can be divided into smaller subcomponents; can form a hierarchical tree. | `Name(FirstName, MiddleName, LastName)`<br>`Address(StreetAddress(Number, Street, Apt#), City, State, Zip)` | Hierarchy of connected ovals |
| **Multi-valued** | An entity may have multiple values for this attribute simultaneously. | `{Color}` of a garment (red, blue, green)<br>`{PreviousDegrees}` of a graduate student | **Double oval** |
| **Composite Multi-valued** | Nested composite attributes with multiple values per entity instance. | `{PreviousDegrees(College, Year, Degree, Field)}` | Double oval with attached sub-ovals |
| **Derived** | Value is calculated/computed from other stored attributes or database state. | `Age` derived from `BirthDate` and `CurrentDate`<br>`NumberOfEmployees` derived by counting rows in `EMPLOYEE` | **Dashed / Dotted oval** |

### 4.3 Key Attributes & Composite Keys
* **Key Attribute:** An attribute whose values are distinct for every individual entity in the entity set. Uniquely identifies a tuple.
* **Underline Convention:** In Chen notation, the key attribute name is underlined.
* **Composite Keys:** A key composed of multiple attributes together (e.g., vehicle registration plate consisting of `(CityCode, LetterCode, NumberCode)`).
* **Candidate Keys:** An entity type may have more than one candidate key (e.g., a student entity may have both `Student_ID`, Turkish National ID `TCKN`, and `Passport_Number`).

---

## 5. Requirements Analysis: The COMPANY Database Walkthrough

### 5.1 The Linguistic Heuristic (Nouns vs. Verbs)
When reading an unstructured business requirements specification:
* **Repeated Nouns** usually signal candidate **Entity Types** (e.g., *Department*, *Project*, *Employee*, *Dependent*).
* **Verbs** usually signal candidate **Relationship Types** (e.g., *manages*, *works for*, *controls*, *works on*, *supervises*).
* **Descriptive Nouns / Adjectives** usually signal **Attributes** (e.g., *name*, *SSN*, *salary*, *birthdate*, *hours per week*).

### 5.2 Initial Draft and Its Critical Flaws
The lecture presents the common beginner mistake: drawing entity boxes and stuffing all attributes and relationships directly into the boxes:

```
[ DEPARTMENT ] ── (Name, Number, Manager, ManagerStartDate, Locations)
[ PROJECT ]    ── (Name, Number, Location)
[ EMPLOYEE ]   ── (Name, SSN, Address, Salary, BirthDate, WorksOn(Project, Hours), Supervisor, Department)
[ DEPENDENT ]  ── (EmployeeSSN, DependentName, Sex, BirthDate, Relationship)
```

**Why this initial draft is fatally flawed:**
1. **Embedded Relationships:** `WorksOn(Project, Hours)` and `Department` are shoved inside `EMPLOYEE` as complex multivalued attributes instead of relationships.
2. **Redundancy & Data Duplication:** `EmployeeSSN` is hardcoded inside `DEPENDENT`; `Supervisor` is duplicated as a text attribute inside `EMPLOYEE`.
3. **Loss of Integrity:** If an employee moves or a project code changes, changes must be made in dozens of places, causing anomalies.

---

## 6. Relationships and Relationship Types

### 6.1 Definition, Degree, and Instances
* **Relationship:** Relates two or more distinct entities with a specific business meaning (e.g., "John Smith *works for* Research Department").
* **Relationship Type:** Schema description defining the association between participating entity types. Represented by a **diamond-shaped box**.
* **Degree:** Number of participating entity types:
  * **Binary:** Degree 2 (e.g., `WORKS_FOR` connects `EMPLOYEE` and `DEPARTMENT`).
  * **Ternary:** Degree 3 (connects 3 entity types).
* **Relationship Set:** The current mathematical set of active relationship instances at a given point in time ($r_i = (e_1, e_2)$).

### 6.2 Distinct Relationships Between the Same Entity Types
Multiple distinct relationship types can exist between the identical pair of entity types:
* `EMPLOYEE` $\xrightarrow{\text{WORKS\_FOR}}$ `DEPARTMENT`: Every employee works for one department.
* `EMPLOYEE` $\xrightarrow{\text{MANAGES}}$ `DEPARTMENT`: Only specific managerial employees manage a department.
* *Even though both connect `EMPLOYEE` and `DEPARTMENT`, they have completely different business semantics, cardinalities, and attributes.*

### 6.3 Recursive Relationships & Role Names

```mermaid
flowchart LR
    EMP["EMPLOYEE"] ---|"1: supervisor"| SUP{"SUPERVISION<br>(Recursive)"}
    SUP ---|"N: supervisee"| EMP
```

* **Definition:** A relationship type where the **same entity type participates more than once** in different roles.
* **Golden Rule of ER Diagrams:** **Never duplicate entity boxes!** Do not draw two `EMPLOYEE` boxes. Keep a single `EMPLOYEE` box and loop two lines into the `SUPERVISION` diamond.
* **Role Names:** Because the participating entity type is identical, the connecting lines **must be annotated with role names** (e.g., `supervisor` and `supervisee`) to eliminate ambiguity.

---

## 7. Attributes of Relationships

Attributes do not only belong to entities; they can also be attached directly to **relationship types (diamonds)**.

> [!IMPORTANT]
> **The Critical Placement of `Hours`:**  
> In the COMPANY database, an employee works a certain number of hours per week on a specific project.
> * If you attach `Hours` to `EMPLOYEE`: It means the total weekly hours the employee works across the entire company.
> * If you attach `Hours` to `PROJECT`: It means the total project duration or budgeted workload.
> * **Correct Placement:** `Hours` depends on the **combination** of (Employee, Project). Therefore, it must be attached directly to the `WORKS_ON` relationship diamond!
> 
> Similarly, `StartDate` represents the date an employee became manager of a department, so it belongs on the `MANAGES` relationship diamond.

---

## 8. Weak Entity Types & Identifying Relationships

### 8.1 Real-World Motivation: METU Healthcare Benefit Case Study
The instructor provides an intuitive personal example from Middle East Technical University (METU):

> *"As an employee at Middle East Technical University, I can use the university health services. My dependent, my daughter, can also receive the same health benefits through my employment.*  
> *However, my daughter **does not have a student ID or a staff ID** in the university database. When I visit the health center, I enter my staff ID, and the system looks up my profile and displays my dependents.*  
> *Her existence in the university health system depends strictly on my active employment. If I leave METU, her record is automatically removed.*  
> *She cannot exist in the system independently. This is the exact definition of a **Weak Entity**."*

### 8.2 Defining Characteristics & Chen Notation

```mermaid
flowchart LR
    EMP["EMPLOYEE<br>(Owner Entity)"] === ID_REL{{"DEPENDENTS_OF<br>(Identifying Rel)"}}
    ID_REL === DEP[["DEPENDENT<br>(Weak Entity)"]]
    DEP --- DEP_NAME["(Dependent_Name)<br>[Partial Key: Dashed Underline]"]
    DEP --- DOB["(BirthDate)"]
    DEP --- SEX["(Gender)"]
```

| Element | Definition & ER Rules | Chen Graphic |
| :--- | :--- | :--- |
| **Weak Entity Type** | An entity type that does not possess its own primary key. | **Double rectangle** |
| **Owner (Identifying) Entity** | The strong entity type that provides the primary key needed to identify the weak entity. | Single rectangle |
| **Identifying Relationship** | The relationship associating the weak entity with its owner. | **Double diamond** |
| **Partial Key (Discriminator)** | An attribute that uniquely distinguishes weak entity instances *belonging to the same owner entity* (e.g., first name among siblings). | Oval with **dashed / dotted underline** |
| **Total Participation** | Weak entities are existence-dependent; every weak entity must be associated with an owner. | **Double line** connecting weak entity to relationship |

### 8.3 Critical ER Design Pitfalls (No Key Duplication)

> [!CAUTION]
> **Never Duplicate Keys in Conceptual ER Diagrams:**
> 1. **Do NOT put `Employee_SSN` inside `DEPENDENT` as an explicit attribute in an ER diagram.** The connection is already modeled by the `DEPENDENTS_OF` identifying relationship. Adding `Employee_SSN` into `DEPENDENT` introduces redundant attributes and violates conceptual modeling principles.
> 2. **Do NOT replicate Foreign Keys in connected entities.** In conceptual ER modeling, you do not write foreign keys. Foreign keys only emerge during the **Logical Design** phase when mapping relationships into relational tables.
> 3. In the eventual relational model transformation:
>    $$\text{Primary Key}(\text{DEPENDENT}) = \{\text{Employee\_SSN}, \text{Dependent\_Name}\}$$
>    The owner's primary key combines with the partial key into a composite primary key.

---

## Full Verbatim Lecture Transcript

Below is the complete transcript of the lecture recording for Chapter 3, Part 1:

<details open>
<summary><strong>Expand / Collapse Verbatim Lecture Transcript</strong></summary>

```text
Hello everyone, today we are going to start learning Entity-Relationship models. In today's course, we are going to cover entity-relationship model concepts, why we need it, and what are the basic elements that we may make use of when it comes to design.

So before moving on, first of all, we have to see the overview of the database design process. As you may see here, we have a miniworld problem, and then we collect requirements, and then we start analyzing them. The requirements actually comprise two types of elements: the first part is the functional elements, and the second part is the data requirements.

So the functional elements are actually related to the software design, right? Like what will be the functionalities, what kind of operations it is going to provide, and so forth. The data requirements are the things that we would like to store in our system. Maybe it could be the user accounts, or if it's an e-commerce program, you would like to store the data items, the products that you are going to actually sell, okay? So these will be the data requirements.

So in this course, actually in the ER diagram, what we are doing is that we are dealing with the data requirements. So the functional requirements are actually handled, for example, by UML design and so forth.

So we start at the conceptual design. Here we decide what will be our entities, what would be our relationships, okay? So it will be the high-level data model, high-level design of our miniworld problem, and these are DBMS-independent. So you're going to see in MySQL or there are actually a lot of alternatives that you can use when it comes to design the relationship between the data items and so forth, okay? So therefore we actually call it DBMS-independent.

Then it comes to the DBMS-specific part. So actually you conclude your conceptual design, the elements, the relationships, and then you have to determine what type of database will be suitable for your problem. So here it could be like relational data model, it could be XML databases, spatial data models, and so forth. Once you actually decide on that, you may actually need to choose the product. Maybe if it's relational database model, you may actually prefer Oracle or MySQL or another one, okay?

Then you actually implement your design in here by using the relational data model constraints. And then the physical design: actually you don't care about it at all, it's actually transformed in terms of like files or records, but as I said, it's actually not your concern, okay?

Likewise, in the functional analysis, for example, you made your design by UML and so forth, and now you actually choose whether you're going to implement it with PHP or Java or Python, and then of course this will be actually specific to your application program, okay? So for example, maybe you may need to communicate with the database, so again you have to choose the application-specific options in order to communicate with your databases, okay?

So you collected your data requirements, and the next step is to put this design on paper. So in the conceptual ER models, you actually start with a simple approach: you have the entities and relationships, so you determine them very roughly and then put them on the paper.

Assume that your target is to create an application which is similar to Instagram, right? So in this application, you have your album, you can actually upload your photos under this album, and each photo has a location, and people can comment on the photos, and even you can tag the photos, okay? So as you may actually notice, you put like photo, location in a very rough manner, and you determine the attributes. This is the entity, you know, I drew, and then you actually later on decide on the attribute names here. These are attribute names, this is the attribute names, but as you may notice, we don't have the data type yet, okay? So these are just roughly sketching your ideas on the paper. So therefore we call it conceptual, because it actually reflects the basic concepts in your design.

Then you started to detail your design, therefore we actually call it logical ERD. It models information gathered from business requirements, and it is more complex than the conceptual model in that the column types are set. So as you may notice in here again, okay, in the previous one we had the photo, and still we have the attributes, but look at the differences: right now we determined the attribute types as well, okay? Even we determined the keys, okay?

So right now we are going to see these connections, okay, that I'm actually drawing, so don't worry about this, it actually shows the participation, right? So we are going to cover it later on, okay? But here the basic difference between the conceptual and logical ERD is that you detail your design a bit more, where you actually decide on the column types and so forth.

And this is the final step: in the physical ERD, this is the actual design blueprint of a relational database. As you may see, even we have increased the number of entities here because we actually noticed that there are some missing parts. So it's actually right now verified, and it includes the data types, you know, the column types and the keys, you know, the relationships is actually much more concrete, and it's actually ready to be transformed into a relational design, the tables and so forth.

So if it comes to see the differences between the conceptual, logical, and the physical: as you can see, in the conceptual, it includes all the entity names and relationships. In the logical, we have now attributes, the keys, you know, and so forth. And in the physical one, actually we have much more details like column data types, you know, column names, and of course it's actually the verified and actually much more extensive concept compared to conceptual design, because we actually elaborate more on the entities and the relationship between each other.

But of course, in the real world, there is no very concrete visualization or transformation between these conceptual models; it's a kind of an iterative process. You start with the conceptual, and then you elaborate more on this design. So the actual differences or this transformation between them can be vague.

So there are many notations for data modeling, and we are going to use often the Chen design. Examples on this presentation are based on it. But we are also going to be familiar with the Crow's Foot, because it's also being used in many database application programs, so therefore you need to know both. So to stick to the summary, don't worry about it because it's actually the summarization of, let's say, Chen's notation at the top and the Crow's Foot notation in the middle. So in this lecture we are going to cover all of them, but it's just an introduction of those differences.

Let's start with the basic concepts in the ER models. We start with the entities. So entities are specific objects or things in the miniworld that are represented in the database. For example, the employee John Smith, the research department, project P1. If you think about student affairs system, each student, each of you actually is a student, okay? So let's say here it will be like student, okay, and it will be your name, and you are actually studying in Information Systems department, and instead of project one we can say that it's a course you are taking, IS 503 course.

Attributes are properties used to describe an entity. For example, an employee entity may have the attributes name, social security number, address, and birthday. If you think about student affairs system, each student has a student number, student name, surname, address, and birthday as well.

A specific entity will have a value for each of its attributes. For example, a specific employee entity may have name like John Smith, social security starting with 123, the address, and so forth, the birthday, okay?

And each attribute has a value set or data type associated with it. An attribute could be like an integer, maybe it's actually showing your age. It could be like string, it could be maybe your address information, okay? Or it could be like a subrange: it may take between 1 and 9, or it may take 1 and 3, and so forth. It could be even categorical, maybe you will determine the gender of the person, so you can actually select like female or male, okay?

Types of attributes can be three types:
The simple one: each entity has a single atomic value for the attribute. So the keyword "atomic" is important because it says that it's not decomposed, okay?

If you think about composite, the attribute may be composed of several components. If you think about your address, it includes your apartment number, house number, street, state, zip code, country, okay? And you may actually combine them together and then you may call it address, so it's composite. For example, name: first name, middle name, and last name, they all actually correspond to name. But in the simple, like social security number and gender, you can't decompose it further, okay? These are the atomic values for the attribute.

The third option is multivalued attribute. An entity may have multiple values for this attribute. For example, previous degrees of a student, okay? If you think about a PhD student, she graduated, she completed her BS degree and as well as master's degree, so she has like two previous degrees as well. Therefore we call it multivalued. Or if you think of a garment, okay, a garment will not necessarily have one color, it may have multicolors, so you may say that this garment has blue, red, or green, so it has a multivalued attribute.

In general, composite and multivalued attributes may be nested arbitrarily to any number of levels, although this is rare. For example, previous degrees of a student is a composite multivalued attribute denoted by previous degrees: college, year, degree, and field. So if you think about this one, this is the composite attribute, right, because these four fields actually correspond to just degree information, right? But then you have like previous degrees, so this degree will have multiple entries, okay? So degree is a composite attribute, but you may actually enter it multiple times, therefore it's multivalued and composite attribute.

Another example of a composite attribute as you can see here: address. And it could be nested as well, as you can see, it comprises street address, city, state, and zip. And street address, on the other hand, comprises number, street, and apartment, so it can be a hierarchical composite attribute as well.

Types of attributes can be simple, composite, multivalued, and another option is the derived attribute. An attribute whose value is calculated or derived from other attributes. It doesn't actually need to be physically stored within the database; instead, it can be derived by using an algorithm. For example, an employee's age (EMP_AGE) may be found by computing the integer value of the difference between the current date and the birth date of the employee.

Why do we actually need to use them? If you think about statistics, okay, for example, how many students enrolled in my class, or how many of them dropped the course, how many passed the course? These are actually aggregated, and these are actually computed by using other fields. Maybe you need to run a query, and they have to be stored maybe temporarily in certain attributes, okay? So derived attributes actually may facilitate that calculation, you know? You actually compute them once, and now you can start keeping them in your attribute, and once another employee comes or another student arrives, you know, enrolls in the course or drops the course, the statistics will be updated accordingly. So derived attribute, you can also think about statistics as well.

What about the entity types? Entities with the same basic attributes are grouped or typed into an entity type. For example, the entity type employee or project; in student affairs system, it could be student, course, or department. A database usually contains groups of entities that are similar. For example, a company employing hundreds of employees may want to store similar information concerning each of the employees, and these employee entities share the same attributes, but each entity has its own values for each attribute.

You can resemble it to like programming languages, okay? For example, you create a variable, but this variable, for example, may be an integer or it could be just a string, but instead of writing them like integer, string, this could be like entity types like student or department. You can also resemble it to object-oriented programming.

An entity type defines a collection or set of entities that have the same attributes, and each entity type in the database is described by its name and attributes. So entities with the same basic attributes are grouped or typed into an entity type.

An attribute of an entity type for which each entity must have a unique value is called a key attribute of the entity type. For example, Turkish identity number of an employee or of a student, or a student number, okay? These will be defined as the key, and in each entity we actually need to show that it actually includes a key, because we need to query them and try to find the relevant tuples effectively. So a key actually uniquely identifies each tuple in an entity set.

A key attribute may be composite, because we can actually define attributes like composite or multivalued and so forth. So a key attribute may be also composite, like vehicle tag number or license plate number, right? We actually have the city number and also some letters which actually imply the location that you are living or you actually bought the car from, and some counter.

An entity type may have also more than one key, like the car entity type may have two keys: vehicle identification number (VIN) or vehicle tag number (license plate number). So for example, in the student affairs system, we may have two alternatives for keys: it could be passport numbers for foreign students, student numbers which are actually used mainly in the system, but as well as your Turkish identity number. In the design, when it comes to show them in a diagram, you actually underline them.

Now let's revisit, you know, all these concepts again, and now let's put them on the diagram. So an entity type is displayed in a rectangular box: here, CAR is my entity type. Attributes are displayed in ovals: we have attributes like registration, vehicle ID, model, make, color, and year. Each key attribute is underlined: here, registration and vehicle ID are both my keys. Multivalued attributes are displayed in double ovals: here, the car may have more than one color, so therefore we actually use double ovals. And components of a composite attribute are connected to the oval representing the composite attribute: here, registration is my composite attribute, it comprises state and number.

Each entity type will have a collection of entities stored in the database, and it's called an entity set. Like set of all employees, departments, set of all students. So if you think about our class, we have around like 30 people, so our entity set comprises these 30 people or the students' data. The entity type will be the student, and the set includes around 30 instances.

Entity set is the current state of the entities at that time that are stored in the database. What it means with the current state is the real-time information. Again, if you think about student affairs system, whenever someone is enrolled to the course, it's going to be updated, so my entity set will be updated once a student is enrolled to my class.

CAR entity set: here we have three entities. Look, entity type is CAR, and the gray boxes, the entities: we have three instances, so it actually comprises my entity set, each of them is my entity. The name CAR is used to refer to both entity type and entity set, so you will see that sometimes we actually use this name interchangeably.

So if we go back to our company database, we need to create a database schema design based on the following requirements of the company database, okay? Now we're going to read it, and we try to actually decide on the entities and relationships together, okay?

So let's start:
"The company is organized into departments." Okay, so here it's in capital letters, but DEPARTMENT is an important entity.
"Each department has a name, number, and an employee who manages the department." So name, number, these could be like the attribute names, right, because they are actually properties of the department. And here it says "an employee who manages the department." So here "manages" is a relationship, okay? An employee is managing the department.
"We keep track of the start date of the department manager."
"A department may have several locations."

Think about that: when I read this scenario, you may actually notice that there are some clues. Most of the time, nouns, if they are repeated frequently, they actually correspond to entity types, okay? When you encounter like verbs, they most of the time correspond to the relationships.

So let's move on:
"Each department controls a number of projects." Projects will be here like entities, and "each project has a unique name, unique number, and is located at a single location." As you can see here, we actually describe the project, so these will be the attributes: unique name, location, and unique number.

We continue:
"We store each employee's social security number, address, salary, gender, and birthday." So again, we continue on the employee, and as you may notice, the following words belong to attributes, so they will be attributes.
"Each employee works for one department, but may work on several projects." Works for: look, this is a verb, right? So this will be my relationship: each employee works for one department, but may work on several projects. We have projects, so again, another candidate for an entity.
"We keep track of the number of hours per week that an employee currently works on each project." Look: the number of hours per week that an employee currently works. It means that this will be an attribute again.
"We also keep track of the direct supervisor of each employee." So again, we have employee, but we have also supervisor. But don't forget that supervisor is also a type of an employee.
"Each employee may have a number of dependents." Have: again, the verb is a relationship, and dependent is again an entity.
"For each dependent, we keep track of their name, gender, birthday, and relationship to the employee." So again, this will be my attributes.

Based on the requirements, we can identify four initial entity types. Why it says initial? Because it's actually the first draft of our design. So at the beginning of the presentation, as you may notice, this is actually the conceptual design: we actually start with these initial drafts. We have Department, Project, Employee, Dependent.

So look, I have Department, and don't forget that we use rectangular boxes in order to denote the entity types. So we have Department, Project, Employee, and Dependent. And these ovals are my attributes, like name, number, manager, manager start date, and locations. If you remember, when we actually underline them, these correspond to my keys, so name and number together determine uniquely each entity in the Department entity type. Again, for the Project, we have name, number, these are the keys. And when they are double, it means that it's actually multivalued, so it means that the department may be located in more than one place.

If you look at the Employee, it may actually look a bit complicated right now. We have several attributes: department, birthday, social security number, sex; look, name is the composite attribute where it comprises first name, middle name, last name; and we have supervisor, address, and works on. It means that it's again multivalued and it's also composite, includes project and hours. And we have Dependent as well, so again it actually includes four attributes.

But as you may notice, there is something weird going on here, because we didn't actually establish any link between the entities! We don't have any relationships, and even though we actually encounter some relations, we actually put them like attributes in the entities part, like "works on", for example. Although it should be like a relationship, we actually put it like an attribute in here: employee works on project and hours.

And here another problem is that we have lots of duplicates. I don't know whether you noticed it, but here in the Dependent we have employee, you have to hard-code it, and we also have employee in here, okay? The supervisor also should be an employee here. So here we don't have any integrity at all, because all of them are shown like they are independent attributes from each other.

So in the initial design, of course it's the first draft, but it's actually missing an important part: there are some duplicates, we can't actually show the relationships, and even the attributes in a unique way. So therefore we have to refine the initial design by introducing the relationships, so also we won't actually have duplicates at all. The initial design is typically not complete; some aspects in the requirements will be represented as relationships.

So ER model has three main concepts:
- Entities: we have already seen it, we actually show them like entity and entity sets, including the instances.
- Attributes: could be simple, composite, or multivalued, even it could be derived as well.
- Relationships: the relationship types and relationship sets.

Now we are going to see the relationship concepts. A relationship relates two or more distinct entities with a specific meaning. "An employee John Smith works on the ProductX project": here again, if you notice, the verb "works on" actually takes place between two different entities: an employee and a project, right? In the second one: "employee Franklin Wong manages the Research department." Here again, this verb is a relation, and this relation actually relates two entities, which are employee and department.

Relationships of the same type are grouped or typed into a relationship type, like entity type, okay? So we can define something called "works on", and this relationship type will take place between employee and project participation. Likewise, "manages" could be again a relationship type, and it will actually take place between the employee and the department, so they participate together into the manages relationship.

The degree of the relationship type is the number of participating entity types. Like both "manages" and "works on" are binary relationships, because they are actually connected to two entities. If they actually are connected to three entities, it will be ternary relationships, and it actually goes on like this.

So let's actually show this on an example. Now we have employee works for department. So employee and department are my entity sets. In my entity set, I have E1, E2, E3, and so forth. And in the department set, I have instances D1, D2, and D3. Now, "works for" is a relation, okay, so therefore I use R notation in order to denote this relationship.

So if it comes to reading, we can say that E1 is working for D1, E2 is working for D2... like E7 is working for D3, and it's active on R7 relationship. And even actually we can see a different participation here. We call it participation because we can say that in the Department D3, in terms of "works for", there are actually three participants in the relationship, right? R5, R6, and R7, okay? So it means that there are three employees working in the D3 department.

If you look for D2, how many lines are you counting? This one, R2 and R4, okay? So these two employees who are E2 and E4 are participating in D2 instance, okay? So here you can see how the relationship goes on.

But the thing is that: look, this is also important because we have to cover them in detail in cardinality part: each employee is only working in one department, therefore you can only see just one line. Look, this is one line, one line, and so forth. But on the other hand, a department may have one or more than one entries, right? Because if you look at D1, D2, and D3: in D1 it includes three employees, in D2 two lines ending up in D2, and likewise in D3 there are two lines ending up in D3, okay? So it means that it includes more than one entries. So we actually later on call that many participation, but in the employee part there is only single participation, okay, because each employee may only work for one department.

Let's do the example on employee and project again. So here our relation is "works on", and here how we can read it: an employee is working on a project. So we have again the same instances in employee set, and we have numerous instances for the project. As you can see, employee E1 is working for project P1, E2 is working in P1, and so forth.

Now again, I would like to get your attention: the cardinality, as we call it: look, an employee can actually work on multiple projects. So let's see here: let's see E3, can you see that he is working in like three projects? If we just follow the line, E3 is working in project P2, and if we follow the other line, he is working in P3, and he is working in P4, okay?

Now if we look at another one, let's mark it with blue: we have E4, so she is working on P3, okay? So an employee can work in at least one project or at most a number of projects. But also the same cardinality is true for the project as well, because when we actually count the number of lines, like for P1 it's like 2, for P2 1, for P3 2, and P4 2. So it means that a project may comprise one employee or many employees as well. We are going to actually come to that point later on.

So relationship type is the schema description of a relation. It identifies the relationship name and the participating entity types, and it also identifies certain relationship constraints. The relationship set is the current set of relationship instances represented in the database. In the previous case, the R notation, the R1s, are not my relationship type, these are the instances, okay? And again, it actually shows the current state, the real-time information.

So previous figures display the relationship sets, we have already seen it. How we can show it: we actually use a diamond-shaped box here. So here, this is my relation, okay? These are my entities. So here there are actually two participating entities for my relation "works for": employee and department, so it's a binary relationship, okay? An employee may work in only one department, but a department may have a number of employees. But now we are not actually showing this cardinality yet; at the moment you have to know that we actually show the relationship in a diamond-shaped box, and we write it down.

So if we just go back to our example company database, let's actually revise the requirements:
The company now is organized into departments. Each department has a name, number, and an employee who manages the department. We keep track of the start date of the department manager, and department may have several locations.

In this wording, previously we have already mentioned entities and also the relationships, okay? So again, I would like to get your attention on the verbs: look, each department controls a number of projects, each employee works for one department, or works on project, or each employee may have a number of dependents, okay, and so forth, okay?

So we can actually show them as relations, listed here: like "works for", "manages" as well, "controls", "works for", "supervision" (an employee is supervising another employee), and "dependents of" between the employee and dependent. So it actually means the following: you are working in a company, maybe for your son or daughter you would like to get some health benefits, okay, using the company's facilities, okay? So therefore they actually specified dependents: it could be your mother or father, as I said, maybe your spouse and so forth.

Now let's work on the concepts that we have learned so far on an example. This is the company database we were studying at the beginning, and this is the final and the correct version. So this actually represents all the concepts we have learned so far on this diagram.

First of all, we learned Department, right? So here we have entities here: Department, Project, and Employee, okay? And also the Dependent, so these are my entities.

The second thing we have learned is relations: these diamond boxes show the relations, okay? So this is a relation, this is another one, this is another one, this is another one, this is another one.

So now I'm going to actually show you how we can actually read the diagram:
An employee can work in at least one, at most in one department, and department may include a number of employees, okay?
So for this part, let's read it: an employee can manage a department, but not all the employees can manage the department, right? But a department should at least have one minimum of employees as manager, or at most again one manager eventually.

So this is interesting: we call this part recursive relations, because look, the participating entities are the same! An employee is supervising another employee, or an employee is supervised by another employee, okay? So here, in order not to confuse the reader, we actually put the roles here, because here I put the role of "supervisor" in this part, and you put the "supervisee" role on the other line, okay? So this is a recursive relation where the participating entities are exactly the same.

Let's read this part right now: a department can control any number of projects, but a project is controlled by one department, okay? So first of all, I can read that part from that line, and I can read from the reverse.
Let's do it for the "works on": an employee can work on multiple projects, and any project actually may include N number of employees, so you can read from both sides.

So again, let's recall the things we have learned:
This is double ovals, so the department may be located in different locations.
Because these are underlined, these are the keys, right? This is also the key.
And this is the composite attribute, if you remember: name includes first name, middle name, and last name.
And also another interesting thing is that this is number of employees: look, this is dotted line, so we call it a derived attribute, okay? You know I mentioned that we can actually calculate the statistics and then we can actually store it. So here, number of employees is stored as a derived attribute attached to the department entity. But it's actually calculated based on the employee table, okay? So for example, for each department, whenever you insert or delete or update some information, this number of employees will be updated, the calculation accordingly, okay? So therefore it's a derived attribute: you don't actually calculate it like in Excel or software and update it manually at all times; it's actually calculated automatically by the system, therefore it's a derived attribute, okay?

Another interesting thing is that you can attach attributes to relationships! So this means that this attribute is really related to the relationship: "works on" -> "hours". It means that you actually keep how many hours a specific employee is working on a particular project, okay? I can't actually put it to Project, right? Because if I put it, the meaning will change dramatically: it may actually imply how many hours that project will last. If I put hours in the Employee table, again it will indicate something very different: it may mean how many hours a specific employee is working in the company, okay? It will be an overall number, okay? So you have to be very careful about where to attach these attributes: you can attach them to the entities, or you can attach them to the relationships as well.

There are also particular interesting things: I'm going to come to these double lines in here and also what are these kind of things and how we can read it later.

So in this refined design, some attributes from the initial entity types are refined into relationships. If you remember, in the first one, we were actually lacking relationships, like actually we put manager of department as an attribute previously; now it's actually turned into a relationship like "manages". Likewise, "works on" turned into a relation. Don't forget that they are actually identified based on the verbs when you read a paragraph or a requirement document.

In general, more than one relationship type can exist between the same participating entity types. "Manages" and "works for" are distinct relationship types between Employee and Department. Look: the participating entities, Employee and Department, are exactly the same, but the relations are different. In the first one, you indicate who is actually managing the department; in the second one, the relationship is showing who works for the department. So "manages" and "works for" are two different relations, but again the participating entities are exactly the same.

Each entity type participating in a relationship type plays a particular role. Role name is written on the line connecting entity types and relationships. In here, as you can see in the diagram, here we wrote "employee" in here and "department" here, but this is actually very repetitive, as you may notice, because we already have Department here, so we mentioned the department role in here, and in the Employee this is also exactly the same: an employee is working in a department. So the roles are again very related to the entities, so they actually take the same name, therefore we can actually consider it as redundant.

But it actually makes sense when you use recursive relations. If we need to look at this example: this is a recursive relation, and this is a binary relationship actually, because we have Employee. Here the participating entities are exactly the same. This is actually equivalent to: Employee supervises Employee. But actually in an ER diagram, we never replicate the entities in order to show these relations! Look, this is a replication: an Employee and an Employee. These are redundant, and redundant things we can't put in an ER diagram!

Therefore, we actually use the same entity, like in here: we put a relationship here, but actually we use this line in order to denote that this is the role of supervisor, and this is another line in order to show that this role is supervisee. So an employee is supervising any number of employees; an employee is supervised by only one supervisor, okay? So if you actually look at the set, we have employee and supervisor in here, because it has the same participating entities, so we actually use Employee again, okay?

So let's try to read this entity relationship supervising example: employee E1 is supervising E2, because I am actually following this line of supervising E2, okay? And for example, E1 is supervised by E5: look, E5 is supervising E1, okay? So we can actually use this one.

We have dealt with strong entities: Department, Student, Project, these are all strong entities because they have their own keys.

As an example for weak entity, consider the following situation: I'm an employee in Middle East Technical University, right? So I can actually use the health services in our university, but I also want my dependent, like my daughter, to get the same health services like me from the university. Actually, she has this opportunity, okay? But however, as long as I stay as a member of the Middle East Technical University, she can still get the benefits. But if I leave the university, she will no longer get the benefits, okay?

So her presence in this university health system depends on my presence in the system. If I leave the system, automatically all her records should be deleted from the system. So therefore, this is an example for a weak entity, like in the dependent case, okay?

Some things or somebody's presence should actually be dependent on something strong, a strong entity, like in this case, okay? So therefore, like I can't actually assign—or the system business logic cannot assign—a student ID or a staff ID to my daughter, okay? What happens is the following: for example, when I go to the health services, I actually enter my staff ID, and when I enter it, it actually points out the dependents on my system, on my profile, and I can choose my daughter there. So she doesn't have any student ID, she doesn't have a staff ID, but based on my profile, the system can see my dependents automatically and she can actually get the benefits, okay? So this is an example, a good example for a weak entity.

So they don't have any key, but it actually makes use of a key of a strong entity, like in this case: a dependent entity is identified by the dependent's first name and a specific employee with whom the dependent is related to. So here we have the employee: look, employee ID and employee name. Employee ID is the key here. In the dependent table, we don't actually have the key.

Also, don't forget an important thing in the ER diagram: we never should use the same key all over the ER diagram! For example, in Employee, I define employee ID there, but I can't actually define the same attribute name in Dependent, because it's already pointing towards that attribute name. So it's actually redundancy, and it implies that they are independent. If I put it in several places like in Dependent and Employee, it means that it is wrong and it's actually a duplication.

Together with the employee ID and the first name, it is going to become a composite primary key. So it means that employee ID and first name should be used together as a key; they actually both together identify the unique entries in my database.

For the first part, if it actually doesn't make sense, I'm going to show an example, a wrong example: look, an Employee, here we have the ID as an attribute, right? So in Dependent, although I actually make use of employee ID, I can't actually use employee ID like this: this is an incorrect design, we can't do that, okay? Because in order to establish this link, if I want this attribute to be defined or to be integrated in my relation, we have to put a relation there, okay? And this is called like weak entity, and we actually use double lines in the relation and double lines in the participation.

Why? Because we are going to see this one in detail later on: it means the following: this is mandatory, okay? The minimum cardinality and maximum cardinality is 1: a dependent should have an employee in the system, at least one employee and at most one employee in the system. So it means that my daughter can be defined on my profile, but no one actually can have the same dependent on his or her profile, okay? One dependent can only belong to one employee, but he or she has to be totally dependent, totally belong to one employee. But I can have any number of dependents, right? So it means that this is just a single line, and it means that I can have N number of dependents like this.

Most important things: don't forget that you can't actually use the same attribute names, like employee ID here. We can't actually use it. And another thing: for a weak entity, again for Dependent, this is weak entity, we use it with double boxes: you can't have a key like this and underline it! Again, this is the wrong specification. Weak entities are identified by the combination of the particular entity they are related to in the identifying relationship type. So a partial key, if it exists, of the weak entity type, we actually put it with dotted lines.

So again, we come back to our first diagram: look, this is weak entity, look, this is dotted line, so this is important! It means that this is the partial key of the weak entity, so therefore you actually put the dotted line. Why can't I just use name? Because there could be many dependents who will be sharing the same name, okay? So where is the key coming from? It will be coming from SSN! But you may not be imagining how it will eventually turn into a key of the dependent: because of this relationship! So this is very important to specify, okay? An employee may have N number of dependents, and the dependent may have—look, this is double line—at least a minimum of 1 and maximum of 1 employee, okay?

These actual numbers, M and N and 1s, show the participation number, but we are going to come to that point again later on. So let's come to our previous example: an employee has N number of dependents, and the dependent may have only one employee, okay? So later on, you are going to see that this will actually become only two tables. Right now we are going to see how to design them effectively, but later on we are going to actually see how to transform all these designs into a relational model.

When we actually transform them into a relational model, it is going to end up with two tables: one will be the Employee and the second will be the Dependent. So in the Dependent, we will be having the social security number and name together defined as the key, okay?

But right now, don't forget that, for example, the project number here can be only specified in here; I can't use project number in Employee, okay? This is a bad design. When you check that, it means that you refer to them as if they are actually different from each other, but eventually when you put them, these will be duplication and there will be lots of errors, possibilities of errors which may arise when you run this database, okay?

Likewise again here: department number, for example, you can't actually put it like here in Employee, okay? Because if you just write it in here, you imply something very different: you replicate department number here and number here. So each attribute should be shown only in its related entity or relationship; you can't duplicate them.

A relationship type can have attributes like, for example, hours per week for "works on". The relationships may have attributes as well. So again, if we just revisit it: although we mentioned it like start date here, start date actually is concerning with "manages": which employee started managing in which department, so we keep that date. Likewise, hours: hours is related to how many hours each employee is working in a specific project. Don't forget that when you put hours in Project, it's completely different meaning: it means how many hours a project lasts. If I put hours in Employee, the meaning will totally change: like how many hours an employee is working in the company, looking in the whole company, okay? But here the meaning is totally different. So you have to be really careful when it comes to decide whether it's the entity or the relationship that you have to attach this attribute to.
```

</details>
