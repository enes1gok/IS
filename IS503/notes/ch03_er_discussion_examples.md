# Chapter 3 — ER/EER Modeling: Classroom Discussion Examples & Modeling Practice

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Lecturer:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Sources:**  
> * [Ch03_ER_discussion_examples -Part1.pdf](../slides/Ch03_ER_discussion_examples%20-Part1.pdf) (Parts 1–4, Examples 1–5: 30 slides)  
> * [Ch03_ER_discussion_examples -Part2.pdf](../slides/Ch03_ER_discussion_examples%20-Part2.pdf) (Parts 5–6, Examples 6–7: 8 slides)  
> * [Ch03_ER_discussion_examples -Part3.pdf](../slides/Ch03_ER_discussion_examples%20-Part3.pdf) (Mini Assignment Case Studies 1 & 2: 27 slides)  
> **Prerequisites:** [ch03_part1_er_model_slides.md](ch03_part1_er_model_slides.md), [ch03_part2_er_constraints_slides.md](ch03_part2_er_constraints_slides.md), [ch04_eer_model_slides.md](ch04_eer_model_slides.md)  
> **Purpose:** Practical, graduate-level modeling problem sets and case study blueprints designed to defend, critique, and refine conceptual schema design decisions under flipped classroom discussions, mini-assignments, and exam scenarios.

---

## 🧭 Pedagogical Rhythm of the Discussion Cases

