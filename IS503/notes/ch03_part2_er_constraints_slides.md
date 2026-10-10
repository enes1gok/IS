# Chapter 3 (Part 2) — ER Model: Constraints, Notation & Design Issues

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch03-part2.pdf](../slides/Ch03-part2.pdf) (21 slides, based on Elmasri & Navathe)  
> **Lecture Video Transcript:** [ch03_part2_lecture_transcript.md](ch03_part2_lecture_transcript.md)  
> **Previous part:** [ch03_part1_er_model_slides.md](ch03_part1_er_model_slides.md)

---

## Table of Contents
1. [Chapter Outline](#chapter-outline)
2. [Constraints on Relationships](#constraints-on-relationships)
3. [The (min, max) Notation](#the-min-max-notation)
4. [Alternative Diagrammatic Notations](#alternative-diagrammatic-notations)
5. [Relationships of Higher Degree](#relationships-of-higher-degree)
6. [Crow's Foot Notation](#crows-foot-notation)
7. [Connectivity vs. Cardinality](#connectivity-vs-cardinality)
8. [Design Issues](#design-issues)

---

## Chapter Outline
*(Slide 2)*

* Constraints and Notations on Relationships
* ER Diagrams — Notation
* Cardinality vs. Connectivity
* Design Issues

---

## Constraints on Relationships
*(Slides 3–4)*

Constraints on relationship types (also known as **ratio constraints**):

| Constraint | Specifies | Values |
| :--- | :--- | :--- |
| **Cardinality ratio** | **Maximum** participation | One-to-one (1:1); One-to-many (1:N) or Many-to-one (N:1); Many-to-many (M:N) |
| **Existence dependency** (a.k.a. **participation constraint**) | **Minimum** participation | **Zero** → optional participation, not existence-dependent<br>**One or more** → mandatory participation, existence-dependent |

### Notation (Chen)
* **Cardinality ratio** of a binary relationship (1:1, 1:N, N:1, M:N) — shown by placing the appropriate numbers on the relationship edges.
* **Participation constraint** on each participating entity type — **total** (existence dependency) or **partial**.
  * **Total → double line**, **partial → single line**.
* *Note:* these are easy to specify for **binary** relationship types.

---

## The (min, max) Notation
*(Slides 5–7)*

Alternative notation for relationship structural constraints:
* Specified on **each participation** of an entity type E in a relationship type R.
* Specifies that each entity e in E participates in **at least min** and **at most max** relationship instances in R.
* Default (no constraint): min = 0, max = n (no limit).
* Must have **min ≤ max, min ≥ 0, max ≥ 1**.
* Derived from knowledge of mini-world constraints.

### Examples
| Mini-world rule | Participation | (min, max) |
| :--- | :--- | :---: |
| A department has exactly one manager, and an employee can manage at most one department. | EMPLOYEE in MANAGES | **(0, 1)** |
| | DEPARTMENT in MANAGES | **(1, 1)** |
| An employee works for exactly one department, but a department can have any number of employees. | EMPLOYEE in WORKS_FOR | **(1, 1)** |
| | DEPARTMENT in WORKS_FOR | **(1, n)** |

```text
EMPLOYEE --(0,1)-- <MANAGES>   --(1,1)-- DEPARTMENT
EMPLOYEE --(1,1)-- <WORKS_FOR> --(1,N)-- DEPARTMENT
```

> **Reading rule:** Read the (min, max) numbers **next to the entity type** and looking **away from** the entity type.  
> *(This is the opposite placement of the 1/N cardinality-ratio labels and of Crow's Foot symbols, which describe the other side.)*

![The (min,max) notation (Slide 6)](../slides/figures/ch03-part2_p06.jpg)

### COMPANY schema in (min, max) notation with role names (Figure 3.15, Slide 7)
| Relationship | Entity (role) | (min, max) |
| :--- | :--- | :---: |
| WORKS_FOR | EMPLOYEE (*Employee*) | (1, 1) |
| | DEPARTMENT (*Department*) | (4, N) |
| MANAGES | EMPLOYEE (*Manager*) | (0, 1) |
| | DEPARTMENT (*Department Managed*) | (1, 1) |
| CONTROLS | DEPARTMENT (*Controlling Department*) | (0, N) |
| | PROJECT (*Controlled Project*) | (1, 1) |
| WORKS_ON | EMPLOYEE (*Worker*) | (1, N) |
| | PROJECT (*Project*) | (1, N) |
| SUPERVISION | EMPLOYEE (*Supervisor*) | (0, N) |
| | EMPLOYEE (*Supervisee*) | (0, 1) |
| DEPENDENTS_OF | EMPLOYEE (*Employee*) | (0, N) |
| | DEPENDENT (*Dependent*) | (1, 1) |

![Figure 3.15 — COMPANY ER schema using (min,max) notation (Slide 7)](../slides/figures/ch03-part2_p07.jpg)

---

## Alternative Diagrammatic Notations
*(Slides 8–10)*

* The ER diagram is one popular way to display database schemas; many other notations exist in the literature and in modeling tools (e.g., **UML class diagrams**).

### Summary of ER notation (Figure 3.14, Slide 9)
| Symbol | Meaning |
| :--- | :--- |
| Rectangle | Entity |
| Double rectangle | Weak entity |
| Diamond | Relationship |
| Double diamond | Identifying relationship |
| Oval | Attribute |
| Oval with underlined name | Key attribute |
| Double oval | Multivalued attribute |
| Oval with component ovals | Composite attribute |
| Dashed oval | Derived attribute |
| E₁ — R ═ E₂ (double line) | Total participation of E₂ in R |
| E₁ —1— R —N— E₂ | Cardinality ratio 1:N for E₁:E₂ in R |
| R —(min, max)— E | Structural constraint (min, max) on participation of E in R |

![Figure 3.14 — Summary of ER notation (Slide 9)](../slides/figures/ch03-part2_p09.jpg)

### Line types — arrow notation (Slide 10)
| Line | Meaning |
| :--- | :--- |
| Plain line | Many-to-many and partial participation |
| Arrow | The arrow side has a cardinality of **one**. The slide's example draws `EMPLOYEE — <MANAGES> ←— DEPARTMENT`, labelled "(one to many)". |
| Thick line | Requires **total participation**; can be added to any line, arrow or not |

![Line types (Slide 10)](../slides/figures/ch03-part2_p10.jpg)

---

## Relationships of Higher Degree
*(Slides 11–13)*

* Degree 2 → **binary**; degree 3 → **ternary**; degree n → **n-ary**.
* In general, an n-ary relationship is **not equivalent** to n binary relationships.
* Constraints are harder to specify for higher-degree relationships (n > 2) than for binary ones.

### Example: SUPPLY (Figure 3.17, Slide 12)
* **(a)** Ternary relationship `SUPPLY` among SUPPLIER (<u>Sname</u>), PROJECT (<u>Proj_name</u>), PART (<u>Part_no</u>), with relationship attribute `Quantity`.
* **(b)** Three binary relationships — `SUPPLIES` (SUPPLIER M:N PROJECT), `CAN_SUPPLY` (SUPPLIER M:N PART), `USES` (PROJECT M:N PART) — are **not equivalent** to SUPPLY.
* **(c)** SUPPLY represented as a **weak entity type**, identified through three identifying relationships `SS` (SUPPLIER 1:N), `SP` (PART 1:N), `SPJ` (PROJECT 1:N), keeping `Quantity`.

> **Why (b) ≠ (a):** knowing that supplier *s* can supply part *p*, project *j* uses part *p*, and *s* supplies *j* does **not** imply that *s* supplies *p* **to** *j*. The ternary relationship records exactly which (supplier, part, project) triples exist.

![Figure 3.17 — Ternary vs binary relationships (Slide 12)](../slides/figures/ch03-part2_p12.jpg)

### Discussion of n-ary relationships (Slide 13)
* If a particular binary relationship can be **derived** from a higher-degree relationship at all times, then it is **redundant**.
* E.g., in Figure 3.18 (INSTRUCTOR, COURSE, SEMESTER with ternary `OFFERS` and binaries `TAUGHT_DURING`, `CAN_TEACH`, `OFFERED_DURING`), the `TAUGHT_DURING` binary relationship can be derived from the ternary relationship `OFFERS` (based on the meaning of the relationships).

![Figure 3.18 — Ternary versus binary relationship types (Slide 13)](../slides/figures/ch03-part2_p13.jpg)

---

## Crow's Foot Notation
*(Slides 14–16)*

Crow's Foot line endings (see also the cheat sheet in [Part 1, Slide 9](ch03_part1_er_model_slides.md#notations-for-data-modeling)):

| Symbol at line end | Meaning |
| :--- | :--- |
| `○<` (circle + crow's foot) | Zero or more |
| `\|<` (bar + crow's foot) | One or more |
| `\|\|` (two bars) | One and only one |
| `○\|` (circle + bar) | Zero or one |

> **Key rule:** In Crow's Foot, the cardinalities show the **opposite side's** cardinality. E.g., an employee can manage a minimum of zero and a maximum of one department; a department must be managed by at least and at most one employee.

![Crow's Foot notation (Slide 14)](../slides/figures/ch03-part2_p14.jpg)
![Crow's Foot one-to-one (Slide 15)](../slides/figures/ch03-part2_p15.jpg)
![COMPANY schema in Crow's Foot notation (Slide 16)](../slides/figures/ch03-part2_p16.jpg)

---

## Connectivity vs. Cardinality
*(Slides 17–19)*

| Term | Meaning | Example |
| :--- | :--- | :--- |
| **Connectivity** | The relationship classification: one-to-one, one-to-many, many-to-many. | Professor **1 : M** Class (*teaches*); Student **M : N** Class (*enrols in*) |
| **Cardinality** | The specific **minimum and maximum** number of entity occurrences associated with one occurrence of the related entity. | Professor (0,4) — Class (1,1); Student (0,6) — Class (0,35) |

**Examples from the slides:**
* *One-to-many (teaches):* A professor can teach at least zero and at most **4** classes, while a class can only be taught by a single professor.
* *Many-to-many (enrols in):* A student can enrol in at least zero and at most **6** classes, while a class can comprise zero to **35** students.

### Same rule, different notation (Slide 19)
The placement of [min,max] changes with the notation:
* **With a relationship diamond:** `Professor [0,4] —1— <teaches> —M— [1,1] Class` — each [min,max] sits next to the entity it describes (read *away from* the entity).
* **Without a diamond:** `Professor [1,1] ——teaches—— [0,4] Class` — each side shows the **other** entity's participation.

> **Tip:** Always check which convention a diagram uses before reading the numbers — "look-away" (min,max) vs. "opposite-side" (Crow's Foot) place the same numbers on opposite ends.

---

## Design Issues
*(Slides 20–21, from B. Ramamurthy's presentation)*

### Design Issue 1 — Entity sets vs. Attributes
* Depends on the enterprise being modeled and the semantics of the data.
* E.g., an **auto** for a person could be an **attribute**, whereas in a manufacturing plant it is an **entity set**.

### Design Issue 2 — Entity vs. Relationship
* A relationship describes an **action** that occurs among entities.
* E.g., **Author** for a book company could be an entity, whereas it can also be a relationship between entities Person and Books.
* One way to distinguish: use connectives such as "for", "of":
  * "**Author of**" instead of "Author" explicitly makes it a relationship rather than an entity.
  * "**Works for**" instead of "worker".
