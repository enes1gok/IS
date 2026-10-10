# Chapter 3 — ER/EER Modeling: Classroom Discussion Examples & Modeling Practice

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Source:** [Ch03_ER_discussion_examples -Part1.pdf](../slides/Ch03_ER_discussion_examples%20-Part1.pdf) (30 slides, revised classroom discussion examples)  
> **Prerequisites:** [ch03_part1_er_model_slides.md](ch03_part1_er_model_slides.md), [ch03_part2_er_constraints_slides.md](ch03_part2_er_constraints_slides.md)  
> **Purpose:** Practical, graduate-level modeling problem sets designed to defend, critique, and refine conceptual schema design decisions under flipped classroom discussions and exam scenarios.

---

## 🧭 Pedagogical Rhythm of the Discussion Cases

Each scenario in this deck is structured around an intentional design decision that students must defend or refute:
1. **Scenario:** Careful extraction of requirements and business constraints.
2. **Candidate Design:** A proposed conceptual diagram (often containing subtle flaws or design alternatives).
3. **Discussion Questions:** Critical evaluation of trade-offs, edge cases, and alternative semantics.
4. **Takeaway:** Universal engineering principles for database modeling.

---

## Table of Contents
1. [Part 1: Entity or Attribute? (Example 1: Chocolate Bar Manufacturer)](#part-1-entity-or-attribute-example-1-chocolate-bar-manufacturer)
2. [Part 2: Where Does an Attribute Belong? (Example 2: Bioinformatics Application)](#part-2-where-does-an-attribute-belong-example-2-bioinformatics-application)
3. [Part 3: Structural Constraints and Assumptions Must Agree](#part-3-structural-constraints-and-assumptions-must-agree)
   - [Example 3: Employees, Departments, and Phone Numbers](#example-3-employees-departments-and-phone-numbers)
   - [Example 4: Courses and Textbooks](#example-4-courses-and-textbooks)
4. [Part 4: Same Words, Different Entities (Example 5: Student Loans)](#part-4-same-words-different-entities-example-5-student-loans)
   - [Interpretation A: A Loan is a Contract (Weak Entity)](#interpretation-a-a-loan-is-a-contract-weak-entity)
   - [Interpretation B: A Loan is a Financial Product (Relationship with Attributes)](#interpretation-b-a-loan-is-a-financial-product-relationship-with-attributes)
   - [Adding Branches & Cyclic Traps (Redundant Paths)](#adding-branches--cyclic-traps-redundant-paths)
5. [Summary of Graduate Modeling Principles](#summary-of-graduate-modeling-principles)

---

## Part 1: Entity or Attribute? (Example 1: Chocolate Bar Manufacturer)
*(Slides 3–6)*

### The Scenario
A database tracks chocolate bars and their manufacturers. For each bar, we track its name, weight, and the manufacturer who produces it. Currently, we only know each manufacturer's name.

![Example 1 — Candidate Designs (Slide 4)](../slides/figures/ch03-disc_p04.jpg)

### Candidate Design Options
* **Option (a):** `MANUFACTURER` is a separate Entity Type related to `CHOCOLATE_BAR` via `PRODUCES (1:N)` with structural constraint `(1, N)` on `MANUFACTURER`.
* **Option (b):** `MANUFACTURER` is a separate Entity Type with `(0, N)` participation in `PRODUCES`.
* **Option (c):** `MANUFACTURER` is promoted to a full independent entity with additional attributes (`Country`, `FoundedYear`, `Website`).
* **Option (d):** `Manufacturer_Name` is merely an atomic attribute of `CHOCOLATE_BAR`.

### Discussion & Critique
1. **When is Option (d) acceptable?**
   * If the mini-world **only** ever needs the string name of the manufacturer, does not track independent manufacturer facts, and does not need to store manufacturers before they produce bars.
2. **What goes wrong in Option (d) when a manufacturer changes its name or spelling?**
   * **Update Anomaly:** We must execute updates across thousands of `CHOCOLATE_BAR` records. A partial update leaves inconsistent manufacturer names (e.g., "Cadbury" vs. "Cadbury UK").
   * **Insertion Anomaly:** We cannot record a new manufacturer that has registered with our system but has not yet produced a chocolate bar.
   * **Deletion Anomaly:** If we delete the last chocolate bar produced by a company, all record of that manufacturer disappears from the database.
3. **What does Option (a) enforce with `MANUFACTURER (1, N)`?**
   * Total participation: Every manufacturer **must** have produced at least one bar in the database. A newly registered manufacturer cannot exist without an initial bar.
   * To allow storing manufacturers prior to bar production, we must loosen the minimum participation constraint to `(0, N)` (Option b).
4. **When does Option (c) become necessary?**
   * As soon as a manufacturer possesses its own attributes (address, certification, contact person) or participates in other independent relationships (e.g., `SUPPLIES_INGREDIENT`, `AUDITED_BY`).

### Core Takeaways
> [!IMPORTANT]
> **Entity vs. Attribute Decision Rule:**
> 1. Promote a concept to an **Entity Type** when:
>    - It has its own descriptive attributes beyond a single name.
>    - It participates in multiple, distinct relationships.
>    - Its lifecycle is independent of other entities (must exist on its own).
> 2. Otherwise, keep it as an **Attribute**.
> 3. **Never duplicate facts:** Never record the same fact both as an attribute inside an entity and through a relationship to another entity!

---

## Part 2: Where Does an Attribute Belong? (Example 2: Bioinformatics Application)
*(Slides 7–15)*

### The Scenario
A genomics research laboratory models patient tissue samples:
* A **patient** has a unique MSP number (`MSPNo`), name, date of birth, tissue type, and an indicator (`cancerous` / `normal`).
* A **patient library** associates a patient with multiple **tags**.
* Each tag has a unique tag number (`TagNo`) and a unique nucleotide sequence (`NucSeq`).
* For each tag in the patient library, a **`Count`** records the number of times the tag occurs in the library. The same tag can appear for any number of patients.
* A tag may be mapped to a **gene** (unique `GName`, `Type`). Many tags can map to the same gene, but **two genes cannot map to the same tag**.
* An **article** (unique `ArticleNo`, `JournalName`) may analyze many genes; a gene may be analyzed by many articles.

---

### Interpretation A: `Count` belongs to the `TAG` entity

![Interpretation A Diagram (Slide 9)](../slides/figures/ch03-disc_p09.jpg)

* **Design:** `Count` is an attribute placed inside the `TAG` entity.
* **Underlying Assumption:** There is one global library for the entire research institute. `Count` represents the global frequency of that tag across all patient samples, derived by counting rows in the linking relation.
* **Tabular Representation:**
  ```text
  PATLIB(MSPNo, TagNo)
  TAG(TagNo, NucSeq, Count [derived])
  ```
* **Capabilities & Limitations:**
  - Can record: *"Tag T15 is associated with 2 patients."*
  - **Cannot record:** *"Tag T15 occurred 37 times in Patient P1's library and 4 times in Patient P2's library."*

---

### Interpretation B: `Count` belongs to the `PATIENT_LIBRARY` relationship

![Interpretation B Diagram (Slide 11)](../slides/figures/ch03-disc_p11.jpg)

* **Design:** Each patient possesses their own individual library. `Count` is a relationship attribute on the M:N relationship `PATLIB` between `PATIENT` and `TAG`.
* **Tabular Representation:**
  ```text
  PATLIB(MSPNo, TagNo, Count)
  TAG(TagNo, NucSeq)
  ```
* **Sample Data State:**
  | MSPNo | TagNo | Count |
  | :--- | :--- | :---: |
  | P1 | T15 | 37 |
  | P2 | T15 | 4 |
  | P2 | T20 | 112 |

* **Why is `Count` not always 1 if `(MSPNo, TagNo)` is unique?**
  - Because `Count` is a measurement of biological frequency in the sample, not the number of times the tuple is stored in the database!
* **Superiority of Interpretation B:**
  - Interpretation B preserves both facts:
    1. Specific occurrence frequencies per patient sample (`37` in P1, `4` in P2).
    2. Global patient associations per tag (calculated via SQL `COUNT(MSPNo)` grouped by `TagNo`).

---

### Reading (min, max) Constraints on `MAPS`
*(Slide 14)*

In the (min, max) notation, structural constraints are placed **directly next to the participating entity** and represent its participation:

```text
TAG --(0, 1)-- <MAPS> --(0, N)-- GENE
```

* **`TAG (0, 1)`:**
  - Requirement: *"Two different genes cannot map to the same tag."*
  - Therefore, any given tag can be associated with **at most 1** gene ($\max = 1$).
  - A tag might not yet be mapped to any known gene ($\min = 0$).
* **`GENE (0, N)`:**
  - Requirement: *"Multiple tags may be mapped to the same gene."* ($\max = N$).
  - Keyword *"may be mapped"*: A newly discovered gene might be documented in an article before any specific tag has been sequenced and mapped to it ($\min = 0$).

### Core Takeaways on Attribute Placement
> [!TIP]
> **Attribute Placement Rule:**
> * Before attaching an attribute to an entity or relationship, ask: **What determines its value?**
> * If the value changes when *either* participant changes, it belongs to the **relationship**.
> * Always sketch 2–3 sample rows. A schema is only valid if its relational structures can represent the exact granular facts required by the problem statement.
> * **Derived attributes** must be mathematically or logically computable from stored atomic data.

---

## Part 3: Structural Constraints and Assumptions Must Agree
*(Slides 16–21)*

### Example 3: Employees, Departments, and Phone Numbers

![Example 3 Diagram (Slide 17)](../slides/figures/ch03-disc_p17.jpg)

**Scenario Requirements:**
* An employee may work in up to two departments or in none.
* Each department must have one phone number and may have up to three phone numbers.
* Supply `(min, max)` constraints and state all assumptions.

#### Analysis of Constraints
1. **`EMPLOYEE` in `WORKS_IN`:**
   - *"up to two departments or in none"* $\implies$ **`(0, 2)`**.
2. **`DEPARTMENT` in `HAS_PHONE`:**
   - *"must have one and may have up to three"* $\implies$ **`(1, 3)`**.
3. **Where does `EMPLOYEE (0, 6)` come from in older flawed solution diagrams?**
   - If an employee reaches their phones *indirectly* via their departments:
     $$\text{Max Departments} \times \text{Max Phones per Dept} = 2 \times 3 = 6$$
   - Minimum is 0 because the employee might belong to 0 departments ($0 \times 1 = 0$).
4. **Redundancy Hazard:**
   - If `HAS_PHONE` is modeled directly between `EMPLOYEE` and `PHONE`, but phones belong strictly to departments, we introduce a **redundant relationship trap**.
5. **Evaluating Contradictory Assumptions:**
   - Assumption A: *"Each employee should have only one phone assigned."*
   - Assumption B: *"An employee can have at least one, at most six phone numbers."*
   - $\implies$ **Direct contradiction!** Engineering specifications must be internally consistent.

---

### Example 4: Courses and Textbooks

![Example 4 Diagram (Slide 19)](../slides/figures/ch03-disc_p19.jpg)

**Scenario Requirements:**
* A course may or may not use a textbook.
* A textbook by definition is a book that is used in some course.
* A course may not use more than five books.
* Instructors teach from two to four courses.

#### Constraint Derivations
* **`COURSE` in `USES_BOOK`:**
  - *"may or may not use a textbook"* ($\min = 0$), *"may not use more than five books"* ($\max = 5$).
  - $\implies$ **`(0, 5)`**.
* **`TEXTBOOK` in `USES_BOOK`:**
  - *"a textbook by definition is a book that is used in some course"*.
  - By definition, an entity cannot be a "Textbook" unless it is adopted in at least one course ($\min = 1$).
  - It can be adopted by multiple courses ($\max = N$).
  - $\implies$ **`(1, N)`**.
  - *Pitfall:* Assuming `(0, N)` violates the explicit mini-world definition that a textbook is used in some course!
* **`INSTRUCTOR` in `TEACHES`:**
  - *"teach from two to four courses"* $\implies$ **`(2, 4)`**.
* **`COURSE` in `TEACHES`:**
  - Is `COURSE (1, 1)` stated in the prompt? No! It is an **unstated domain assumption**.
  - If team-teaching is allowed, $\max > 1$. If self-study courses exist, $\min = 0$. Stating this assumption explicitly is mandatory.

---

## Part 4: Same Words, Different Entities (Example 5: Student Loans)
*(Slides 22–30)*

### The Scenario
A loan company tracks student loans:
* A student may have more than one loan and may be registered, possibly at different times, in more than one school.
* Each loan belongs to exactly one bank; a bank can approve any number of loans.
* Tracked attributes: Student SSN, Name, Address; Loan Amount, Date, Interest Rate, Duration, Monthly Payment, Remaining Balance; School ID, Name, Address, Years at School; Bank Name, Branch, Bank ID.

> **Foundational Modeling Question:** What is a *"loan"* in this mini-world?
> - **Interpretation A:** A specific, executed **credit contract** signed by a specific student.
> - **Interpretation B:** A standardized **loan product / program** offered by a bank (e.g., "Undergraduate STEM Loan").

---

### Interpretation A: A Loan is a Contract (Weak Entity)

![Interpretation A Diagram (Slide 24)](../slides/figures/ch03-disc_p24.jpg)

* `LOAN` is an entity type.
* Because a loan number might only be unique within a particular issuing bank, `LOAN` is modeled as a **weak entity type** identified by `BANK` through identifying relationship `ISSUES`.
* Attributes on `LOAN`: `LoanNo` (partial key), `Amount`, `Date`, `InterestRate`, `Duration`, `MonthlyPayment`.
* `RemainingBalance`:
  - Can it be derived? If repayment transactions are recorded, yes:
    $$\text{RemainingBalance} = \text{Amount} - \sum \text{Payments}$$
* `YearsAtSchool`:
  - Belongs to the relationship `REGISTERED_AT` between `STUDENT` and `SCHOOL`, because it depends on both the student and the school!

---

### Interpretation B: A Loan is a Financial Product (Relationship with Attributes)

![Interpretation B Diagram (Slide 26)](../slides/figures/ch03-disc_p26.jpg)

* If `LOAN` represents a generic financial package offered by a bank, then the loan transaction itself occurs when a student borrows that product.
* The loan parameters (`Date`, `Amount`, `Balance`) must move to the **`BORROWS`** relationship between `STUDENT` and `LOAN`.
* **The Fatal Flaw of Interpretation B (Slide 27):**
  - In standard ER modeling, a relationship instance in an M:N relationship is uniquely identified by the tuple of participating primary keys: `(SSN, LoanID)`.
  - **What happens if a student takes the same loan product twice (e.g., in Year 1 and Year 3)?**
  - Under basic ER semantics, the database **cannot store both loans** because set theory prevents duplicate relationship instances between the same entities!
  - *Fix:* Promote the loan contract back to an independent entity type with its own unique identifier (`ContractID`).

---

### Adding Branches & Cyclic Traps (Redundant Paths)
*(Slides 28–29)*

![Adding Branches Diagram (Slide 28)](../slides/figures/ch03-disc_p28.jpg)

Consider adding `BRANCH` to the loan schema:
* `BANK` has multiple `BRANCH` entities.
* `BRANCH` issues `LOAN`.
* But `LOAN` is also linked directly to `BANK`.

#### The Consistency Hazard (Cycle / Redundant Path)
Follow the two navigation paths from `LOAN` to `BANK`:
1. $\text{LOAN} \to \text{ISSUED\_BY} \to \text{BANK}$
2. $\text{LOAN} \to \text{APPROVED\_BY} \to \text{BRANCH} \to \text{BELONGS\_TO} \to \text{BANK}$

* **Integrity Violation:** Can Path 1 lead to "Isbank" while Path 2 leads to a branch of "Garanti"?
* **Yes!** In an unconstrained relational model, two foreign keys can point to conflicting parent entities.
* **Engineering Fixes:**
  1. **Eliminate the redundant direct relationship:** Connect `LOAN` *only* to `BRANCH`. Since every branch belongs to exactly one bank, the issuing bank is deterministically derived without contradiction.
  2. **Composite Foreign Key Constraint:** Enforce that `(BankID, BranchID)` in `LOAN` matches `(BankID, BranchID)` in `BRANCH`.

---

## Summary of Graduate Modeling Principles

| Pitfall / Dilemma | Decision Rule | Real-World Check |
| :--- | :--- | :--- |
| **Entity vs. Attribute** | If it has attributes or independent lifecycle, make it an **Entity**. | Can it exist before participating in relationships? |
| **Attribute Placement** | Place where all determining entities are fixed. | Does the value change if either participant changes? |
| **(min, max) Assumptions** | Trace every bound to text or explicitly declared domain assumption. | Never contradict the problem statement! |
| **Repeated Events in M:N** | If the same two entities can interact multiple times, convert the relationship to an **Entity**. | Can a student borrow the same loan product twice? |
| **Circular / Multiple Paths** | Avoid redundant cycles that can lead to conflicting facts. | Can the two paths resolve to different parent entities? |
