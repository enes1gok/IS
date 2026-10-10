# Chapter 3 (Part 2) — Lecture Video Transcript & Study Notes

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Topic:** ER Constraints, Structural (min, max) Notation, Higher-Degree Relationships, Crow's Foot & Design Issues  
> **Associated Slides:** [Ch03-part2.pdf](../slides/Ch03-part2.pdf) (21 slides)  
> **Slide-by-Slide Notes:** [ch03_part2_er_constraints_slides.md](ch03_part2_er_constraints_slides.md)  
> **Previous Part (ER Core Concepts & Weak Entities):** [ch03_part1_lecture_transcript.md](ch03_part1_lecture_transcript.md)  

---

## Table of Contents
1. [Lecture Overview & Context](#lecture-overview--context)
2. [1. Constraints on Relationships](#1-constraints-on-relationships)
   - [1.1 Cardinality Ratio (Maximum Participation: 1:1, 1:N, M:N)](#11-cardinality-ratio-maximum-participation-11-1n-mn)
   - [1.2 Participation Constraints / Existence Dependency (Minimum Participation: Total vs. Partial)](#12-participation-constraints--existence-dependency-minimum-participation-total-vs-partial)
   - [1.3 Step-by-Step Modeling Example: Student and Course Enrollment](#13-step-by-step-modeling-example-student-and-course-enrollment)
3. [2. The (min, max) Structural Constraint Notation](#2-the-min-max-structural-constraint-notation)
   - [2.1 Reading Convention: The "Look-Away" Rule](#21-reading-convention-the-look-away-rule)
   - [2.2 Department & Employee Management Walkthrough](#22-department--employee-management-walkthrough)
   - [2.3 Recursive Relationships in (min, max) (Supervision)](#23-recursive-relationships-in-min-max-supervision)
   - [2.4 Weak Entities in (min, max) (Total Mandatory Participation)](#24-weak-entities-in-min-max-total-mandatory-participation)
   - [2.5 Exam & Real-World Modeling Tip: Handling Underspecified Cardinalities](#25-exam--real-world-modeling-tip-handling-underspecified-cardinalities)
4. [3. Alternative Diagrammatic Notations (Arrow & Thick Line Types)](#3-alternative-diagrammatic-notations-arrow--thick-line-types)
5. [4. Relationships of Higher Degree ($n$-ary)](#4-relationships-of-higher-degree-n-ary)
   - [4.1 Fundamental Theorem: $n$-ary $\neq n$ Binary Relationships](#41-fundamental-theorem-n-ary-neq-n-binary-relationships)
   - [4.2 Case Study: The SUPPLY Database (Ternary vs. Three Binaries)](#42-case-study-the-supply-database-ternary-vs-three-binaries)
   - [4.3 Option C: Weak Entity Representation of Higher-Degree Relationships](#43-option-c-weak-entity-representation-of-higher-degree-relationships)
   - [4.4 Redundancy in Relationships (Course Offerings & Semesters)](#44-redundancy-in-relationships-course-offerings--semesters)
6. [5. Crow's Foot Notation](#5-crows-foot-notation)
   - [5.1 Visual Symbols: Minimums and Maximums](#51-visual-symbols-minimums-and-maximums)
   - [5.2 Reading Opposite Ends](#52-reading-opposite-ends)
   - [5.3 COMPANY Schema Mapped to Crow's Foot](#53-company-schema-mapped-to-crows-foot)
7. [6. Connectivity vs. Cardinality](#6-connectivity-vs-cardinality)
8. [7. Critical Database Design Issues](#7-critical-database-design-issues)
   - [7.1 Design Issue 1: Entity Set vs. Attribute (The Automobile Example)](#71-design-issue-1-entity-set-vs-attribute-the-automobile-example)
   - [7.2 Design Issue 2: Entity vs. Relationship (The Author / Connective Rule)](#72-design-issue-2-entity-vs-relationship-the-author--connective-rule)
9. [Full Verbatim Lecture Transcript](#full-verbatim-lecture-transcript)

---

## Lecture Overview & Context

In this second installment of Chapter 3, Prof. Dr. Tuğba Taşkaya Temizel moves from basic ER modeling primitives to advanced **structural constraints, alternative notations, and critical design trade-offs**:
* How to formally specify **maximum participation** (cardinality ratios: $1:1, 1:N, M:N$) and **minimum participation** (existence dependencies: total vs. partial).
* The **$(\min, \max)$ notation** and how it provides greater precision than traditional Chen ratios.
* The formal distinction between **Connectivity** (qualitative ratio) and **Cardinality** (exact quantitative occurrence bounds).
* Why **ternary relationships cannot be decomposed into three binary relationships** without loss of semantic precision (the supply chain part-failure case study).
* How to read and draw **Crow's Foot notation**, the standard across commercial tools (MySQL Workbench, Oracle, ERwin).
* Practical design heuristics: deciding between **Entity Set vs. Attribute** and **Entity vs. Relationship**.

---

## 1. Constraints on Relationships

Relationship constraints are structural rules derived from the business rules of the miniworld. They consist of two orthogonal dimensions:

```mermaid
flowchart TD
    RC["Relationship Structural Constraints"]
    RC --> CR["Cardinality Ratio (Maximum Participation)<br>How many instances can an entity connect to at most?"]
    RC --> PC["Participation Constraint (Minimum Participation)<br>Must an entity participate, or is it optional?"]
    
    CR --> C11["1:1 (One-to-One)"]
    CR --> C1N["1:N / N:1 (One-to-Many / Many-to-One)"]
    CR --> CMN["M:N (Many-to-Many)<br>*Note: Use distinct letters (M:N), not M:M*"]
    
    PC --> PARTIAL["Partial Participation (min = 0)<br>Optional — Single Line"]
    PC --> TOTAL["Total Participation (min ≥ 1)<br>Mandatory / Existence-Dependent — Double Line"]
```

### 1.1 Cardinality Ratio (Maximum Participation: 1:1, 1:N, M:N)
* **$1:1$ (One-to-One):** An entity of type $E_1$ can be associated with at most one entity of type $E_2$, and vice versa.  
  * *Example:* An employee can manage at most $1$ department; a department has at most $1$ manager.
* **$1:N$ / $N:1$ (One-to-Many / Many-to-One):** An entity of type $E_1$ can be associated with any number ($N$) of entities of type $E_2$, but an entity of type $E_2$ is associated with at most $1$ entity of type $E_1$.  
  * *Example:* A department can have $N$ employees; each employee works for at most $1$ department.
* **$M:N$ (Many-to-Many):** An entity of type $E_1$ can be associated with multiple entities of type $E_2$, and vice versa.  
  * *Example:* An employee can work on multiple projects; a project can employ multiple employees.  
  * **Notation Rule:** Always use distinct letters (such as $M$ and $N$, or $M$ and $P$) rather than $M:M$ or $N:N$, because the upper bounds for the two sides are rarely identical.

### 1.2 Participation Constraints / Existence Dependency (Minimum Participation: Total vs. Partial)
* **Partial Participation (Optional, $\min = 0$):** Not every entity in the entity set is required to participate in the relationship. Represented in Chen notation by a **single line**.
  * *Example:* In `MANAGES`, most employees do not manage a department. Thus, `EMPLOYEE` participation in `MANAGES` is partial.
* **Total Participation (Mandatory / Existence Dependency, $\min \ge 1$):** Every entity in the entity set **must** participate in at least one instance of the relationship. Represented in Chen notation by a **double line**.
  * *Example:* In `WORKS_FOR`, every employee must be assigned to a department upon hire. Thus, `EMPLOYEE` participation in `WORKS_FOR` is total.

### 1.3 Step-by-Step Modeling Example: Student and Course Enrollment
The instructor demonstrates how participation rules shape the ER diagram:

1. **Entities:** `STUDENT` and `COURSE`.
2. **Relationship:** `ENROLLS_IN` (Diamond).
3. **Requirement Variations:**
   * *Scenario A (Optional enrollment for students):* A student may enroll in $0$ to $N$ courses $\to$ **Single line** from `STUDENT` to `ENROLLS_IN`, labeled with $N$.
   * *Scenario B (Mandatory enrollment for students):* A student must enroll in at least $1$ course $\to$ **Double line** from `STUDENT` to `ENROLLS_IN`.
   * *Course Requirement:* A course must have at least $1$ enrolled student and at most $M$ students $\to$ **Double line** from `COURSE` to `ENROLLS_IN`, labeled with $M$.
   * **Result:** An $M:N$ relationship with total participation on the `COURSE` side and partial (or total) participation on the `STUDENT` side.

---

## 2. The $(\min, \max)$ Structural Constraint Notation

As an alternative to Chen's single/double lines and $1/N$ edge ratios, the $(\min, \max)$ notation integrates both minimum and maximum participation into an explicit pair $(\min, \max)$ placed on the edge.

* **Domain Constraints:** $0 \le \min \le \max$ and $\max \ge 1$.
* **Default (unconstrained):** $(0, N)$ — meaning optional, with no upper limit.

### 2.1 Reading Convention: The "Look-Away" Rule
> [!IMPORTANT]
> In $(\min, \max)$ notation, the numbers sit **directly next to the entity they describe**, representing that entity's participation when looking *away* into the relationship:
> * `ENTITY` --$(\min, \max)$-- `<RELATIONSHIP>`
> * Each entity $e \in E$ participates in at least $\min$ and at most $\max$ instances of the relationship.
> *(Contrast with Crow's Foot and classic Chen ratio placement, which display the opposite side's constraint.)*

### 2.2 Department & Employee Management Walkthrough

```text
EMPLOYEE --(0, 1)-- <MANAGES>   --(1, 1)-- DEPARTMENT
EMPLOYEE --(1, 1)-- <WORKS_FOR> --(1, N)-- DEPARTMENT
```

* **`MANAGES`:**
  * `EMPLOYEE` has $(0, 1)$: An employee can manage a minimum of $0$ and a maximum of $1$ department (most employees manage $0$).
  * `DEPARTMENT` has $(1, 1)$: A department must have a minimum of $1$ (total participation) and a maximum of $1$ manager.
* **`WORKS_FOR`:**
  * `EMPLOYEE` has $(1, 1)$: An employee must work for at least $1$ and at most $1$ department (mandatory assignment).
  * `DEPARTMENT` has $(1, N)$ or $(4, N)$: A department must have at least $1$ (or a policy minimum like $4$) employee and at most $N$ employees.

### 2.3 Recursive Relationships in $(\min, \max)$ (Supervision)

```mermaid
flowchart LR
    EMP["EMPLOYEE"] ---|"(0, N) role: supervisor"| SUP{"SUPERVISION"}
    SUP ---|"(0, 1) role: supervisee"| EMP
```

* **Supervisor Role:** $(0, N)$ — An employee can supervise $0$ employees (regular staff, individual contributors) or up to $N$ employees.
* **Supervisee Role:** $(0, 1)$ — An employee is supervised by at most $1$ direct supervisor. The minimum is $0$ because the top-level executive (CEO) has no supervisor!

### 2.4 Weak Entities in $(\min, \max)$ (Total Mandatory Participation)

```text
EMPLOYEE --(0, N)-- <DEPENDENTS_OF> ==(1, 1)== DEPENDENT
```

* `EMPLOYEE` has $(0, N)$: An employee can have zero or multiple dependents.
* `DEPENDENT` has $(1, 1)$: A dependent **must** be tied to at least $1$ and at most $1$ employee.
* **Why Weak Entities Always Have Total Participation:** A weak entity cannot exist in the database without its identifying owner entity. Its presence is strictly dependent on the strong entity. Therefore, its participation is mandatory and its minimum cardinality is strictly $1$.

### 2.5 Exam & Real-World Modeling Tip: Handling Underspecified Cardinalities

> [!TIP]
> **Instructor Advice for Exams and Real Projects:**  
> In exam scenario descriptions and real-world client requirements, cardinalities are often incomplete or ambiguous (e.g., *"A department can have any number of employees"* specifies the maximum as $N$, but says nothing about whether a department can exist with $0$ employees).
> 
> * **Heuristic:** Evaluate what makes semantic sense for the domain.
> * **Golden Rule:** **Always explicitly document your assumptions!** Write a brief note explaining: *"Assumed minimum participation of 1 for Department in WORKS_FOR because an active department must have at least one employee."* Graders give full credit for sound, documented assumptions.

---

## 3. Alternative Diagrammatic Notations (Arrow & Thick Line Types)

Slides 9 and 10 summarize alternative shorthand visual conventions found in the database literature:

| Symbol / Line Style | Semantic Meaning | Example in Slides |
| :--- | :--- | :--- |
| **Arrow ($\to$)** | The entity pointed to has a **cardinality of 1** (One). | `EMPLOYEE` -- `<MANAGES>` $\to$ `DEPARTMENT` |
| **Plain Line (—)** | Many-to-Many ($M:N$) or Partial Participation ($\min = 0$). | `EMPLOYEE` — `<WORKS_ON>` — `PROJECT` |
| **Thick / Bold Line** | Requires **Total Participation** ($\min = 1$). Can be combined with arrows. | Bold line entering `<MANAGES>` indicates every department must have a manager. |

---

## 4. Relationships of Higher Degree ($n$-ary)

```mermaid
flowchart TD
    subgraph TernarySchema["(a) True Ternary Relationship: SUPPLY"]
        S["SUPPLIER"] --- SUP_REL{"SUPPLY<br>[quantity]"}
        P["PART"] --- SUP_REL
        J["PROJECT"] --- SUP_REL
    end
```

### 4.1 Fundamental Theorem: $n$-ary $\neq n$ Binary Relationships
A relationship of degree 2 is **binary**, degree 3 is **ternary**, and degree $n$ is **$n$-ary**.

> [!IMPORTANT]
> **Core Principle:** In general, an $n$-ary relationship **cannot be decomposed into $n$ binary relationships without loss of semantic information**. Decomposing a ternary relationship into three binaries introduces spurious associations and destroys the atomic binding between the three entities.

### 4.2 Case Study: The SUPPLY Database (Ternary vs. Three Binaries)
Consider three entities: `SUPPLIER` ($S$), `PART` ($P$), and `PROJECT` ($J$), with a relationship attribute `quantity`:

#### Option A: Ternary Relationship `SUPPLY(Supplier, Part, Project, Quantity)`
* Relational representation:
  $$\text{SUPPLY}(\underline{\text{Sname}, \text{Part\_no}, \text{Proj\_name}}, \text{Quantity})$$
* **Sample Data:**
  * $(s_1, p_1, j_1, 10)$: Supplier $s_1$ supplied 10 units of Part $p_1$ to Project $j_1$.
  * $(s_2, p_2, j_1, 12)$: Supplier $s_2$ supplied 12 units of Part $p_2$ to Project $j_1$.
  * $(s_1, p_2, j_2, 8)$: Supplier $s_1$ supplied 8 units of Part $p_2$ to Project $j_2$.
  * $(s_2, p_1, j_2, 5)$: Supplier $s_2$ supplied 5 units of Part $p_1$ to Project $j_2$.
* **The Failure Scenario:** If Part $p_1$ malfunctions in Project $j_1$, we query the table and know **with 100% certainty** that Supplier $s_1$ supplied it. $s_1$ is accountable.

#### Option B: Decomposed into Three Binary Relationships
Suppose instead we replace the ternary relationship with three binary relationships:
1. `SUPPLIES(Supplier, Project)`
2. `USES(Project, Part)`
3. `CAN_SUPPLY(Supplier, Part)`

* **What Happens:**
  * `SUPPLIES` records that $s_1$ supplies $j_1$ and $s_2$ supplies $j_1$.
  * `USES` records that $j_1$ uses $p_1$ and $p_2$.
  * `CAN_SUPPLY` records that both $s_1$ and $s_2$ can supply $p_1$ and $p_2$.
* **The Failure:** Part $p_1$ breaks in Project $j_1$. Who manufactured it?
  * $j_1$ uses $p_1$.
  * Both $s_1$ and $s_2$ supply project $j_1$.
  * Both $s_1$ and $s_2$ produce part $p_1$.
  * **It is impossible to determine whether $s_1$ or $s_2$ supplied part $p_1$ to project $j_1$!** The association is lost due to lossy decomposition.

### 4.3 Option C: Weak Entity Representation of Higher-Degree Relationships
* `SUPPLY` can be modeled as a **Weak Entity** connected to `SUPPLIER`, `PART`, and `PROJECT` via three identifying relationships.
* The resulting relational table is identical to Option A ($\text{PK} = \{Sname, Part\_no, Proj\_name\}$), but the ER diagram becomes significantly more cluttered and difficult to read. Option A (pure ternary) is preferred for conceptual modeling.

### 4.4 Redundancy in Relationships (Course Offerings & Semesters)
* Consider `INSTRUCTOR`, `COURSE`, `SEMESTER` linked by a ternary relationship `OFFERS(Instructor, Course, Semester)`.
* If we also draw a binary relationship `TAUGHT_DURING(Instructor, Course)` or `OFFERED_DURING(Course, Semester)`:
  * If `TAUGHT_DURING` simply reflects the courses an instructor taught in a semester, it is **strictly redundant** because it can be derived from the ternary `OFFERS`.
  * **Exception:** If `OFFERED_DURING` represents a static curriculum catalog policy (e.g., *"Database Systems is typically offered in Fall"*), it has distinct business semantics and is **not** redundant. Always inspect the miniworld business rules carefully.

---

## 5. Crow's Foot Notation

Crow's Foot notation is widely utilized in industry database modeling tools (e.g., MySQL Workbench, Erwin Data Modeler, DBeaver, Toad).

### 5.1 Visual Symbols: Minimums and Maximums
Symbols placed at the terminal ends of relationship lines indicate minimum and maximum participation:

```text
  Zero or more (0..N):     ──○<
  One or more  (1..N):     ──|<
  One and only one (1..1): ──||
  Zero or one  (0..1):     ──○|
```

* **Outer Symbol (closer to line):** Minimum participation ($0$ = Circle/Oval, $1$ = Perpendicular hash mark).
* **Inner Symbol (closer to box):** Maximum participation ($1$ = Single line, $M$ / $N$ = Three-pronged Crow's Foot).

### 5.2 Reading Opposite Ends
> [!CAUTION]
> In Crow's Foot notation, the symbols at the end of the line describe the **opposite entity's cardinality**!
> * Look at the line entering `DEPARTMENT`: If it has `||`, it means: *"Each employee is associated with one and only one department."*
> * Look at the line entering `EMPLOYEE`: If it has `|<`, it means: *"Each department is associated with one or more employees."*

### 5.3 COMPANY Schema Mapped to Crow's Foot

| Relationship | Near EMPLOYEE End | Near Related Entity End | Natural Reading |
| :--- | :---: | :---: | :--- |
| `MANAGES` | `○|` $(0..1)$ | `||` $(1..1)$ | An employee can manage 0 or 1 department; a department must have exactly 1 manager. |
| `WORKS_FOR` | `||` $(1..1)$ | `|<` $(1..N)$ | An employee works for exactly 1 department; a department has 1 or more employees. |
| `CONTROLS` | — | Dept: `||` $(1..1)$, Proj: `○<` $(0..N)$ | A department controls 0 or more projects; a project is controlled by exactly 1 department. |
| `DEPENDENTS_OF` | `○<` $(0..N)$ | `||` $(1..1)$ | An employee can have 0 or more dependents; a dependent belongs to exactly 1 employee. |

---

## 6. Connectivity vs. Cardinality

Students frequently confuse the terms **Connectivity** and **Cardinality**. The instructor clarifies their distinct definitions:

| Term | Formal Definition | Scope & Nature | Example |
| :--- | :--- | :--- | :--- |
| **Connectivity** | Describes the **broad category / classification** of the relationship ($1:1$, $1:N$, $M:N$). | Qualitative classification | Professor **$1:N$** Class (*teaches*)<br>Student **$M:N$** Class (*enrolls in*) |
| **Cardinality** | Expresses the **specific numeric limits** $[min..max]$ of entity occurrences associated with one occurrence of the related entity. | Quantitative precise range | Professor $(0, 4)$ — Class $(1, 1)$<br>Student $(0, 6)$ — Class $(0, 35)$ |

* **Real-world distinction:**
  * Connectivity tells you: *"A professor teaches multiple classes."*
  * Cardinality tells you: *"A professor can teach at least 0 and at most 4 classes per semester; a class can have between 0 and 35 students."*

---

## 7. Critical Database Design Issues

Database modeling involves subjective design decisions that depend entirely on the enterprise context and business semantics:

### 7.1 Design Issue 1: Entity Set vs. Attribute (The Automobile Example)
* **Question:** Should an object be modeled as an attribute or an independent entity type?
* **Context Matters:**
  * In a **university or corporate payroll system**, an employee's car is just an **attribute** (`Car_Model`, `License_Plate_No`) for parking registration.
  * In an **automobile manufacturing plant, dealership, or car rental company (e.g., Hertz)**, `AUTOMOBILE` must be a primary **entity set** with dozens of attributes (`VIN`, `Engine_No`, `Mileage`, `Service_History`, `Status`).

### 7.2 Design Issue 2: Entity vs. Relationship (The Author / Connective Rule)
* **Question:** Should a concept be modeled as an independent entity or as a relationship?
* **Linguistic Heuristic (The Connective Rule):**
  * If the concept is framed as a standalone noun $\to$ **Entity** (e.g., `AUTHOR(Author_ID, Name, Bio)`).
  * If the concept is framed with connective prepositions (*"author of"*, *"works for"*, *"assigned to"*) $\to$ **Relationship** (`AUTHORED_BY` relating `PERSON` and `BOOK`).
  * Action verbs and connective phrases indicate relationships; static nouns indicate entities.

---

## Full Verbatim Lecture Transcript

Below is the complete transcript of the lecture recording for Chapter 3, Part 2:

<details open>
<summary><strong>Expand / Collapse Verbatim Lecture Transcript</strong></summary>

```text
In this part of the presentation, we are going to learn the other things like cardinality constraints and notations on relationships. We are going to see the ER diagrams now. So far we have studied with Chen's, but we are going to also see the Crow's Foot notation. We are going to actually see the differences between cardinality and connectivity, and a couple of design issues that you have to take into consideration when it comes to model your database.

So very briefly I mentioned in the first part of the presentation, but we have to also specify the participation of the entities in a particular relationship. It could be actually like three types of cardinality ratios: one-to-one, one-to-many (or many-to-one), or many-to-many, okay? So these are the cardinality ratios; they specify maximum participation.

So it means the following: like a department may have N number of employees, okay? So here, N number of employees indicates the maximum participation. So N is actually undefined, so it can be as many as possible, like it could be 100 or 1,000, but you don't actually limit them, okay?

One means that there is one participation, like an employee manages a department, okay? So he or she cannot actually manage up to N number of departments; at most only one department, okay?

It could be also many-to-many: an employee may work on any number of projects, or a project may have N number of employees, okay? So we call it M-to-N.

The second type is called existence dependency constraint; this actually specifies the minimum participation, also called the participation constraint. It could be zero (optional participation), like in the managing case: an employee may manage a department or not, okay? So not all the employees actually are participating in this managing relationship, because many of them cannot be managers; only a few of them can be managers, okay? So it could be like zero, or one, or more.

So how we actually show the notations: cardinality ratio could be 1:1, 1:N, and M:N. In this type of designs, we actually use different notations, okay? We don't actually use M-to-M, because it already specifies that these numbers should be the same, but not necessarily do they have to be the same. Therefore, we always choose different letters to indicate many-to-many participation.

So we actually show them by placing appropriate numbers on the relationship edges. Participation constraints: it could be total or partial. If it's total, we use a double line; if it's partial, it's a single line. So partial means that it's optional, but if it's a double line, the minimum participation should be 1. If it's just a single line, the minimum participation is 0.

So let me show you a basic example here to make it much more clear, okay? For example, Student, right? We have this as an entity, right? And we have Course: look, these are two entities. So what type of relation can happen between Course and Student? "Enrolls", right? So this is my relationship, therefore I use a diamond box, okay?

So let's see the differences between them: if I want to say a student may take any number of courses, but may not enroll in any courses at all, so I can say the following: a student may enroll in like N number of courses, okay? But this is optional, okay? It's just a single line, so it means a student can enroll in a minimum of 0, maximum of N number of courses.

But did you see the difference: if I put a double line, a student can enroll in a minimum of 1, maximum of N number of courses, okay?

So now I'm going to change the following as well: a course right now may include at least 1, but at most M number of students, because I said: look, now my requirement is: a course, okay, will have minimum of 1, maximum of M students. So because I said minimum of 1, this can't be optional right now, so I use a double line! And in order to say M number of students, I put M. I always choose different letters; I'm not choosing M and M or N and N, okay? These letters should be different.

So this is called M-to-N relationship, and these are called total participation because these are double lines, because it means that there has to be at least one, minimum of 1 participation in this relationship.

We can, as an alternative, use (min, max) notation as well in order to show the relationship structural constraints, okay? So let's actually revisit this example: "The department has exactly one manager, and an employee can manage at most one department," okay?

So let's write it down, how we can do it: we have Employee, this is my entity, right? And we have Department. When it comes to design, it's really better to put the entities first, and now you can actually attach the relationships later on. So this is "manages", so I use a diamond box.

So a department—in order, I'm going to show it in (min, max) cardinality: "A department has exactly one manager, and an employee can manage at most one department." So here, a department has at least 1 manager and at most 1 manager: (1, 1). An employee can manage 0 departments or she can manage at most 1 department: (0, 1), okay? So look: 0 to 1, 1 to 1.

If I actually prefer the previous alternative that we used, the alternative could be like this: Employee manages Department. Look: an employee can manage a department, so look, this will be optional, okay? So min cardinality in the previous notation: we actually show single or double line. Here, this will be a single line, because not all the employees can manage a department, right? But each one can manage up to 1 department, so therefore it will be 1.

Now I'm going to read from the reverse: a department should be managed by at least one, at most one employee, so therefore min cardinality shown in here: this is total participation, a double line! A department should have only maximum 1 manager, so it will be 1 here, okay?

So as an alternative, these are actually equivalent to each other. But because this part sometimes may sound a bit confusing for the students, they actually prefer this option [min, max] because it's also easier to read: a minimum of 0 employees or maximum of 1 employee can manage a department; or a department may have at least 1 manager and at most 1 manager, okay? So it's just written like this one.

So this actually shows whatever we drew. Or let's try this one: "An employee can work for exactly one department, but the department can have any number of employees." So again, the same entities here: specify (1, 1) for participation of Employee in WORKS_FOR, and specify (1, N) participation of Department in WORKS_FOR.

Let me show you an example, the example in here: Employee and Department. Look, again these are the same entities, but the relation is completely different, okay? So to repeat the scenario: an employee can work for exactly one department, but department can have any number of employees. So here, specify (1, 1) participation of Employee in WORKS_FOR, because an employee should always be assigned to a department upon hire, I say. But a department may have at least 1 employee, but it may have any number of employees eventually: (1, N), okay?

So this is actually read like this, okay: an employee should work at least or at most in 1 department. So it means that whenever you hire someone, he has to be assigned to a particular department. But the department should at least have 1 employee, but it can have N number of employees.

I also would like to highlight one note here: when you have a scenario, you are going to see this also in the exam papers or even in the real-world scenario: not all the cardinalities are specified explicitly! So in this case, for example, we have only partial information, like: "an employee can work for exactly one department, but the department can have any number of employees." For example, the minimum number of employees is not specified in this description, right? So in this case, you can make some assumptions, okay? So if it's not actually specified and you have to actually put it in your design, you have to think about what makes sense, and you can actually make an assumption and write it down. But if you are making an assumption, you always have to write it in your assignment or in the real-world cases as well!

So this actually shows the previous cases in a much more clear way. So we read the (min, max) numbers next to the entity type and looking away from the entity type. This was the version where we use (min, max) cardinalities: look, the good thing about (min, max) cardinalities is you can specify much more flexible numbers instead of using vague numbers like M-to-N, okay?

So let's try something else, like read that one: Employee in that part. So an employee can supervise at least 0 or at most N number of employees. An employee can be supervised by 0 or 1 number of employees. For example, if that person is a CEO, it means that he doesn't have any manager at all, okay? But if it's just a middle manager, so he has a supervisor, but also he will be supervising other employees as well, okay? So therefore an employee may have 0 or at most 1 manager.

Let's read that part: an employee may have a minimum of 0 or maximum of N number of dependents, or a dependent should belong to only 1 or at most 1 employee: (1, 1), okay?

So now I'm going to actually state the following: this is called identifying relationships. So for the weak entity, it actually points out to which entity's key will actually be used in the weak entity part, okay? So this is identifying relationship.

Look: this is actually a kind of a format, you know, a kind of a style that we always make use of in our design: and it's always like double-line diamonds and double lines! Why? Because this actually makes sense, because this is called total participation, right? So total participation means that it has to really belong to an entity! So like in here, it should actually belong to at least 1 or at most 1, okay? So this means that the participation is mandatory; we can't actually use a single line, okay? Because a single line means that this is partial existence, but we know that in the weak entity, its existence status is strongly reliant on the strong entity, okay? So we can't actually use a single line, because it actually means something completely different and it's not actually in line with the meaning of a weak entity!

So therefore, we always use total participation as a double line, okay? So when something is a weak entity, this notation is a kind of a common style, okay? Because this is identifying, this means that wherever it's pointing to, the key is coming from this direction, okay? But the thing is that you can do also the following: because this is a style I call it, but this is not wrong to say: because it's (1, 1), you can use a single line because I'm just using (min, max) cardinality, okay? But you have to say that it's (1, 1) explicitly or use a double line.

So ER diagram is one popular example for displaying database schemas, and many other alternatives exist in the literature, like UML or other ones, okay?

So before moving on to Crow's Foot notation, I would like to summarize them:
Like here, we have entities; if it's double line, weak entity (double rectangle).
Relationships: identifying relationships (double diamond).
Key attributes: it means that you have to underline them.
When they are multivalued, you have to use a double line (double oval).
When it's a composite attribute, you actually put it as a hierarchy and then connect to that attribute.
Derived attribute means that you use dotted lines, okay?
When it's total participation, we use double lines which emerge from the relation; if it's partial, it means that we always use a single line, okay?
And (min, max) cardinality we actually state within parentheses.

There are different line types in the literature as well: so here, this is what we have learned so far: Employee works for Department. Plain lines mean many-to-many or partial participation. Arrows mean the arrow side has a cardinality of 1! So here: a department is managed by one employee, okay? So here it actually shows that it's managed only by 1, okay? Thick line requires total participation; can be added to any line, arrow or not. So if it's a thick line, okay, it means that the minimum participation is 1. So it means the following: a department is managed by a minimum of 1, maximum of 1 employee.

In other words, if you just write it like this, okay, you're going to see these bold lines, it could be a double line, so they are actually the same in meaning. And the arrow that is pointing to it actually implies that this cardinality will have a 1, and it's pointing to the other arrow side.

Relationship types of degree 2 are called binary; relationship types of degree 3 are called ternary; and of degree N are called n-ary. So it means that a relationship is connected to, like let's say, three entities: that's what we call a ternary, okay?

In general, an n-ary relationship is not equivalent to N binary relationships, and constraints are harder to specify for higher-degree relationships than for binary relationships.

Now let's see actually what it means: now you can see that there are three examples based on similar problems, and they are actually showing somehow the ternary relationship types. Now we are going to discuss each of the designs, and we are going to see how they are different or in what aspects they are actually similar to each other, okay?

Now let's actually revisit the first one, okay? Now, this external relationship: we have relation SUPPLY, and it is connected to SUPPLIER, PART, and PROJECT. And Supplier has an attribute which is called Sname as the key, and Part has Part_no, Project has Project_name as keys, and SUPPLY has a different attribute which is Quantity.

In other words, if we actually put it in a table, it will actually look like this: we have Supplier, we have Part, we have Project, okay? And also, of course, we have Quantity:
- S1 supplied Part 1 to Project J1, quantity of 10.
- Supplier 2 supplied Part 2 to Project J1, quantity 12.
- Supplier 1 supplied Part 2 to Project J2, quantity 8.
- Supplier 2 supplied Part 1 to Project J2, quantity 5.

Okay, so this actually shows that one: look how it actually neatly kept all this relevant information! So if something actually went wrong in a particular project—for example, Part 1 malfunctioned in Project 1, right?—if something actually went wrong in Project 1, you can easily see that it was already supplied by Supplier 1! So you can actually go to Supplier 1 and say that: "Look, your Part 1 that you manufactured actually didn't work," and then you can do whatever it takes.

In the second option, look: now these are binary ones, okay? All of these entities actually are turned into binary relationships: so that part, you know, that I draw, will look like on the table like this:
Supplier - Project: based on the previous data, I know that to Project 1, both S1 and S2 supplied, right? To Project J2, again both S1 and S2 supplied.
Now let's actually look at the right part: that one, we have Project and we have Part. Now let's look at it: P1 is supplied to both Project 1 and Project 2, and again Part 2 is supplied to both Project 1 and Project 2.
Now for that one: I have Supplier and I have Part. So a supplier can supply a certain part, and the part is supplied by a supplier. But as you can see, both P1 and P2 are supplied by both suppliers, so I can write down this.

I actually kept this data instead of this one table; this actually turned into these three tables, okay, because of the way that I kept these entities.

But if something goes wrong in my Project 1, okay—for example, in my Project 1, Part 1 malfunctioned, okay?—so I have to find who actually manufactured it. So I have to actually find it in here, that one. But when I look at it, P1 is supplied by S1 and S2, and there is no way I can actually differentiate whether S1 supplied P1 or S2 supplied P1! And then in order to find it, I also look at which suppliers supplied to projects, and both suppliers, look, supplied to both projects! So there is no way that I can differentiate whether Part 1 is manufactured by S1 or S2, because these are combinations!

So look, these are all already replications, and I can't actually find out—there's no way that I can find out who actually supplied to a particular project like in this case, okay?

In the third case, if you just look at it: look, it actually makes use of weak entities, okay? So Supplier... here these are weak entities, so because these are identifying relationships, right? So it means that SUPPLY includes all the participating entity keys in itself: from Supplier, Sname is coming here; from Part, Part_no is coming here; and from Project, Project_name is coming here. So this will actually look exactly like in (a), okay? But of course, it's very hard to read the last one. But the thing is that the resulting table relation will be exactly the same, even though you drew this one: it actually will look exactly the same in the relational table that you drew in option (a).

If a particular binary relationship can be derived from a higher-degree relationship at all times, then it's redundant, okay? So here, let's see: we have Instructor, and the instructor offers a course in a semester, okay? So let's again write that one: I have Instructor, and Instructor offers a Course in a Semester.

So if an instructor offers a course in a semester, "taught during" actually will not make any sense, because "offering" already actually has the same meaning with "taught during", okay? So this is actually redundant, because it already existed here, the meaning!

However, this is different: an instructor can teach a course. It means that offering something is different, because you actually open that course in a specific semester, but there could be some alternative names that could actually teach that course, okay? So there could be many instructors, but only one instructor can offer that specific course, or the course is offered in a semester, okay?

So in here, again the meaning may change: a course may be offered during this semester. It could be that in the spring semester we usually open this course, but maybe in reality it may not be offered, okay? So depending on the meaning, "offered during" also can be redundant, okay? So you have to be very cautious about it, okay?

"Taught during" means that it's offering, so there is no doubt that they are semantically different from each other. But in the latter case, "offered during" means the following: in the curriculum or in the course catalog, you can specify that this course is usually offered in spring semester or fall semester or summer or whatever, okay? So you can actually see very clearly the frequency of the courses, okay? If it's that meaning, then it's okay; but if its meaning is offering in a semester, then again this will be redundant. So you have to be very careful about the requirements in your scenario.

Now I would like to introduce you to the Crow's Foot notation. You are going to actually come across it very frequently in MySQL or in other platforms as well. So here we have again entities, okay? But the relationship, instead of using a diamond box, is specified within a text block just in between the lines, okay? So here you see, and here it again uses (min, max) cardinalities, but it's again very fun to read it!

Why? Because the first thing you have to see is that the first one, which is in the outer part, shows the minimum cardinality: it looks like 0, right? So it's actually 0 here. Here it looks like a 1, okay? It's just a line crossing, so it's 1, okay? Here you can see that it's like three branches, like this arrow: it just diversifies, you know, it just goes on like this, so it means M, maximum cardinality, okay? Here again, there is just one line, so it means 1, okay?

So here, if you just see this circle, this is called 0. If it's three lines, it's M. If you just see this tick, it's called 1, okay?

So here, look: one goes to many. Again, minimum participation 1, max 1; 0 to M, so it means that 1 goes to many.

So if you just read it through, we have like (0, 1) because this is a minimum of 0, max 1; this is (1, 1); (0, M); and (1, M).

When it comes to relation, you write down in the middle the relationship name, okay? So here is many-to-one, we call it, why? Because here, if you just look at it, it's 1 to M, here is 1 to M, so in summary it's M-to-1. So here it's 0 to M, it's again 1 to 1... again it doesn't actually matter the minimum ones here. So here is again M-to-1, and so forth. It goes on like here as well: it's 0 to M, this is 0 to N, so it is called M-to-N or so forth. But again, as I said, please try to choose different letters preferably; it's just a good practice, okay?

Actually, we turned the previous example into a Crow's Foot notation, so let's actually try to read the things like in here, okay? So let's start with the Employee and the Department, okay?

So here in the Employee and the Department, look: the relationships, instead of diamond boxes, we just write that down, okay? So it's "manages", okay? So here we have (0, 1), but here it's (1, 1). So an employee can manage a minimum of 0 or maximum of 1 department, but a department should have at least 1 or maximum of 1 manager.

Let's try to read this one again: I write (1, 1) here, I write (1, M) here, okay? So let's again read it: a department may include at least 1 or M number of employees; an employee can work in at least 1 or at most 1 department, okay?

Let's read this one: write (1, 1) and (0, M). So a department may have a minimum of 0 or maximum of M projects, but a project is controlled by a minimum of 1, maximum of 1 department.

Again, another one: look, Dependent. Now, as you can see here, we can't actually show with identifying relationships or so forth, so here we actually show them as like strong entities: so here SSN and Name comes here, okay? But here, when you code it in the Crow's Foot notation like this, you specify where it's coming from, okay? So here (0, M), here (1, 1). So an employee may have 0 to M number of dependents, but a dependent may belong to at least 1 or maximum of 1 employee, okay? So this is just a way of using Crow's Foot notation.

So don't forget: the cardinalities show the opposite sides' cardinality! For example, an employee can manage a minimum of 0 and maximum of 1 department; a department should be managed by at least and at most 1 employee.

So I would like to summarize what we learned so far:
Connectivity: the term connectivity is used to describe the relationship classification: 1:1, 1:N, and M:N, okay? So here, a professor may teach M number of classes, a class is taught by a professor; and here a student can enroll in at least 0 or at most N classes, while a class can comprise 0 to M number of students, okay?

However, cardinality expresses the specific number of entity occurrences associated with one occurrence of the related entity. So from the previous case, I actually use and show them within the parentheses: a professor can teach at least 0 or at most 4 classes, while a class can be only taught by a single professor: (1, 1). Or a student can enroll in at least 0 and at most 6 classes, while a class can comprise 0 to 35 number of students!

So when we look at it: these things, like in the blue case, show the connectivity, but the green ones show the cardinality. So these are the differences between the terms. But depending on your application or whatever you feel right, you can actually choose whatever option that you feel comfortable with.

Finally, I would like to end the slides with the design issues. Depending on your case, you have to decide whether you are going to define something as an entity set or an attribute, okay? So it depends on the enterprise being modeled and the semantics of the data. For example, an auto for a person could be an attribute, whereas in a manufacturing plant it can be an entity set, so that's how you can differentiate it.

Entity versus relationship: relationship is to describe an action that occurs among entities. "Author" for a company could be an entity: you can define a specific entity, you can write name, surname, and address and so forth; whereas it's a relationship between entity Person and Books: for example, a book is authored by a person, you may write. So a Person could be an entity here, and "authored by" could be defined as a relation, okay?

So this depends on how it is written in the scenario, in the requirements, or whether you can actually transform it like a relationship or an entity, whatever suits.

One of the ways to distinguish between entity and relationship is to use connectives such like "for" or "of": like "author of" instead of "author" explicitly puts that as a relationship rather than an entity; or "works for" instead of a "worker", okay? So that's how you can differentiate it: when it's something noun, most of the time we suggest it as an entity; but when it's a verb, like "works for", "author of", and so forth, you can define it as a relationship.
```

</details>
