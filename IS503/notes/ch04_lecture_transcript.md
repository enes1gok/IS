# Chapter 4 — Lecture Video Transcript & Study Notes

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Topic:** Enhanced Entity-Relationship (EER) Modeling — Superclasses, Subclasses, Inheritance, Specialization/Generalization, Constraints, Lattices & Union Categories  
> **Associated Slides:** [Ch04 EER Modelling.pdf](../slides/Ch04%20EER%20Modelling.pdf) (38 slides)  
> **Slide-by-Slide Notes:** [ch04_eer_model_slides.md](ch04_eer_model_slides.md)  
> **Prerequisites:** [Chapter 3 (Part 1)](ch03_part1_lecture_transcript.md) & [Chapter 3 (Part 2)](ch03_part2_lecture_transcript.md)  

---

## Table of Contents
1. [Lecture Overview & Context](#lecture-overview--context)
2. [1. Introduction to the Enhanced ER (EER) Model](#1-introduction-to-the-enhanced-er-eer-model)
3. [2. Superclasses, Subclasses, and Type Inheritance](#2-superclasses-subclasses-and-type-inheritance)
   - [2.1 Subclass Definition & Semantic Purpose](#21-subclass-definition--semantic-purpose)
   - [2.2 Type Inheritance (Attributes & Relationships)](#22-type-inheritance-attributes--relationships)
   - [2.3 Why Specialization? (Two Core Reasons)](#23-why-specialization-two-core-reasons)
   - [2.4 Multiple Specializations on the Same Superclass](#24-multiple-specializations-on-the-same-superclass)
4. [3. Specialization vs. Generalization](#3-specialization-vs-generalization)
   - [3.1 Specialization (Top-Down Abstraction)](#31-specialization-top-down-abstraction)
   - [3.2 Generalization (Bottom-Up Synthesis: Vehicle Case)](#32-generalization-bottom-up-synthesis-vehicle-case)
5. [4. Constraints on Specialization and Generalization](#4-constraints-on-specialization-and-generalization)
   - [4.1 Determining Subclass Membership (Predicate vs. Attribute vs. User Defined)](#41-determining-subclass-membership-predicate-vs-attribute-vs-user-defined)
   - [4.2 Disjointness Constraint: Disjoint (`d`) vs. Overlapping (`o`)](#42-disjointness-constraint-disjoint-d-vs-overlapping-o)
   - [4.3 Completeness Constraint: Total (Double Line) vs. Partial (Single Line)](#43-completeness-constraint-total-double-line-vs-partial-single-line)
   - [4.4 The Manufacturing `PART` Case Study (Overlapping Specialization)](#44-the-manufacturing-part-case-study-overlapping-specialization)
6. [5. Specialization Hierarchies, Lattices, and Multiple Inheritance](#5-specialization-hierarchies-lattices-and-multiple-inheritance)
   - [5.1 Strict Hierarchies vs. Lattices](#51-strict-hierarchies-vs-lattices)
   - [5.2 Comprehensive METU University Case Study (`PERSON`, `STUDENT`, `EMPLOYEE`, `ALUMNUS`)](#52-comprehensive-metu-university-case-study-person-student-employee-alumnus)
   - [5.3 Shared Subclasses & Multiple Inheritance (`STUDENT_ASSISTANT`)](#53-shared-subclasses--multiple-inheritance-student_assistant)
   - [5.4 "IS-A" Relationship Semantics](#54-is-a-relationship-semantics)
7. [6. Modeling UNION Types Using Categories](#6-modeling-union-types-using-categories)
   - [6.1 Definition & Motivation for Categories](#61-definition--motivation-for-categories)
   - [6.2 The Vehicle Sales & Ownership Case (`OWNER` and `REGISTERED_VEHICLE`)](#62-the-vehicle-sales--ownership-case-owner-and-registered_vehicle)
   - [6.3 Shared Subclass (Lattice/Intersection) vs. Category (Union)](#63-shared-subclass-latticeintersection-vs-category-union)
   - [6.4 Generalization vs. Category Comparison](#64-generalization-vs-category-comparison)
8. [7. Practical Database Design Choices & Heuristics](#7-practical-database-design-choices--heuristics)
9. [Full Verbatim Lecture Transcript](#full-verbatim-lecture-transcript)

---

## Lecture Overview & Context

This lecture introduces the **Enhanced Entity-Relationship (EER) Model** (based on Elmasri & Navathe, Chapter 4 / Chapter 8). Prof. Dr. Tuğba Taşkaya Temizel guides students through:
1. The motivation for extending basic ER modeling to support complex enterprise applications and precise semantic constraints.
2. The concepts of **Subclasses**, **Superclasses**, and full **Type Inheritance** (inheriting both attributes and relationship types).
3. The distinction between top-down **Specialization** and bottom-up **Generalization**.
4. The two independent constraint dimensions: **Disjointness** ($d$ vs. $o$) and **Completeness** (Total vs. Partial).
5. The structural difference between a **Specialization Hierarchy** (tree) and a **Specialization Lattice** (multiple inheritance, illustrated with a METU university ecosystem).
6. **UNION Types / Categories** ($U$), explaining how they model heterogeneous collections that cannot be represented using classical generalization.
7. Pragmatic schema design heuristics (when to merge subclasses into superclasses, when to avoid union categories).

---

## 1. Introduction to the Enhanced ER (EER) Model

The **Enhanced Entity-Relationship (EER)** model was created to design more accurate, expressive database schemas. It allows designers to represent complex real-world data properties, hierarchies, and constraints far more precisely than traditional ER modeling:

* **Retains all traditional ER modeling primitives:** Entity types, entity sets, keys, simple/composite attributes, multivalued attributes, derived attributes, relationship types, and cardinality constraints.
* **Adds advanced semantic abstractions:**
  * Subclasses and Superclasses
  * Type Inheritance (attributes and relationships)
  * Specialization and Generalization
  * Specialization Hierarchies and Lattices (Multiple Inheritance)
  * Categories / UNION Types

---

## 2. Superclasses, Subclasses, and Type Inheritance

### 2.1 Subclass Definition & Semantic Purpose
* An entity type often has subgroupings of its entities that carry special meaning in the database application.
* **Superclass / Subclass Relationship:** An entity type $C$ (subclass) is a specialized subgrouping of entity type $G$ (superclass), denoted $C \subset G$.
  * *Example:* In a company, `EMPLOYEE` is the superclass. `SECRETARY`, `TECHNICIAN`, and `ENGINEER` are meaningful subclasses.
  * Every secretary is an employee ($e \in \text{SECRETARY} \implies e \in \text{EMPLOYEE}$).
* **Notation:** A line connecting the subclass to a circle labeled with the subset symbol ($\subset$) indicating the direction toward the superclass.

```mermaid
classDiagram
    class EMPLOYEE {
        <<Superclass>>
        +SSN [PK]
        +Name(Fname, Minit, Lname)
        +BirthDate
        +Address
    }
    class SECRETARY {
        <<Subclass>>
        +TypingSpeed
    }
    class TECHNICIAN {
        <<Subclass>>
        +TGrade
    }
    class ENGINEER {
        <<Subclass>>
        +EngType
    }
    EMPLOYEE <|-- SECRETARY : inherits
    EMPLOYEE <|-- TECHNICIAN : inherits
    EMPLOYEE <|-- ENGINEER : inherits
```

### 2.2 Type Inheritance (Attributes & Relationships)
An entity that is a member of a subclass inherits:
1. **All attributes** of the superclass (e.g., `Engineer` inherits `SSN`, `Name`, `BirthDate`, `Address`).
2. **All relationship types** participated in by the superclass (e.g., if `EMPLOYEE` participates in `WORKS_FOR` `DEPARTMENT`, every `ENGINEER` automatically participates in `WORKS_FOR`).

### 2.3 Why Specialization? (Two Core Reasons)
The instructor highlights the two fundamental criteria for deciding to create a subclass:
1. **Specific Attributes:** Certain attributes apply to *some*, but *not all*, entities of the superclass.  
   * *Example:* `TypingSpeed` is only meaningful for `SECRETARY`; `EngType` is only meaningful for `ENGINEER`. Rather than placing these on `EMPLOYEE` (which would leave them `NULL` for everyone else), we create distinct subclasses.
2. **Specific Relationships:** Certain relationship types are participated in *only* by members of a specific subclass.  
   * *Example:* Only `HOURLY_EMPLOYEE` can participate in the `BELONGS_TO` relationship with `TRADE_UNION`.  
   * *Example:* Only a `MANAGER` can participate in the `MANAGES` relationship with `PROJECT`.

### 2.4 Multiple Specializations on the Same Superclass
A single superclass can have multiple, independent specializations branching from it:
* Specialization 1 (by Job Type): `{SECRETARY, TECHNICIAN, ENGINEER}`
* Specialization 2 (by Managerial Role): `{MANAGER}`
* Specialization 3 (by Compensation Method): `{SALARIED_EMPLOYEE, HOURLY_EMPLOYEE}`
* An individual employee entity can belong to subclasses across *each* of these specializations simultaneously (e.g., John can be an `ENGINEER`, a `MANAGER`, and a `SALARIED_EMPLOYEE`).

---

## 3. Specialization vs. Generalization

| Aspect | Specialization | Generalization |
| :--- | :--- | :--- |
| **Direction** | **Top-Down** conceptual process | **Bottom-Up** conceptual process |
| **Starting Point** | Starts with a single general entity type (`EMPLOYEE`) | Starts with multiple distinct entity types (`CAR`, `TRUCK`) |
| **Action** | Divides it into specialized subclasses based on distinguishing characteristics | Synthesizes shared attributes into a single generalized superclass (`VEHICLE`) |
| **Abstraction** | Refinement / specialization | Generalization / reverse abstraction |

### 3.1 Specialization (Top-Down Abstraction)
Identifying subsets of an existing entity that possess unique properties or roles.

### 3.2 Generalization (Bottom-Up Synthesis: Vehicle Case)
* Suppose initial requirements identify:
  * `CAR(Vehicle_ID, License_Plate_No, Price, Max_Speed, No_Of_Passengers)`
  * `TRUCK(Vehicle_ID, License_Plate_No, Price, No_Of_Axles, Tonnage)`
* **The Optimization:** Notice that `Vehicle_ID`, `License_Plate_No`, and `Price` are identical across both.
* We generalize them into a superclass: `VEHICLE(Vehicle_ID, License_Plate_No, Price)`.
* We retain only subclass-specific attributes on the subclasses:
  * `CAR` retains `Max_Speed`, `No_Of_Passengers`.
  * `TRUCK` retains `No_Of_Axles`, `Tonnage`.

---

## 4. Constraints on Specialization and Generalization

Constraints govern which entities can belong to subclasses. They fall into two independent dimensions:

```mermaid
flowchart TD
    CONSTRAINTS["Specialization / Generalization Constraints"]
    
    subgraph MembershipRule["Membership Determination"]
        M1["Predicate-Defined<br>(Condition on superclass attribute)"]
        M2["Attribute-Defined<br>(All subclasses share same defining attribute)"]
        M3["User-Defined<br>(Manual assignment by database users)"]
    end
    
    subgraph DisjointnessRule["Disjointness Constraint"]
        D1["Disjoint (d)<br>At most ONE subclass"]
        D2["Overlapping (o)<br>Can belong to MULTIPLE subclasses simultaneously"]
    end

    subgraph CompletenessRule["Completeness Constraint"]
        C1["Total (Double Line)<br>Must belong to AT LEAST ONE subclass"]
        C2["Partial (Single Line)<br>Can belong to ZERO subclasses"]
    end

    CONSTRAINTS --> MembershipRule
    CONSTRAINTS --> DisjointnessRule
    CONSTRAINTS --> CompletenessRule
```

### 4.1 Determining Subclass Membership
1. **Predicate-Defined (Condition-Defined):** Membership is dictated by an explicit boolean predicate on an attribute of the superclass.  
   * *Notation:* Predicate condition written next to the subclass line (e.g., `Job_type = 'Secretary'`).
2. **Attribute-Defined Specialization:** When **all** subclasses in a specialization have their membership condition on the exact same superclass attribute (the *defining attribute*).  
   * *Notation:* Defining attribute name placed next to the arc from the circle to the superclass (e.g., `Job_type` above the circle pointing to `SECRETARY`, `TECHNICIAN`, `ENGINEER`).
3. **User-Defined:** No automated condition exists in the schema. Membership is entered manually by database users at runtime (e.g., admitting a customer into a VIP club).

### 4.2 Disjointness Constraint: Disjoint (`d`) vs. Overlapping (`o`)
* **Disjoint (`d`):** An entity can be a member of **at most one** subclass in that specialization. (Circle contains `d`).
  * *Example:* An employee cannot be both an hourly employee and a salaried employee simultaneously.
* **Overlapping (`o`):** The same real-world entity may be a member of **more than one** subclass in that specialization simultaneously. (Circle contains `o`).
  * *Example:* Manufacturing `PART` scenario.

### 4.3 Completeness Constraint: Total (Double Line) vs. Partial (Single Line)
* **Total Specialization (Double Line):** Every entity in the superclass **must** belong to at least one subclass in the specialization.
  * *Example:* Every employee must be either an hourly employee or a salaried employee.
* **Partial Specialization (Single Line):** Some entities in the superclass might not belong to any subclass.
  * *Example:* In `{SECRETARY, TECHNICIAN, ENGINEER}`, an administrative cleaner or cafeteria worker belongs to `EMPLOYEE`, but to none of these three subclasses.

### 4.4 The Manufacturing `PART` Case Study (Overlapping Specialization)
The instructor explains why manufacturing uses overlapping specialization:
* `PART(Part_No, Description)`
* Specializes into `MANUFACTURED_PART(Manufacture_Date, Batch_No, Drawing_No)` and `PURCHASED_PART(Supplier_Name, List_Price)`.
* **Why Overlapping (`o`):**
  * A part can be strictly purchased from a supplier.
  * A part can be strictly manufactured in-house.
  * **Both:** A raw component is purchased from a supplier (`PURCHASED_PART` with `Supplier_Name`, `List_Price`), processed, assembled, painted, or modified in the factory, and becomes a finished part (`MANUFACTURED_PART` with `Batch_No`, `Drawing_No`) while keeping the identical `Part_No`!
  * Thus, the entity instance with that `Part_No` exists simultaneously in both subclasses and has the union of all their attributes.

---

## 5. Specialization Hierarchies, Lattices, and Multiple Inheritance

### 5.1 Strict Hierarchies vs. Lattices
* **Specialization Hierarchy (Tree):** Every subclass participates in only **one** class/subclass relationship. Every subclass has exactly **one parent superclass**.
* **Specialization Lattice:** A subclass can participate in **more than one** class/subclass relationship. A subclass can have **two or more parent superclasses** (Multiple Inheritance).

```mermaid
flowchart TD
    PERSON["PERSON<br>(SSN, Name, Sex, Address, BirthDate)"]
    
    PERSON --- O_PER((o))
    O_PER === EMP["EMPLOYEE<br>(Salary)"]
    O_PER === ALUM["ALUMNUS<br>({Degrees})"]
    O_PER === STUD["STUDENT<br>(MajorDept)"]

    EMP --- D_EMP((d))
    D_EMP === STAFF["STAFF<br>(Position)"]
    D_EMP === FAC["FACULTY<br>(Rank)"]
    D_EMP === SA["STUDENT_ASSISTANT<br>(Shared Subclass: Multiple Inheritance)"]

    STUD --- D_STUD((d))
    D_STUD === GRAD["GRADUATE_STUDENT"]
    D_STUD === UGRAD["UNDERGRAD_STUDENT"]
    STUD --- SA

    SA --- D_SA((d))
    D_SA === RA["RESEARCH_ASSISTANT<br>(Project)"]
    D_SA === TA["TEACHING_ASSISTANT<br>(Course)"]
```

### 5.2 Comprehensive METU University Case Study (`PERSON`, `STUDENT`, `EMPLOYEE`, `ALUMNUS`)
The instructor grounds the specialization lattice in the real-world operational reality of **Middle East Technical University (METU)**:

1. **`PERSON` Superclass:** Has `SSN` (PK), `Name`, `Sex`, `Address`, `BirthDate`.
2. **Overlapping (`o`) Specialization:** A person can be an `EMPLOYEE`, an `ALUMNUS`, and a `STUDENT` simultaneously!
   * *Real METU scenario:* A student graduates with a BS and MS from METU $\to$ `ALUMNUS` with multiple degrees (`{Degrees(Year, Degree, Major)}`).
   * That same individual enrolls in a PhD program at METU $\to$ `STUDENT` (Graduate level).
   * At the same time, METU hires them as a research or teaching assistant $\to$ `EMPLOYEE` receiving a salary!
   * All three roles represent the **exact same human being** in the database.
3. **`STUDENT` Specialization:** Disjoint and total into `GRADUATE_STUDENT` and `UNDERGRADUATE_STUDENT`.
4. **`EMPLOYEE` Specialization:** Disjoint and total into `STAFF`, `FACULTY`, and `STUDENT_ASSISTANT`.

### 5.3 Shared Subclasses & Multiple Inheritance (`STUDENT_ASSISTANT`)
* `STUDENT_ASSISTANT` is a **shared subclass**:
  * It has two distinct superclasses: `STUDENT` and `EMPLOYEE`.
  * Because it has two parents, the structure is a **Lattice**, not a strict tree.
* **Inheritance Rules in a Lattice:**
  * Inherits `Percent_Time` directly.
  * Inherits `Salary` and employment relationships from `EMPLOYEE`.
  * Inherits `MajorDept` and academic history from `STUDENT`.
  * Inherits `SSN`, `Name`, `Address`, `BirthDate` from `PERSON`.
* **No Duplicate Attribute Inheritance:** Even though `Name` and `SSN` reach `STUDENT_ASSISTANT` through two distinct paths (`PERSON` $\to$ `EMPLOYEE` and `PERSON` $\to$ `STUDENT`), the attribute originates from the same common superclass (`PERSON`) and is therefore **included only once** in the shared subclass.

### 5.4 "IS-A" Relationship Semantics
* Specialization represents an **IS-A** relationship:
  * Every `STUDENT` *is a* `PERSON`.
  * Every `FACULTY` *is an* `EMPLOYEE`.
* **Core Semantic Rule:** An entity **cannot exist** in the database merely by being a member of a subclass; it **must also exist as a member of the superclass**. It represents the exact same real-world entity playing a specific role.

---

## 6. Modeling UNION Types Using Categories

### 6.1 Definition & Motivation for Categories
In standard specialization, all subclasses share a common root superclass. However, real-world business transactions often involve relationships that span **completely unrelated entity types**.

* **Category (UNION Type):** A subclass that represents a collection of objects that is a **subset of the UNION of distinct, heterogeneous entity types**.
* **Notation:** A circle containing the letter **`U`**.
* **Selective Inheritance:** An entity in a category inherits attributes **only from the specific superclass it belongs to**, not from all superclasses!

### 6.2 The Vehicle Sales & Ownership Case (`OWNER` and `REGISTERED_VEHICLE`)

```mermaid
flowchart LR
    subgraph Owners["Heterogeneous Superclasses"]
        P["PERSON<br>(SSN, DriverLicense)"]
        B["BANK<br>(Bname, Baddress)"]
        C["COMPANY<br>(Cname, Caddress)"]
    end

    P --- U_OWN((U))
    B --- U_OWN
    C --- U_OWN
    U_OWN --> OWNER["OWNER<br>(Category / Union Type)"]

    subgraph Vehicles["Vehicle Superclasses"]
        CAR["CAR<br>(Vehicle_id, Cstyle)"]
        TRUCK["TRUCK<br>(Vehicle_id, Tonnage)"]
    end

    CAR --- U_VEH((U))
    TRUCK --- U_VEH
    U_VEH --> RV["REGISTERED_VEHICLE<br>(Category / Union Type)<br>[License_Plate_No]"]

    OWNER ---|"(M:N) OWNS<br>[PurchaseDate, Lien]"| RV
```

* **The Problem:** In a vehicle registration authority, who owns a vehicle?
  * An individual person (`PERSON`).
  * A bank financing the loan (`BANK`).
  * A corporate fleet owner (`COMPANY`).
  * These three entity types have completely different attributes and keys (`SSN` vs. `Bname` vs. `Cname`). There is no sensible common superclass for a human, a financial institution, and a corporation.
* **The Solution:** Define `OWNER` as a **Category** representing the union:
  $$\text{OWNER} \subseteq (\text{PERSON} \cup \text{BANK} \cup \text{COMPANY})$$
* **State Change:** An entity in `PERSON`, `BANK`, or `COMPANY` becomes a member of `OWNER` when a transaction occurs (purchasing or financing a vehicle).
* Similarly, `REGISTERED_VEHICLE` is a union of `CAR` and `TRUCK`. Vehicles on a dealer's lot are not registered; once sold, they transition into `REGISTERED_VEHICLE` with a `License_Plate_No`.

### 6.3 Shared Subclass (Lattice/Intersection) vs. Category (Union)

The instructor emphasizes this critical exam distinction:

| Dimension | Shared Subclass (Lattice / Intersection) | Category (UNION Type) |
| :--- | :--- | :--- |
| **Example** | `ENGINEERING_MANAGER` or `STUDENT_ASSISTANT` | `OWNER` or `REGISTERED_VEHICLE` |
| **Root Superclass** | Has **one common superclass** at the top (`EMPLOYEE` or `PERSON`) | Superclasses are **distinct, unrelated entity types** (`PERSON`, `BANK`, `COMPANY`) |
| **Membership Rule** | Entity must exist in **ALL** superclasses simultaneously (**Intersection** $\cap$) | Entity exists in **ONE** of the superclasses (**Union** $\cup$) |
| **Attribute Inheritance** | Inherits attributes of **ALL** superclasses | **Selective inheritance**: Inherits only from the specific superclass it originates from |
| **Circle Symbol** | `d` or `o` with subset symbol $\subset$ | Circle with **`U`** |

### 6.4 Generalization vs. Category Comparison
* **Generalization (`VEHICLE` over `CAR` / `TRUCK`):** `VEHICLE` is the superclass. Every car and truck *is a* vehicle. They share the common superclass primary key `Vehicle_ID`.
* **Category (`REGISTERED_VEHICLE` over `CAR` / `TRUCK`):** `REGISTERED_VEHICLE` is the *subclass* (a subset of $\text{CAR} \cup \text{TRUCK}$). Only sold/registered vehicles belong to it; unregistered dealership inventory does not.

---

## 7. Practical Database Design Choices & Heuristics

The lecture concludes with vital guidelines for database architects:

1. **Do Not Overcomplicate with Trivial Subclasses:**
   * If a subclass has **very few specific attributes and no unique relationships**, do **not** create a separate subclass.
   * *Alternative:* Merge the subclass into the superclass and add a simple type attribute (e.g., instead of creating subclasses for `Secretary`, `Technician`, `Engineer`, simply add `Job_type` as an attribute on `EMPLOYEE`).
2. **Merge When Subclasses Lack Distinguishing Features:**
   * If all subclasses of a specialization have almost no unique attributes and participate in no special relationships, merge them all into the superclass with a type indicator attribute.
3. **Avoid UNION Types / Categories When Possible:**
   * While expressive, categories are notoriously difficult to map into clean, normalized relational schemas (they require complex nullable foreign keys or surrogate owner tables). Use them only when strictly mandated by business requirements.
4. **Miniworld Rule Primacy:**
   * Constraints ($d$ vs. $o$, total vs. partial) must never be guessed arbitrarily—they are governed strictly by the operational rules and legal policies of the enterprise being modeled.

---

## Full Verbatim Lecture Transcript

Below is the complete transcript of the lecture recording for Chapter 4:

<details open>
<summary><strong>Expand / Collapse Verbatim Lecture Transcript</strong></summary>

```text
Hello, today we are going to learn Enhanced Entity-Relationship models. Today we are going to learn subclasses of superclasses and inheritance, specialization and generalization concepts and constraints and characteristics of specialization hierarchies, and we are going to learn union, and we are going to talk about design choices and formal definitions.

Enhanced ER model is created to design more accurate database schemas. It reflects the data properties and constraints more precisely, so more complex requirements than traditional applications are achieved with it.

ER model includes all modern concepts of the ER model, so the same principles are still valid: like attributes, multivalued attributes, composite attributes, and so on. But in addition, EER includes subclasses and superclasses, specialization, generalization, category or union type, attribute and relationship inheritance as well.

So first of all, we are going to learn subtypes or subclasses: subgroupings of entities that are meaningful and represented explicitly because of their significance to the database application.

Think about the following: an employee can be an engineer, technician, or secretary. There are also classes or subtypes of the employee, so engineer is a special kind of employee. So it's actually type inheritance: subclass, and it inherits all attributes and relationships of the superclass. So engineer has all the attributes of the employee; even if employee has a specific relationship, it will be also valid for the engineer.

So let's actually look at this example: we have Employee, and as I said, she can be a secretary, technician, engineer, or a manager. So it has got actually two specializations, each branching like this: one, and this is the second one. So an employee can be either a secretary, technician, or engineer—so this actually points towards the specialization operation—and she can be either manager or not, so therefore I said there are two specializations going on.

Why we need specialization? It's because certain attributes may apply to some, but not all entities of the superclass. Some relationship types may be participated in only by members of the subclass.

So certain attributes may apply to some, but not all entities of the superclass: a subclass is defined in order to group the entities to which these attributes apply. The members of the subclass may still share the majority of their attributes with the other members of the superclass.

Think about the secretary subclass: it has this oval attribute which is called typing speed, whereas also it makes use of all the attributes attached to employee.

Some relationship types may be participated in only by entities that are members of the subclass. For example, if only hourly employees can belong to a trade union, we can represent that fact by creating the subclass Hourly_Employee of Employee, and relating the subclass to an entity type Trade_Union via the "belongs to" relationship type.

Such visualization: we may have several specializations defined on the same data type, in other words, superclass. In the previous case, as I mentioned, an employee can be secretary, engineer, or technician. Another specialization for employee could be like salaried employee or hourly employee, or it could be also being a manager or not.

So this is the final version: let's actually study all the concepts we learned on this diagram. So we have Employee, and notice that all the ER concepts we have learned so far are valid: Name here is the composite attribute, we have the primary key Social Security Number, we have Birthday and Address.

So we have three different specializations:
- The first one is type of the job.
- The second one is to be a manager or not.
- And the third one: either being a salaried employee or hourly employee.

So an employee can be a secretary, technician, or engineer. Notice that engineer type attribute is only valid for engineer; technician grade is only valid for technician. However, although I didn't show Name, Social Security Number, Birthday attached to technician here, this states that technician also inherits all the attributes attached to the employee! Likewise manager as well, or salaried employee, or hourly employee: they all inherit and make use of the attributes attached to the employee.

And look at the difference: we have the subclass. Look: this is my superclass, and this is another subclass, and manager is also a subclass, engineer and so forth. So this subclass has a specific relationship attached to it: belonging to a trade union! Look: not all the employees belong to the trade union; only those hourly employees belong to the trade union. Or just try to read this one: a manager manages a project, but not all the employees manage a project; only those who are managers can manage a project.

So specialization is the process of defining a set of subclasses of an entity type, defined on the basis of some distinguishing characteristics of the entities in the superclass. It can divide specific attributes and specific relationship types.

Let's study this one: you may actually remember it from the ER diagram concepts that we have studied. Look: an employee E1, she is a secretary; E2 is an engineer. Look: I'm actually using the same notation: E1 here and E1 here. It means that they are actually the same entities, and so they are actually sharing the same attributes. Here E3, she's a technician; and E7, he is an engineer. The same entity E1 exists both in secretary type and employee type.

Generalization is the process of defining a generalized entity type from the given entity types, so it's the reverse process of abstraction. So we just generalize it into a single superclass.

Think about the following: you just sketch your ideas, and you drew the following two entities, okay? So you actually noted that we have a Car in our scenario, and we have also Truck. And you noticed that it should have some vehicle ID, license plate number, price, number of passengers, max speed for the car; and similarly license plate number, vehicle ID, and price are also valid for the truck.

So you may think that you can actually generalize them into a Vehicle superclass. So you actually detach one, two, three—these are attributes—and you can actually attach them to the Vehicle, but leave the specific attributes to those entities over there: like number of axles and tonnage will remain for truck. So at the end, the initial designs like car and truck can be transformed into option (b), okay: a vehicle can be either a car or a truck.

Right now, we will talk about constraints and characteristics of specialization and generalization hierarchies. So we will actually see the constraints that apply to a single specialization or a single generalization, and we're going to see the differences between specialization/generalization lattices and hierarchies.

So here you can see that we have Employee, and there are three specializations: the first one is here, and this is the second one, and this is the third one, okay? So a set of subclasses forms a specialization, and there may be several or one subclass; here we have three different specializations.

So this specialization can be actually implemented based on predicate-defined subclasses. In some specializations, we can determine exactly the entities that will become members of each subclass by placing a condition on the value of some attribute of the superclass, and such subclasses are called predicate-defined subclasses.

For example, in the employee entity type, we have Job_type. So this is my predicate, that we can specify the condition of the membership in the separate subclass by the condition Job_type = 'Secretary', which we will call the defining predicate of the subclass. So this condition is a constraint specifying that exactly those entities of the employee entity type whose attribute value for Job_type is 'Secretary' belong to the subclass.

So let's study on this one: look, Job_type is my predicate, and predicate can take the values of being a secretary. So if she's a secretary, she will belong to the secretary subclass. If predicate Job_type is equal to technician, she will belong to technician subclass. If predicate Job_type is equal to engineer, she will belong to engineer subclass.

Attribute-defined specialization: if all subclasses in one specialization have their membership condition on the same attribute of the superclass, the specialization itself is called attribute-defined specialization. So the attribute is called the defining attribute of the specialization.

So this is actually the same: we have this predicate, so the Job_type attribute—only the value will differ, and based on the value, it will belong into one of the subclasses.

User-defined: the following, that we do not have a condition for determining membership in a class: the subclass is called user-defined. For example, you may ask users to enter specific values, and these values may trigger belonging to a specific subclass. So therefore you can actually write it down in a user-defined way on the diagram, but it may indicate that these inputs will be provided by the user.

Another thing that I'm going to talk about is the disjointness or overlapping. You may notice that when we actually create this specialization, we actually have like 'd' or 'o' letters which are specified within the circles.

The inner circle 'd' stands for disjoint: it means that it specifies that the subclasses of the specialization must be disjoint. So it means an entity can be a member of at most one of the subclasses of the specialization.

'o' in the circle stands for overlapping: so the same real-world entity may be a member of more than one subclass of the specialization.

Think about this example in a manufacturing process: we have Part, and it comprises Part_no as a key, and we have also Description as well. So Part can be a manufactured part, but also at the same time it can be a purchased part. So Part is Part_no and Description: don't forget that Part_no and Description are also the attributes of both manufactured part and the purchased part.

So this is overlapping, okay? A part can be manufactured part only, or a part can be only purchased part, but also it can be both, it means! So it may actually belong to these two subclasses as well.

Think about the following: maybe you first of all purchase a part from your supplier, okay? And it actually included part number, description, supplier name, and list price. And then you actually did some processes on this purchased part, okay, and you integrated something on it: maybe you colored it, and so forth, and then it actually became a manufactured part! So you modified it, you manufactured it based on it. So the same part number will be still valid, but also it will include manufacture date, batch no, and drawing no. So the same part number, if actually it belongs to both manufactured and purchased part, it actually indicates that all these attributes attached to all these entities will be present for that particular part number.

You will also notice there is a completeness constraint, so it could be total or partial. As you may remember in the ER diagram, it can actually indicate total participation or partial participation. For example, if every employee must be either an hourly employee or salaried employee, then this specialization is total.

So I would like to get your attention here: "must be". So it means that it should belong to either hourly or salaried employee. So therefore we have to use double lines to indicate that this is total participation.

If some employee entities do not belong to any of the subclasses—maybe there are some cleaners, okay, they are not actually belonging to secretary, engineer, or technician—so therefore we actually use a single line, so it means it's a partial participation.

Disjointness and completeness constraints are independent.

Every subclass participates as a subclass in only one class/subclass relationship, so every subclass has one parent, and results in a tree structure, a strict hierarchy. But subclasses can be a subclass in more than one class/subclass relationship: so it means that there could be one subclass with two parents! I'm going to show you an example.

This is actually the whole diagram: I'm going to show all the previous concepts and as well as the things that we are learning currently. So here we have an entity: Person. Person has Social Security Number as the key, Name, Sex, Address, and Birthday.

So a person can be an employee, alumnus, or student. Think about our university: there are students who graduate from Middle East Technical University; they actually completed their degrees, maybe they also finished their master's degrees as well, and they became PhD students with us. So it means that they also became alumni, although they are currently students in our university as graduate-level students!

So it means that they may have more than one degree, so it is multivalued attribute, and Degree is also a composite attribute which comprises year, degree, and major. For example, one degree would be showing the previous BSc degree, and one degree would be showing the master-level degree.

Overlapping, as I said: it could mean that the same person can be both employee, alumnus, and student at the same time. Maybe a PhD student is currently a graduate-level student, but there are also cases where the very same person graduated from our university and also became an employee as well in our university as well. For example, there are still people who graduated from our university and also they are pursuing their studies as well.

So these are subclasses: Employee has a salary, but also it means that Employee inherits all the attributes attached to the Person. So Employee has also Social Security Number, Name, Address, and so forth.

Here, let's read the following: Employee can be either staff, faculty, or student assistant. Look: this is disjoint, and this is total participation! It means that every instance in the Employee must belong to one of them; it cannot belong to staff and faculty at the same time, therefore it is called disjoint. Or Employee cannot belong to faculty and student assistant at the same time; it's not possible, because we use disjoint here.

And again, here we have Position attached to Staff and Rank attached to Faculty, but it means that: look, Staff includes all the attributes attached to Employee (so it means Salary) and also it includes all the attributes in the Person as well, because it has them.

So here, look: Student has two specializations: the first one is being a student assistant, and the second specialization is being a graduate-level or undergraduate-level student. So here, the first one is partial: it means that not all the students can belong to student assistant subclass. But in the second one, it is total participation: so it means that they must belong to one of them, and because this is disjoint, it means that they should actually belong to only one of them. It's not possible that a student may belong to both of the graduate-level and undergraduate-level student subclasses.

So if I read it: undergraduate-level student includes Class attribute, but also Major Department coming from Student, and also Social Security Number and other attributes attached to Person class as well. So this is the parent class, and this is also another parent class.

And for the other one: student assistant. Look: this is also total participation again! It means that the student assistants may be either research assistant or teaching assistant, and every student assistant must be assigned to one of these subclasses, because this is total participation.

The last issue that we have studied is the lattice one: look, this is not a tree structure, because Student Assistant inherits from two parents! It has two parents: one of them is Student superclass parent, and the second one is Employee parent, okay? So therefore these lines, the way we actually draw it, actually creates a lattice structure, not a tree structure, because it is possible that a subclass may have more than two parents.

Student Assistant case is a good example for multiple inheritance, because you have seen that it's a subclass which actually has more than one parent, so more than one superclass. So all the attributes that are coming from the parents are inherited in the subclass. But all the rest of the things that you have seen in the previous figure except the student assistant are a good example for a single inheritance: they have only one parent; they actually inherit all the attributes from their directly connected parent.

There are also alternative ways of showing generalization or specialization; you will actually encounter it in different books as well: "IS-A" means that person is an employee, or every employee is a person; alumnus is a person; or a student is a person.

An entity that is a member of a subclass represents the same real-world entity as some member of the superclass. The subclass member is the same entity in a distinct, specific role. An entity cannot exist in the database merely by being a member of a subclass; it must also be a member of the superclass! A member of the superclass can be optionally included as a member of any number of subclasses.

The last thing that I would like to mention is the union type. It is sometimes necessary to represent a single superclass/subclass relationship with more than one superclass, where the superclasses represent a collection of objects that is the subset of the union of distinct entity types.

So subclass represents a collection of objects that is a subset of the union of distinct entity types. So here as well, category can be total or partial.

Let's actually study union based on an example: here you can see this is a company which sells automobiles, and also these can be actually sold to persons, banks, or companies.

If you remember, we have talked about superclasses and subclasses: the car and truck also belong to a Vehicle superclass. However, here the union actually works in a different way: so when something happens, it means that, for example, you visit the company and you actually liked a specific car and you actually decided to buy it. Once you buy it, it will become a registered vehicle!

So in the union type, what I would like to get your attention on is the following: when something's state has changed, they will become another new entity, in this case Registered Vehicle! Not all the cars and the trucks that you see in the company are sold; they are actually trying to be sold. Once you actually purchase them, they will become a registered vehicle. So the flow actually runs through that one, so therefore you are going to see these drawings as pointing towards that one, because something happens and the car and truck's state has been changed, and they will actually become a registered vehicle.

Likewise in here: maybe you have your previous customers, right? And they could be just a person, bank, or company. Or maybe there were some interested companies or persons in your products; even though you didn't sell anything to them previously, you registered them in your database, and they actually decided to become an owner of a specific vehicle. So when they actually purchase some item, look: they will become an Owner, okay?

So don't forget the fact that an Owner is not like a superclass of subclasses: it doesn't mean that owner will actually belong to person and bank at the same time, okay? It will actually mean that a person or a bank or a company will become an owner when something or some state has been changed.

So later on when we read this one: an owner may own more than one registered vehicle; a registered vehicle may be owned by more than one owner. So an owner can be a bank, and an owner can be a company, but this specialization will be implemented twice: a bank and company separately, okay? So again, notice that we have specific attributes attached to the relationship as well.

Although in the previous case I tried to clarify it in this example, if you notice it: Engineering Manager only has one superclass at the top, and it is Employee. Union does not have this property, okay? Union does not actually automatically inherit everything from all the attached classes, okay, because it has a different meaning! An engineering manager entity must exist in Engineer, Manager, and Salaried Employee; it must exist in all three entity types. However, in union, a Registered Vehicle entity must exist either in Car or Truck, but not both!

Any difference in the left-hand side: we have actually seen the generalization option, right? Car and Truck: we can generalize them into Vehicle, and all the common attributes are attached to the Vehicle. And again, look: again I'm repeating: we have total participation here, and this is disjoint! So it means that all the vehicles must be either car or truck, okay, and they may only belong to only one of them. For example, a vehicle cannot be car and truck at the same time, because this is not overlapping, this is disjointness, and this is total participation. So it is not possible to see a vehicle in my database that does not belong to either car or truck, like motorcycle; it's not possible to see.

So if I compare it with the right-hand side, again, look: I used union. So it means that something happens, their state has been changed, so they will actually become a registered vehicle, and registered vehicle will have license plate number. And at the same time, again, ownership will actually be achieved when something happens: so a person, bank, or company will become an owner. It's not possible to see an owner at the same time being a person and a bank, although you can see that there are M:N; this is different, okay? So I'm trying to clarify it from this one, okay: this is not like an overlapping; it's not possible, okay?

There is an ownership from person, and in another instance in the participation it may belong to companies. So it is possible that a registered vehicle may belong to two persons or two companies at the same time, but this is actually shown with different entries, tuples, in my table.

Many specializations and subclasses can be defined to make the conceptual model accurate. If a subclass has very few specific attributes and no specific relationships, it can be merged into the superclass! So these are important choices: you may actually attempt to overcomplicate things; you may tend to create lots of subclasses and so forth. But if there are only one or none of the attributes attached to the subclass, there is no need to create them! You can actually simplify it and put everything in the superclass, and maybe these subclasses can be actually defined as an attribute. For example, job type: instead of creating subclasses, you can actually create job type as an attribute attached to the employee, if in your case study you don't have any attributes, for example, or just one attached to the subclasses.

If all the subclasses of a specialization or generalization have very few specific attributes and no specific relationships, again they can be merged into the superclass. So again think about the employee case: we have different job types, and assume that no relationships are attached to any of those subclasses, and again there are no or just one attribute attached to the subclasses: then we can actually merge them, and create an Employee, and create only job type attribute specific to Employee, rather than creating the job types as subclasses.

Union types and categories should generally be avoided. Of course, if your requirements necessitate it, you can actually make use of it, but they are actually a bit hard to transform into relational database design at the end.

And choices of disjoint/overlapping and total/partial constraints on specialization/generalization are driven by rules and the universe being modeled.

So we have studied Enhanced ER models, we have seen all the different specific things to the ER model, and also we have concluded with design issues as well.
```

</details>