Each scenario across these decks is structured around an intentional design decision that students must defend or refute:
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
5. [Part 5: EER to ER: What Do We Lose? (Example 6: Vehicle Dealership)](#part-5-eer-to-er-what-do-we-lose-example-6-vehicle-dealership)
   - [EER Representation with Categories / Union Types](#eer-representation-with-categories--union-types)
   - [Flattened Plain ER Model](#flattened-plain-er-model)
   - [Discussion & Critical Evaluation](#discussion--critical-evaluation)
6. [Part 6: Modeling Events and Hierarchies (Example 7: Hospital Application)](#part-6-modeling-events-and-hierarchies-example-7-hospital-application)
   - [The Scenario & Mini-World Requirements](#the-scenario--mini-world-requirements)
   - [The Candidate ER Design](#the-candidate-er-design)
   - [Discussion & Critical Evaluation](#discussion--critical-evaluation-1)
7. [Part 7: Mini Assignment Case Studies & Official Instructor Solutions](#part-7-mini-assignment-case-studies--official-instructor-solutions)
   - [Case Study 1: Lookbook Design Application](#case-study-1-lookbook-design-application)
   - [Case Study 2: IntelligentSplit Expense Application](#case-study-2-intelligentsplit-expense-application)
8. [Summary of Graduate Modeling Principles](#summary-of-graduate-modeling-principles)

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

## Part 5: EER to ER: What Do We Lose? (Example 6: Vehicle Dealership)
*(Part 2, Slides 1–4)*

### EER Representation with Categories / Union Types

In an advanced Enhanced Entity-Relationship (EER) model, heterogeneous owners and vehicle types are modeled using **Categories (Union Types)**:

![Example 6 — Vehicle Dealership EER (Part 2, Slide 2)](../slides/figures/ch03-disc_part2_p02.jpg)

#### EER Architectural Structure
1. **The `OWNER` Category (Union Type):**
   * Superclasses: `PERSON(<u>SSN</u>, Name, DriverLicenseNo)`, `BANK(<u>BName</u>, BAddress)`, `COMPANY(<u>CName</u>, CAddress)`.
   * Category: `OWNER` is a union ($\cup$) of these three distinct entity types that share no common conceptual superclass.
   * Key property: An `OWNER` inherits the attributes and key of whichever superclass instance it represents.
2. **The `REGISTERED_VEHICLE` Category / Superclass:**
   * Superclass of `CAR(<u>VehicleID</u>, CMake, CModel)` and `TRUCK(<u>VehicleID</u>, TMake, Tonnage)`.
   * Holds the shared category attribute `LicensePlateNo`.
3. **The `OWNS` Relationship:**
   * An M:N relationship between `OWNER (1, N)` and `REGISTERED_VEHICLE (1, M)`.
   * Relationship attributes: `PurchaseDate`, `LienOrRegular`.

---

### Flattened Plain ER Model

When an organization or database designer chooses not to use EER constructs, the categories and subclasses are "flattened" into two plain ER entities:

![Example 6 — Flattened to Plain ER (Part 2, Slide 3)](../slides/figures/ch03-disc_part2_p03.jpg)

#### The Flattened Structure
* **`OWNER` Entity:**
  * System-assigned primary key: `<u>OwnerID</u>`.
  * Type discriminator attribute: `OwnerType` (`'Person'`, `'Bank'`, `'Company'`).
  * Pooled attributes: `SSN` *(Marker 1, red)*, `DriverLicenseNo`, `Name / BName / CName`, `Address`.
* **`REGISTERED_VEHICLE` Entity:**
  * System-assigned primary key: `<u>VehicleID</u>`.
  * Type discriminator attribute: `VehicleType` (`'Car'`, `'Truck'`).
  * Pooled attributes: `LicensePlateNo`, `Make`, `Model`, `Tonnage` *(Marker 2, red)*.

---

### Discussion & Critical Evaluation

#### 1. Which EER constructs disappeared, and what replaced them?
* **Disappeared:**
  - Category / Union circles ($\cup$).
  - Distinct superclasses (`PERSON`, `BANK`, `COMPANY`) and subclasses (`CAR`, `TRUCK`).
  - Class-specific mandatory attribute constraints and native key inheritance.
* **Replaced By:**
  - Coalesced "god entities" (`OWNER`, `REGISTERED_VEHICLE`).
  - Artificial primary keys (`OwnerID`, `VehicleID`).
  - Explicit string/enum discriminator attributes (`OwnerType`, `VehicleType`).
  - A sea of optional, nullable attributes.

#### 2. Marker 1 — Under what condition must `SSN` be filled? Where is that rule now?
* **In the EER model:** `SSN` is the mandatory primary key of the `PERSON` entity type. By definition of entity integrity, every person entity **must** have an `SSN`.
* **In the Flattened ER model:** `SSN` is simply an optional attribute on `OWNER`.
* **Where does the rule go?**
  - The rule *"SSN is required if and only if OwnerType = 'Person'"* is **completely lost from the conceptual schema**!
  - It cannot be expressed via standard ER notation.
  - To enforce it, the DBA must either write a complex SQL table constraint:
    ```sql
    CHECK (
      (OwnerType = 'Person' AND SSN IS NOT NULL AND DriverLicenseNo IS NOT NULL) OR
      (OwnerType IN ('Bank', 'Company') AND SSN IS NULL AND DriverLicenseNo IS NULL)
    )
    ```
    or enforce it entirely within application backend code.

#### 3. Marker 2 — Which vehicles can have a `Tonnage`? What stops a car from having one?
* **In the EER model:** `Tonnage` belongs strictly to the `TRUCK` entity type. A `CAR` tuple has no access to the `Tonnage` attribute.
* **In the Flattened ER model:** `Tonnage` is pooled onto `REGISTERED_VEHICLE`.
* **What stops a car from having a tonnage?**
  - **Nothing in the conceptual ER model stops a car from having a tonnage!**
  - A rogue API client or erroneous SQL `INSERT` can set `VehicleType = 'Car'` and `Tonnage = 15.5`.
  - The database engine will happily accept this invalid data state unless an explicit `CHECK` constraint guards against it.

#### 4. When is flattening acceptable, and when should we keep subclasses?
* **Flattening is acceptable when:**
  1. Subclasses have very few or zero subclass-specific attributes.
  2. Subclasses participate in no independent relationships.
  3. Relational joins must be minimized for high-throughput reads (e.g., Single-Table Inheritance pattern in ORMs).
  4. The storage cost of NULLs is negligible.
* **Keep subclasses / EER when:**
  1. Subclasses possess significant, distinct attributes (e.g., biological sequence data vs. clinical billing data).
  2. Subclasses participate in distinct relationships (e.g., only `TRUCK` participates in `CARRIES_FREIGHT`, only `PERSON` participates in `EMPLOYED_BY`).
  3. Strict non-null constraints and mathematical domain integrity must be guaranteed at the database engine level.

---

## Part 6: Modeling Events and Hierarchies (Example 7: Hospital Application)
*(Part 2, Slides 5–8)*

### The Scenario & Mini-World Requirements
A hospital management system tracks personnel, departments, patients, and surgical operations:
* **Personnel Hierarchy:** Doctors, nurses, receptionists, and other staff; all personnel have unique staff IDs.
* **Doctors:** Have ID, name, surname, specialization; each doctor is assigned to a department.
* **Departments:** Have ID, name, and a total number of staff including everyone.
* **Nurses:** Have ID, name, graduated university, and graduation date.
* **Other Staff:** Have ID, name, and specific duty.
* **Patients:** Have ID, name, surname, and diagnosis; patients are accepted into departments.
* **Surgical Operations:** Involve doctors, nurses, and a patient; the system tracks the date/time of the surgery, the participating medical team, and the patient.

---

### The Candidate ER Design

![Example 7 — Hospital Candidate Design (Part 2, Slide 7)](../slides/figures/ch03-disc_part2_p07.jpg)

---

### Discussion & Critical Evaluation

#### 1. Is the specialization total? Is it disjoint? Where should `Duty` live?
* **Disjointness (`d`):** The circular constraint is labeled `d` (disjoint). An employee is either a Doctor, a Nurse, a Receptionist, or Other Staff; they cannot hold multiple roles simultaneously under this model.
* **Completeness (Single Line $\implies$ Partial):** A single line connects `STAFF` to the circle. If the hospital hires an administrator or accountant not captured by the four types, they can exist as a general `STAFF` instance.
* **Placement of `Duty`:**
  - In the diagram, `Duty` is attached to `OTHER_STAFF`.
  - *Critique:* Why don't doctors or receptionists have a duty? Because a doctor's duty is implicitly medicine (`Specialization`), and a nurse's duty is patient care. However, if the hospital wishes to track administrative responsibilities (e.g., "Shift Leader", "Fire Warden") across all personnel, `Duty` would need to migrate to `STAFF` as a multivalued or optional attribute.

#### 2. `TotalStaff` counts everyone, but only doctors are assigned to departments. Can it really be derived?
* **The Contradiction / Modeling Flaw:**
  - The problem requirement explicitly states: *"Each doctor is assigned to a department (ID, name, **total number of staff including everyone**)"*.
  - In the candidate diagram, `TotalStaff` is drawn as a **derived attribute (dashed oval)** on `DEPARTMENT`.
  - However, look at the relationship lines: **Only `DOCTOR` is connected to `DEPARTMENT` via `ASSIGNED_TO`!**
  - Neither `NURSE`, `RECEPTIONIST`, nor `OTHER_STAFF` has any relationship path linking them to a `DEPARTMENT`.
* **The Fatal Inconsistency:**
  - Since non-doctor staff members have no department foreign key in the database, the database **cannot calculate total staff**!
  - `COUNT(DoctorID)` only counts doctors, not nurses or receptionists.
  - **Engineering Fix:** Connect the superclass `STAFF (1, 1)` directly to `DEPARTMENT (0, N)` via `ASSIGNED_TO`, ensuring all hospital personnel belong to a department, making `TotalStaff` genuinely computable:
    $$\text{TotalStaff} = \text{COUNT}(\text{Staff instances assigned to this Dept})$$

#### 3. `Diagnosis` is on `ACCEPTED`, not `PATIENT`. Argue for each choice.
* **Case for placing `Diagnosis` on `ACCEPTED` (Relationship Attribute):**
  - Patients are admitted to departments over time.
  - A patient admitted to Cardiology may have diagnosis *"Atrial Fibrillation"*. Three years later, the same patient admitted to Orthopedics may have diagnosis *"Femur Fracture"*.
  - Attaching `Diagnosis` to `ACCEPTED` allows **admission-specific clinical histories**.
* **Case for placing `Diagnosis` on `PATIENT` (Entity Attribute):**
  - If the database only ever tracks a patient's primary chronic condition (e.g., "Type 1 Diabetes").
  - *Limitation:* It obliterates the history of why a patient entered a specific department during a specific hospital stay.
* **Verdict:** Placing `Diagnosis` on the admission relationship is clinically superior, but it triggers the admission trap described next!

#### 4. A patient is admitted to the same department twice. What breaks? (The Admission Trap)
* **The Fatal Mathematical Flaw:**
  - In standard Chen ER modeling, `ACCEPTED` is modeled as a binary M:N relationship between `DEPARTMENT` and `PATIENT`.
  - In relational mapping and set theory, a relationship instance is uniquely identified by the combined primary keys of its participating entities: `(DeptID, PatientID)`.
* **What happens when Patient P101 is admitted to Cardiology in January, recovers, and is re-admitted to Cardiology in November?**
  - Set theory prohibits duplicate tuples `(Cardiology, P101)`.
  - The November admission **cannot be inserted** without violating primary key uniqueness!
  - The system would be forced to overwrite the January admission date and diagnosis, wiping out the patient's medical history!
* **The Engineering Fix:**
  - Never model repeatable temporal transactions as simple M:N relationships!
  - Promote hospital admission to an independent entity type:
    ```text
    ADMISSION(<u>AdmissionID</u>, AdmissionDate, Diagnosis)
    PATIENT (1, 1) -- <HAS_ADMISSION> -- (0, N) ADMISSION
    ADMISSION (1, 1) -- <ADMITTED_TO> -- (0, N) DEPARTMENT
    ```

---

## Part 7: Mini Assignment Case Studies & Official Instructor Solutions
*(Part 3, Slides 1–27)*

Part 3 presents the two definitive, official case studies used in **Mini Assignment 1**, complete with data requirement extractions, software behavior traces, instructor design decisions, official solution ER diagrams, and explicit domain assumptions.

---

### Case Study 1: Lookbook Design Application
*(Part 3, Slides 2–16)*

#### Requirements Trace Matrix

| Concept / Action | Raw Problem Statement Requirement | Data Model Trace |
| :--- | :--- | :--- |
| **`USER`** | Register with account name, name, surname, email, birthday. System assigns user ID. | Strong Entity: `<u>UserID</u>`, candidate keys `AccountName`, `Email`. |
| **`PINNED_ITEM`** | Pinned from shopping sites; system assigns unique item ID; category, price, brand, web URL, image URL, description, season, style. | Strong Entity: `<u>IID</u>`. Exactly one user pins it: `PIN (1,1)`. |
| **`WARDROBE`** | User can have several wardrobes (item galleries); item can be saved in only one wardrobe of the user. | **Weak Entity of `USER`:** Partial key `<u>WID</u>`, attribute `WTitle`. |
| **`LOOKBOOK`** | User has a default lookbook at start, can create more; name unique per user; different users can use same name. | **Weak Entity of `USER`:** Partial key `<u>LookbookName</u>`. `USER (1, N)` in `HAS`. |
| **`STYLE_COMBINATION`** | User creates style combinations of $\le 5$ items; name can repeat or be null; occasion, season, image, total cost, average rating; only saved in lookbooks. | Strong Entity: `<u>SID</u>` (not weak because name can be null/repeat). Total participation `(1,1)` in `CREATE`. |
| **Browsing Items** | Users can browse uploaded items. | No relationship needed; any user can view items stored in `PINNED_ITEM`. |
| **Costs & Ratings** | Total cost calculated from item prices; average rating calculated; ratings stored. | Derived attributes: `TotalCost` [dashed], `AvgRating` [dashed]. Stored on `LIKE`: `Rate`. |
| **Deletion Cascade** | If user leaves, their lookbooks and created combinations are deleted. | Lookbook cascade via identifying relationship; combination cascade via `(1,1)` total participation in `CREATE`. |

---

#### 4 Critical Design Decisions (Instructor Questions & Solutions)

##### Decision 1: Duplicate Pins vs. Shared Items (Slide 6–7)
* **Question:** *"If two users pin the same product from the same website, is it one item or two items in the database? What does your answer mean for the cardinality of PIN?"*
* **Official Instructor Solution:**
  - **Assumption:** Every pin creates its own distinct item instance, exactly as Pinterest operates. The system does not execute costly cross-website URL deduplication.
  - **Result:** Entity is `PINNED_ITEM`.
  - **Cardinality:** `USER (0, N) — <PIN> — (1, 1) PINNED_ITEM`. Every pinned item is owned by exactly one pinning user. Other users can still browse it and add it to their wardrobes.

##### Decision 2: Wardrobe Uniqueness per User (Slide 8–9)
* **Question:** *"An item can be saved in only one of the wardrobes of the user. A first flawed version used `PINNED_ITEM (0,1)` in `PUT`. Ayşe and Mehmet both save the same pinned item in their wardrobes. Does the text allow it? Does (0,1) allow it?"*
* **Official Instructor Solution:**
  - Setting `PINNED_ITEM (0, 1)` means an item can be in at most one wardrobe across the **entire global system**, preventing Mehmet from saving an item Ayşe already saved!
  - The text restricts it **per user**, not globally.
  - **Cardinality:** `PINNED_ITEM (0, M)` in `PUT`.
  - **Constraint Note:** *"For each user, a pinned item appears in at most one of their wardrobes."*
  - In relational mapping: Wardrobe key is `(UserID, WID)`. The junction table `PUT(UserID, WID, IID)` with a `UNIQUE(UserID, IID)` constraint strictly enforces the per-user limit!

##### Decision 3: Weak Entities vs. Cascade Deletions (Slide 10–11)
* **Question:** *"`LOOKBOOK`, `WARDROBE`, and `STYLE_COMBINATION` all belong to a user. Which of them are weak entities? What are their partial keys? `STYLE_COMBINATION` is deleted when its user leaves—does that make it weak?"*
* **Official Instructor Solution:**
  - **`LOOKBOOK` is Weak:** Names repeat across users; partial key is `LookbookName`.
  - **`WARDROBE` is Weak:** Numbered per user; partial key is `WID`.
  - **`STYLE_COMBINATION` is NOT Weak:** Its name may be null or repeated; it cannot serve as a partial key. It possesses its own system-generated key `SID`.
  - > [!IMPORTANT]
    > **The Golden Weak Entity Rule:** *Deleted together $\neq$ Weak Entity!* Existence dependency alone does not make an entity weak. An entity is weak **only if it cannot be uniquely identified without its parent owner's key**! `STYLE_COMBINATION` has its own global `SID`, so its deletion is handled via foreign key `ON DELETE CASCADE`, not weak entity semantics.

##### Decision 4: Ratings and Favourites (Slide 12–13)
* **Question:** *"Users can rate combinations and add them as their favourites in their own lookbooks. Is every combination saved in a lookbook a favourite? Where do the rating and favourite information go?"*
* **Official Instructor Solution:**
  - Saving a combination in a lookbook does not make it a favourite. A user can collect 50 combinations in a lookbook and star only 3 as favourites.
  - Relationship `LIKE` is M:N between `USER` and `STYLE_COMBINATION` with attributes `Rate` and `Favorite` (boolean).
  - Relationship `PUT` between `LOOKBOOK` and `STYLE_COMBINATION` merely tracks lookbook containment.

---

#### Official Solution ER Diagram — Lookbook Application

![Lookbook Design Application — Instructor Solution (Part 3, Slide 14)](../slides/figures/ch03-disc_part3_p14.jpg)

```mermaid
flowchart TD
    USER["<b>USER</b><br/><u>UserID</u>, AccountName, Name, Surname,<br/>Email, Birthday"]
    WARDROBE[["<b>WARDROBE (Weak)</b><br/><u>WID</u> (partial), WTitle"]]
    LOOKBOOK[["<b>LOOKBOOK (Weak)</b><br/><u>LookbookName</u> (partial)"]]
    PINNED_ITEM["<b>PINNED_ITEM</b><br/><u>IID</u>, Category, Price, BrandName,<br/>WebPage, ImageAddress, Description,<br/>Season, Style"]
    STYLE_COMBINATION["<b>STYLE_COMBINATION</b><br/><u>SID</u>, StyleName, Occasion, Season,<br/>Image, <i>/TotalCost/</i>, <i>/AvgRating/</i>, <i>/NumOfLikes/</i>"]

    USER == "(1,1)" === HAS_W{{"HAS (1:N Ident)"}}
    HAS_W === "(0,N)" === WARDROBE

    USER == "(1,1)" === HAS_LB{{"HAS (1:N Ident)"}}
    HAS_LB === "(1,N)" === LOOKBOOK

    USER -- "(0,N)" --> PIN{"PIN (1:N)"}
    PIN == "(1,1)" === PINNED_ITEM

    WARDROBE -- "(0,N)" --> PUT_W{"PUT (M:N)"}
    PUT_W -- "(0,M)" --> PINNED_ITEM

    USER -- "(0,N)" --> CREATE{"CREATE (1:N)"}
    CREATE == "(1,1)" === STYLE_COMBINATION

    USER -- "(0,N)" --> LIKE{"LIKE (M:N)<br/>[Rate, Favorite]"}
    LIKE -- "(0,M)" --> STYLE_COMBINATION

    LOOKBOOK -- "(0,M)" --> PUT_LB{"PUT (M:N)"}
    PUT_LB -- "(0,N)" --> STYLE_COMBINATION

    STYLE_COMBINATION -- "(2,5)" --> INCLUDE{"INCLUDE (M:N)"}
    INCLUDE -- "(0,N)" --> PINNED_ITEM

    USER -- "follower (0,N)" --> FOLLOW{"FOLLOW (Recursive)"}
    FOLLOW -- "followed (0,M)" --> USER
```

---

#### Instructor's Explicit Assumptions (Slide 15)
1. **Deduplication:** Every pin creates a new `PINNED_ITEM`; system never checks for existing URLs.
2. **Favourites:** Stored on `LIKE(Rate, Favorite)`, independent of lookbook containment.
3. **Wardrobe Titles:** Wardrobes have a title `WTitle`.
4. **Social Signals:** `NumOfLikes` is derived from user likes.
5. **Relationship Naming:** Reused verbs (`HAS`, `PUT`) are distinguished by connected entity names during relational mapping.
6. **Domain Enums:** `Category`, `Season`, `Style`, `Occasion` are single-valued atomic attributes.
7. **Wardrobe Numbering:** Numbered per user (`WID` partial key); user can have zero wardrobes.
8. **Per-User Wardrobe Rule:** For each user, an item appears in at most one of their wardrobes.
9. **Style Size Bounds:** A combination has at least 2 and at most 5 items: `STYLE_COMBINATION (2, 5)`.
10. **Lookbook Exclusivity:** "Only in lookbooks" means combinations cannot exist in wardrobes or loose files.
11. **Derived vs. Stored:** `TotalCost` and `AvgRating` are dynamically derived; `Image` is generated once and persistently stored.
12. **Lifecycle Cascade:** Deleting a user deletes their lookbooks, wardrobes, and created combinations.
13. **Follow Rule:** `FOLLOW` is recursive (`follower`, `followed`); a user cannot follow themselves.

---

### Case Study 2: IntelligentSplit Expense Application
*(Part 3, Slides 17–27)*

#### Requirements Trace Matrix

| Concept / Action | Raw Problem Statement Requirement | Data Model Trace |
| :--- | :--- | :--- |
| **`PERSON` & `USER`** | Users enter name, email, phone, password. Enter details of friends (email, name, phone). Friends share bills. | Superclass `PERSON(<u>Email</u>, FullName, Phone)`. Subclass `USER(Password)`. |
| **`FRIEND_OF`** | User can enter details of their friends. | M:N recursive relationship between `USER (0, N)` and `PERSON (0, M)`. |
| **`GROUP`** | Created by users; unique group name, foundation date, description, type (apartment, house, trip, other). | Strong Entity: `<u>GName</u>`, `FoundationDate`, `Description`, `Type`. |
| **Group Membership** | User can invite friends to a group. | Relationship `MEMBER_OF`: `PERSON (0, N)` — `GROUP (1, M)`. Attributes `Paid` [derived], `Remaining` [derived]. |
| **`BILL`** | Automatically generated ID, description, amount, date, split type ("split equally" or "unequally"). | Strong Entity: `<u>BillID</u>`, `Description`, `Amount`, `Date`, `SplitType`. |
| **Bill Assignment** | Bill is always assigned to a group; group can have multiple bills. | Relationship `BELONGS_TO`: `BILL (1, 1)` [total] — `GROUP (0, N)`. |
| **Payer** | Person who paid the bill. | Relationship `PAYS`: `PERSON (0, N)` — `BILL (1, 1)` [total]. |
| **Split Breakdown** | Who must pay the bill and amount each person pays. | Relationship `SPLIT`: `PERSON (0, N)` — `BILL (1, M)` [total]. Attribute `AmountToPay`. |
| **Balances & Debts** | Shows each user's balance in group, overall balance, and who owes whom. | Derived attributes: `TotalOwed` [dashed], `TotalRemaining` [dashed] on `PERSON`; debts derived dynamically. |

---

#### 3 Critical Design Decisions (Instructor Questions & Solutions)

##### Decision 1: Users vs. Friends Hierarchy (Slide 20–21)
* **Question:** *"Are users and friends one entity or two? Must a friend be a registered user? Where does the password go, and how do we record whose friend someone is?"*
* **Official Instructor Solution:**
  - Users and friends share email, full name, and phone number, but **only registered users have a password**.
  - A friend does not have to be registered to be included in groups, pay bills, or share expenses!
  - **Architecture:**
    - `PERSON(<u>Email</u>, FullName, Phone)` is the **Superclass**.
    - `USER(Password)` is the **Subclass** (partial specialization).
    - `FRIEND_OF` is an M:N relationship between `USER` and `PERSON`: a user enters many friends, and a person can be the friend of many users.
    - All business relationships (`MEMBER_OF`, `PAYS`, `SPLIT`) connect to `PERSON`, allowing unregistered friends to seamlessly participate!

##### Decision 2: Bill-to-Group Structural Constraints (Slide 23–24)
* **Question:** *"A bill should always be assigned to a group and a group may include more than one bill. What are the (min,max) values of BILL and GROUP in `BELONGS_TO`? If a group is created for a holiday, where does a restaurant bill during the holiday go?"*
* **Official Instructor Solution:**
  - `BILL (1, 1)`: Every bill is assigned to exactly one group (mandatory existence).
  - `GROUP (0, N)`: A group is created for an overarching purpose (a trip, an apartment, a event). When first initialized, it contains 0 bills; over time it accumulates many.
  - Restaurant bills incurred during the holiday belong to the **holiday group**! The group's type describes the overarching container, not individual receipts.
  - `GROUP (1, M)` in `MEMBER_OF`: A group must have at least one member (its founder).

##### Decision 3: Splitting Amounts & Equal vs. Unequal Shares (Slide 22)
* **Question:** *"Where does the amount each person pays go? Is the payer part of the split? With 'split equally', is that amount stored or derived?"*
* **Official Instructor Solution:**
  - The amount each person owes depends on both the person and the specific bill $\implies$ It **must** reside on the relationship `SPLIT` as `AmountToPay`!
  - **The Payer is Part of the Split:** If Ali pays a 300 TL bill split equally among Ali, Burak, and Can, Ali's share is 100 TL. Ali participates in both `PAYS` (for 300 TL) and `SPLIT` (with `AmountToPay = 100 TL`).
  - For "split equally", the application calculates `AmountToPay = Amount / COUNT(Participants)` upon insertion. For "split unequally", individual values are entered directly.

---

#### Official Solution ER Diagram — IntelligentSplit Application

![IntelligentSplit Expense Application — Instructor Solution (Part 3, Slide 25)](../slides/figures/ch03-disc_part3_p25.jpg)

```mermaid
flowchart TD
    PERSON["<b>PERSON (Superclass)</b><br/><u>Email</u>, FullName, Phone,<br/><i>/TotalOwed/</i>, <i>/TotalRemaining/</i>"]
    USER["<b>USER (Subclass)</b><br/>Password"]
    GROUP["<b>GROUP</b><br/><u>GName</u>, FoundationDate,<br/>Description, Type"]
    BILL["<b>BILL</b><br/><u>BillID</u>, Description, Amount,<br/>Date, SplitType"]

    USER -- "is a (subset)" --> PERSON

    USER -- "(0,N)" --> FRIEND_OF{"FRIEND_OF (M:N)"}
    FRIEND_OF -- "(0,M)" --> PERSON

    PERSON -- "(0,N)" --> MEMBER_OF{"MEMBER_OF (M:N)<br/>[<i>/Paid/</i>, <i>/Remaining/</i>]"}
    MEMBER_OF == "(1,M)" === GROUP

    BILL == "(1,1)" === BELONGS_TO{"BELONGS_TO (1:N)"}
    BELONGS_TO -- "(0,N)" --> GROUP

    PERSON -- "(0,N)" --> PAYS{"PAYS (1:N)"}
    PAYS == "(1,1)" === BILL

    PERSON -- "(0,N)" --> SPLIT{"SPLIT (M:N)<br/>[AmountToPay]"}
    SPLIT == "(1,M)" === BILL
```

---

#### Instructor's Explicit Assumptions (Slide 26)
1. **Payer Inclusion:** The person who paid a bill is included in its split breakdown.
2. **Container Scope:** A group aggregates all expenses incurred under its purpose; a new group may have 0 bills.
3. **Group Types:** Group type describes group purpose; one-off dinner groups use type `"other"`.
4. **Identity:** A person is uniquely identified globally by their email address. Friends do not require passwords until registering as users.
5. **Membership via Invitation:** Inviting a friend immediately creates a `MEMBER_OF` record; invitations themselves and group creators are not stored separately.
6. **Group Boundary:** The payer and all individuals in a bill's split must be active members of that bill's group.
7. **Conservation of Money:** For every bill, $\sum \text{AmountToPay} = \text{Amount}$.
8. **Real-time Balance Derivation:** Balances (`Paid`, `Remaining`, `TotalOwed`, `TotalRemaining`) and "who owes whom" are computed dynamically via SQL queries over `PAYS` and `SPLIT`, never persistently stored.
9. **Debt Settlement Transactions:** Debt settlement transfers between users are not recorded, as the text contains no payment ledger requirement.

---

## Summary of Graduate Modeling Principles

| Scenario / Dilemma | Core Modeling Rule | Common Exam Trap to Avoid |
| :--- | :--- | :--- |
| **Entity vs. Attribute** *(Ex. 1)* | Promote to an **Entity** if it has independent properties, independent lifecycle, or participates in relationships. | Recording manufacturer as an attribute when its lifecycle precedes products. |
| **Attribute Placement** *(Ex. 2)* | Place on the **Relationship** if the value depends on both participating entities. | Attaching patient sample tag frequency directly to `TAG` (destroys per-patient data). |
| **Constraint Agreement** *(Ex. 3 & 4)* | Verify mathematical consistency across connected relationships and text definitions. | Asserting max 1 phone per employee while asserting (0, 6) indirect department phone reach. |
| **Events in Relationships** *(Ex. 5)* | If the same two entities can interact multiple times, convert the relationship to an **Entity**. | Modeling loan contracts as M:N relationships (prevents duplicate loans to the same student). |
| **Cyclic Redundant Paths** *(Ex. 5)* | Eliminate direct relationships that bypass intermediate hierarchy entities. | Connecting `LOAN` to both `BANK` and `BRANCH` (risk of conflicting bank assignments). |
| **EER-to-ER Flattening** *(Ex. 6)* | Collapsing categories introduces type discriminators and loss of schema-level NOT NULL constraints. | Expecting flattened ER to prevent cars from storing truck tonnages without CHECK constraints. |
| **Event Re-admission Trap** *(Ex. 7)* | M:N relationships cannot represent multiple visits to the same department. | Placing `AdmissionDate` on an M:N `ACCEPTED` relationship between `PATIENT` and `DEPARTMENT`. |
| **Weak Entity Criteria** *(Case Study 1)* | An entity is weak **only if it lacks its own key**. Cascade delete does not make an entity weak! | Declaring `STYLE_COMBINATION` weak simply because it is deleted when the user leaves. |
| **Heterogeneous Actors** *(Case Study 2)* | Use superclass/subclass (`PERSON` $\to$ `USER`) when registered and unregistered entities share operational roles. | Creating separate, disconnected `USER` and `FRIEND` entities that duplicate all relationships. |

