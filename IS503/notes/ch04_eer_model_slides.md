# Chapter 4 — Introduction to the Enhanced Entity-Relationship (EER) Model

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch04 EER Modelling.pdf](../slides/Ch04%20EER%20Modelling.pdf) (38 slides, based on Elmasri & Navathe)  
> **Lecture Video Transcript:** [ch04_lecture_transcript.md](ch04_lecture_transcript.md)  
> **Prerequisite:** [Chapter 3 — ER Model](ch03_part1_er_model_slides.md)

> [!NOTE]
> The deck is titled "Chapter 4", but in the course syllabus (Ch01, Slide 3) ER **and** EER are both listed under Chapter 3, and Chapter 4 is the Relational Data Model.

---

## Table of Contents
1. [Outline](#outline)
2. [The Enhanced ER (EER) Model](#the-enhanced-er-eer-model)
3. [Subclasses, Superclasses, and Inheritance](#subclasses-superclasses-and-inheritance)
4. [Why Specialization?](#why-specialization)
5. [Specialization and Generalization](#specialization-and-generalization)
6. [Constraints on Specialization and Generalization](#constraints-on-specialization-and-generalization)
7. [Hierarchies, Lattices, and Multiple Inheritance](#hierarchies-lattices-and-multiple-inheritance)
8. [Modeling UNION Types Using Categories](#modeling-union-types-using-categories)
9. [Design Choices](#design-choices)
10. [Summary](#summary)

---

## Outline
*(Slide 2)*

* Subclasses, Superclasses, and Inheritance
* Specialization and Generalization
* Constraints and Characteristics of Specialization and Generalization Hierarchies
* Modeling of UNION Types Using Categories
* Design Choices, and Formal Definitions

---

## The Enhanced ER (EER) Model
*(Slides 3–4)*

* Created to design **more accurate** database schemas:
  * Reflect data properties and constraints more precisely.
  * Handle more complex requirements than traditional applications.
* The EER model includes **all** modeling concepts of the ER model, **plus**:
  * Subclasses and superclasses
  * Specialization and generalization
  * Category or union type
  * Attribute and relationship inheritance
* **EER diagrams** — the diagrammatic technique for displaying these concepts in an EER schema.

---

## Subclasses, Superclasses, and Inheritance
*(Slides 5–6)*

* **Subtype / subclass** of an entity type: a subgrouping of entities that is meaningful and represented explicitly because of its significance to the database application.
  * E.g., Engineer, Technician, Secretary are all Employees. *Engineer is a special kind of Employee.*
* **Type inheritance:** a subclass entity **inherits all attributes and relationships** of the superclass.
  * E.g., Engineer has all the attributes of Employee.
* Terms for the relationship between a superclass and any one of its subclasses:
  * Superclass/subclass
  * Supertype/subtype
  * Class/subclass relationship
* **Notation:** the **subset symbol (⊂)** on each line connecting a subclass to the circle indicates the direction of the superclass/subclass relationship.

![Subset symbol notation (Slide 6)](../slides/figures/ch04_p06.jpg)

---

## Why Specialization?
*(Slides 7–9)*

1. **Certain attributes may apply to some but not all entities of the superclass.**
   * A subclass is defined to group the entities to which these attributes apply. Members of the subclass may still share the majority of their attributes with the other members of the superclass.
   * E.g., SECRETARY has the specific attribute `Typing_speed`; ENGINEER has `Eng_type`; both share the other attributes inherited from EMPLOYEE.
2. **Some relationship types may be participated in only by members of the subclass.**
   * E.g., if only HOURLY_EMPLOYEEs can belong to a trade union, create the subclass HOURLY_EMPLOYEE of EMPLOYEE and relate it to TRADE_UNION via the `BELONGS_TO` relationship type.

---

## Specialization and Generalization
*(Slides 10–15)*

### Specialization
* **Process of defining a set of subclasses** of an entity type.
* Defined on the basis of some **distinguishing characteristic** of the entities in the superclass.
* A subclass can define **specific attributes** and **specific relationship types**.
* Several specializations may be defined on the **same** superclass:
  * `{SECRETARY, ENGINEER, TECHNICIAN}` — based on **job type**.
  * `{SALARIED_EMPLOYEE, HOURLY_EMPLOYEE}` — based on **method of pay**.
  * Entities may belong to subclasses in **each** of the specializations.

### Example: Figure 8.1 (Slide 11) — three specializations of EMPLOYEE
| Specialization | Constraint | Subclass-specific attributes / relationships |
| :--- | :--- | :--- |
| {SECRETARY, TECHNICIAN, ENGINEER} | disjoint (d), partial | `Typing_speed`, `Tgrade`, `Eng_type` |
| {MANAGER} | single subclass | `MANAGES` → PROJECT |
| {HOURLY_EMPLOYEE, SALARIED_EMPLOYEE} | disjoint (d), **total** (double line) | `Pay_scale` + `BELONGS_TO` → TRADE_UNION; `Salary` |

EMPLOYEE attributes: `Name(Fname, Minit, Lname)`, <u>`Ssn`</u>, `Birth_date`, `Address`.

![Figure 8.1 — EER notation for subclasses and specialization (Slide 11)](../slides/figures/ch04_p11.jpg)

* A member of a subclass is the **same real-world entity** as a member of the superclass — e.g., entity *e1* exists both in the SECRETARY type and in the EMPLOYEE type (Slide 13).

![Instances of a specialization (Slide 13)](../slides/figures/ch04_p13.jpg)

### Generalization
* **Process of defining a generalized entity type from given entity types** — the reverse process of abstraction.
* Generalize into a single **superclass**; the original entity types become special subclasses.
* **Example (Figure 7.21, Slide 15):**
  * (a) Two entity types: `CAR(Vehicle_id, License_plate_no, Price, Max_speed, No_of_passengers)` and `TRUCK(Vehicle_id, License_plate_no, Price, No_of_axles, Tonnage)`.
  * (b) Their common attributes are generalized into the superclass `VEHICLE(Vehicle_id, Price, License_plate_no)`; CAR keeps `Max_speed`, `No_of_passengers`; TRUCK keeps `No_of_axles`, `Tonnage`. The generalization is **disjoint** and **total**.

![Figure 7.21 — Generalization of CAR and TRUCK into VEHICLE (Slide 15)](../slides/figures/ch04_p15.jpg)

---

## Constraints on Specialization and Generalization
*(Slides 16–25)*

| # | Constraint | Options | Notation |
| :---: | :--- | :--- | :--- |
| 1 | **Number of subclasses** | One or several subclasses in a specialization | — |
| 2 | **Determining membership** | Predicate-defined · Attribute-defined · User-defined | Predicate next to the subclass line; defining attribute next to the superclass arc |
| 3 | **Disjointness** | **Disjoint (d)** or **Overlapping (o)** — *overlapping is the default* | `d` or `o` in the circle |
| 4 | **Completeness (totalness)** | **Total** or **Partial** — *partial is the default* | Double line (total) / single line (partial) from superclass to circle |

### Constraint 1 — Number of subclasses (Slide 17)
* A set of subclasses forms a specialization; there may be one or several.
* E.g., in Figure 8.1: the 1st specialization has 3 subclasses, the 2nd has 1, the 3rd has 2.

### Constraint 2 — Determining the entity subtype (Slides 18–22)
* **Predicate-defined (condition-defined) subclasses**
  * Membership is determined exactly by a condition on the value of some superclass attribute.
  * E.g., if EMPLOYEE has `Job_type`, membership in SECRETARY is specified by `(Job_type = 'Secretary')` — the **defining predicate**.
  * This is a constraint: exactly those EMPLOYEE entities whose `Job_type` is 'Secretary' belong to the subclass.
  * **Notation:** write the predicate condition next to the line connecting the subclass to the specialization circle.
* **Attribute-defined specialization**
  * If **all** subclasses have their membership condition on the **same** superclass attribute, the specialization itself is attribute-defined; that attribute is the **defining attribute**.
  * All entities with the same value for the attribute belong to the same subclass.
  * **Notation:** place the defining attribute name next to the arc from the circle to the superclass.
  * E.g., EMPLOYEE —`Job_type`— (d) → SECRETARY ('Secretary'), TECHNICIAN ('Technician'), ENGINEER ('Engineer').
* **User-defined**
  * No condition determines membership; database users decide when they add an entity to the subclass. Membership is specified individually per entity, not evaluated automatically.

<details>
<summary>Slide figures: predicate-defined and attribute-defined specialization</summary>

![Predicate-defined subclass notation (Slide 19)](../slides/figures/ch04_p19.jpg)
![Attribute-defined specialization on Job_type (Slide 21)](../slides/figures/ch04_p21.jpg)

</details>

### Constraint 3 — Disjointness (Slides 23–24)
* **Disjoint (`d`):** an entity can be a member of **at most one** of the subclasses of the specialization.
* **Overlapping (`o`) — default:** the same real-world entity may be a member of **more than one** subclass.
* **Example (Slide 24):** `PART(Part_no, Description)` with an **overlapping**, **total** specialization into `MANUFACTURED_PART(Manufacture_date, Batch_no, Drawing_no)` and `PURCHASED_PART(Supplier_name, List_price)` — a part can be both manufactured and purchased.

![Overlapping specialization of PART (Slide 24)](../slides/figures/ch04_p24.jpg)

### Constraint 4 — Completeness / totalness (Slide 25)
* **Total:** every entity in the superclass must be a member of **at least one** subclass.
  * E.g., if every EMPLOYEE must be either HOURLY_EMPLOYEE or SALARIED_EMPLOYEE → total. Shown by a **double line** from superclass to circle.
* **Partial (default):** some superclass entities may belong to no subclass.
  * E.g., some EMPLOYEEs are not SECRETARY, ENGINEER, or TECHNICIAN → partial.
* **Disjointness and completeness are independent** — giving four combinations: disjoint/total, disjoint/partial, overlapping/total, overlapping/partial.

---

## Hierarchies, Lattices, and Multiple Inheritance
*(Slides 26–30)*

| | Specialization **hierarchy** | Specialization **lattice** |
| :--- | :--- | :--- |
| **Rule** | Every subclass participates as a subclass in only **one** class/subclass relationship (every subclass has one parent). | A subclass can be a subclass in **more than one** class/subclass relationship (e.g., a subclass with 2 parents). |
| **Shape** | Tree / strict hierarchy | Lattice |

### Example: UNIVERSITY lattice (Figure 8.7, Slide 27)
* `PERSON(Name, Ssn, Sex, Address, Birth_date)` → **overlapping** specialization into EMPLOYEE (`Salary`), ALUMNUS (`{Degrees(Year, Degree, Major)}`), STUDENT (`Major_dept`).
* EMPLOYEE → disjoint, total: STAFF (`Position`), FACULTY (`Rank`), STUDENT_ASSISTANT (`Percent_time`).
* STUDENT → disjoint, total: GRADUATE_STUDENT (`Degree_program`), UNDERGRADUATE_STUDENT (`Class`).
* **STUDENT_ASSISTANT is a subclass of both EMPLOYEE and STUDENT** → a **shared subclass** (multiple inheritance).
* STUDENT_ASSISTANT → disjoint, total: RESEARCH_ASSISTANT (`Project`), TEACHING_ASSISTANT (`Course`).

![Figure 8.7 — Specialization lattice with multiple inheritance (Slide 27)](../slides/figures/ch04_p27.jpg)

### Multiple vs. single inheritance (Slide 28)
* **Multiple inheritance:** a subclass with more than one superclass.
  * If an attribute (or relationship) originating in the **same** superclass is inherited more than once via different paths in the lattice, it is included **only once** in the shared subclass.
  * E.g., `Name` is inherited **once** in STUDENT_ASSISTANT (even though it reaches it via both EMPLOYEE and STUDENT from PERSON).
* **Single inheritance:** some models and languages are limited to single inheritance.

### "IS-A" semantics (Slides 29–30)
* Generalization/specialization = **IS-A** relationships: Person ← is_a — Employee, Alumnus, Student. *Every employee "is a" person.*
* An entity that is a member of a subclass represents the **same real-world entity** as some member of the superclass — the same entity in a distinct, specific **role**.
* An entity **cannot exist** in the database merely by being a member of a subclass; it **must also be a member of the superclass**.
* A member of the superclass can optionally be included as a member of **any number** of its subclasses.

---

## Modeling UNION Types Using Categories
*(Slides 31–34)*

* Sometimes a single superclass/subclass relationship needs **more than one superclass**, where the superclasses represent **different** entity types.
* **Union type / category:** a subclass (**category**) that represents a collection of objects that is a **subset of the UNION** of distinct entity types.
* **Attribute inheritance is selective:** unlike a lattice, the category does **not** inherit all attributes of its superclasses — it inherits from parent 1 **or** parent 2.
* A category can be **total or partial**.
* Some modeling methodologies do not have union types.
* **Notation:** a circle containing **`U`**.

### Example: Figure 7.26 (Slide 32) — two categories
* **OWNER** = subset of `PERSON ∪ BANK ∪ COMPANY`
  * PERSON(<u>Ssn</u>, Driver_license_no, Name, Address), BANK(<u>Bname</u>, Baddress), COMPANY(<u>Cname</u>, Caddress).
* **REGISTERED_VEHICLE**(<u>License_plate_no</u>) = subset of `CAR ∪ TRUCK`
  * CAR(<u>Vehicle_id</u>, Cstyle, Cmake, Cmodel, Cyear), TRUCK(<u>Vehicle_id</u>, Tmake, Tmodel, Tonnage, Tyear).
* OWNER **M:N** `OWNS` REGISTERED_VEHICLE, with relationship attributes `Purchase_date`, `Lien_or_regular`.

![Figure 7.26 — Categories OWNER and REGISTERED_VEHICLE (Slide 32)](../slides/figures/ch04_p32.jpg)

### Shared subclass (lattice) vs. Category (union) — Slide 33
Compare with **ENGINEERING_MANAGER** in Figure 7.24, a shared subclass of ENGINEER, MANAGER, and SALARIED_EMPLOYEE:

| | Shared subclass (e.g., ENGINEERING_MANAGER) | Category (e.g., REGISTERED_VEHICLE) |
| :--- | :--- | :--- |
| **Top superclass** | Has **one** superclass at the top: EMPLOYEE | Superclasses are **distinct** entity types; no single common top |
| **Membership** | Entity must exist in **all** of its superclasses (ENGINEER **and** MANAGER **and** SALARIED_EMPLOYEE) — *intersection* | Entity must exist in **one** of its superclasses (CAR **or** TRUCK, not both) — *union* |
| **Inheritance** | Inherits attributes of **all** superclasses | Inherits only from the superclass it belongs to |

![Figure 7.24 — Shared subclass ENGINEERING_MANAGER (Slide 33)](../slides/figures/ch04_p33.jpg)

### "Any difference?" (Slide 34)
The slide places **Figure 7.21** (VEHICLE generalized into disjoint CAR / TRUCK) next to **Figure 7.26** (REGISTERED_VEHICLE as a union of CAR and TRUCK) for comparison.
* In the **generalization**, VEHICLE is the superclass; every CAR and TRUCK *is a* VEHICLE, and they share VEHICLE's key `Vehicle_id`.
* In the **category**, REGISTERED_VEHICLE is the *subclass* — a subset of CAR ∪ TRUCK. CAR and TRUCK are independent entity types (each with its own `Vehicle_id`), and only *some* cars/trucks need be registered.

![Generalization vs. category comparison (Slide 34)](../slides/figures/ch04_p34.jpg)

---

## Design Choices
*(Slides 35–37)*

* Many specializations and subclasses can be defined to make the conceptual model accurate.
* If a subclass has **few specific attributes and no specific relationships** → it can be **merged into the superclass**.
* If **all** subclasses of a specialization/generalization have few specific attributes and no specific relationships → merge them into the superclass and replace them with one or more **type attributes** that specify the subclass(es) each entity belongs to.
* **Union types and categories should generally be avoided.**
* The choice of disjoint/overlapping and total/partial constraints is **driven by the rules of the mini-world** being modeled.

---

## Summary
*(Slide 38)*

* **Enhanced ER (EER) model** — extensions to the ER model that improve its representational capabilities:
  * Subclass and its superclass
  * Category or union type

### EER notation quick reference
| Symbol | Meaning |
| :--- | :--- |
| Circle with `d` | Disjoint specialization |
| Circle with `o` | Overlapping specialization |
| Circle with `U` | Union type / category |
| ⊂ on subclass line | Direction of superclass → subclass |
| Double line superclass → circle | Total specialization |
| Single line superclass → circle | Partial specialization |
| Attribute name on superclass arc | Attribute-defined specialization (defining attribute) |
| Condition on subclass line | Predicate-defined subclass |
