# Week 6: Relational Database Design by ER- and EER-to-Relational Mapping

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Textbook Reference:** Ramez Elmasri & Shamkant B. Navathe, *Fundamentals of Database Systems*, Chapters 7 & 9 (Relational Database Design by ER- and EER-to-Relational Mapping)  
> **Associated Slides:**  
> - [Ch06 part1-ERtoREL.pdf](../slides/Ch06%20part1-ERtoREL.pdf) (27 slides, Prof. Dr. Tuğba Taşkaya Temizel)  
> - [Ch06 part2-EERtoRelation.pdf](../slides/Ch06%20part2-EERtoRelation.pdf) (17 slides, Prof. Dr. Tuğba Taşkaya Temizel)  
> **Slide-by-Slide Notes:**  
> - [ch06_part1_er_to_relational_mapping_slides.md](ch06_part1_er_to_relational_mapping_slides.md) (7-Step ER Mapping Algorithm)  
> - [ch06_part2_eer_to_relational_mapping_slides.md](ch06_part2_eer_to_relational_mapping_slides.md) (EER Specialization & Category Mapping)  
> **Lecture Video Transcript & Study Notes:** [ch06_part1_lecture_transcript.md](ch06_part1_lecture_transcript.md) (Part 1 — 7-Step Algorithm)  
> **Prerequisite Knowledge:** [Week 3 ER Modeling](ch03_part1_er_model_slides.md), [Week 4 EER Modeling](week_04_enhanced_entity_relationship_eer_modeling.md), [Week 5 Relational Constraints](week_05_relational_data_model_and_constraints.md)

---

## 1. 🎯 Executive Context & The "Why It Matters" Angle

In modern database engineering lifecycles, **conceptual schema design** (ER / EER modeling) and **logical schema design** (relational modeling) represent two distinct phases with fundamentally different objectives:
1. **Conceptual Design (High-Level Abstraction):** Captures enterprise mini-world semantics using expressive, intuitive constructs (entity types, $n$-ary relationships, attribute classifications, specialization hierarchies, and union categories) without being constrained by performance or implementation platform.
2. **Logical Design (Relational Realization):** Translates the high-level conceptual model into an executable, platform-independent relational schema consisting strictly of two-dimensional tables, atomic columns, primary keys, and foreign keys.

```mermaid
flowchart LR
    A["Conceptual Schema<br>(ER / EER Diagram)"] -->|"Algorithmic Mapping Pipeline<br>(Steps 1 to 9)"| B["Logical Relational Schema<br>(Tables, PKs, FKs)"]
    B -->|"Normalization & Tuning<br>(Ch. 10 & 11)"| C["Physical Implementation<br>(SQL DDL, Indexes)"]
```

Because relational database engines **cannot natively represent** relationships, multivalued attributes, $n$-ary associations, or class inheritance, every conceptual construct must be deterministically mapped using formal transformation rules.

Mastery of this mapping pipeline is one of the highest-weighted topics in the METU IS 503 midterm and final examinations, homework assignments, and the Doctoral Qualifying Examination (DCE).

---

## 2. 🧠 The Unified 9-Step Mapping Pipeline

The complete ER and EER mapping methodology follows a 9-step algorithmic procedure:

```mermaid
flowchart TD
    subgraph BasicER["Phase I: Classical ER Constructs (Steps 1–7)"]
        S1["Step 1: Regular Entity Types (Strong Entities)"]
        S2["Step 2: Weak Entity Types"]
        S3["Step 3: Binary 1:1 Relationships"]
        S4["Step 4: Binary 1:N Relationships"]
        S5["Step 5: Binary M:N Relationships"]
        S6["Step 6: Multivalued Attributes"]
        S7["Step 7: N-ary Relationships (Degree > 2)"]
    end
    subgraph AdvancedEER["Phase II: Enhanced EER Constructs (Steps 8–9)"]
        S8["Step 8: Specialization / Generalization Hierarchies (4 Rules)"]
        S9["Step 9: Union Types / Categories (Surrogate Key Mandate)"]
    end
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9
```

---

### Step-by-Step Transformation Specifications

#### Step 1: Regular (Strong) Entity Types
* For each regular entity type $E$, create a relation $R$ containing all simple attributes of $E$.
* Flatten composite attributes into atomic components (e.g., `Name` $\to$ `Fname`, `Minit`, `Lname`).
* Designate one key attribute as the Primary Key ($PK$).

#### Step 2: Weak Entity Types
* For each weak entity type $W$ with owner $E$, create relation $R$.
* Include all simple attributes of $W$.
* Include the primary key of the owner relation $PK(E)$ as a Foreign Key ($FK$).
* Primary key of $R$ is composite:
  $$PK(R) = \{PK(E)\} \cup \{\text{Partial Key of } W\}$$
* Always specify `ON DELETE CASCADE` for the owner foreign key.

#### Step 3: Binary 1:1 Relationship Types
Choose between three strategies based on participation constraints:
1. **Foreign Key Approach (Standard):**
   - Place $PK(T)$ as a foreign key in relation $S$.
   - **Crucial Rule:** Always select the entity with **total participation** as $S$ to eliminate `NULL` values.
   - Enforce a `UNIQUE` constraint on the foreign key column to preserve 1:1 cardinality.
2. **Merged Relation Option:**
   - Merge both entity types and the relationship into a single table.
   - *Valid only when:* Both entities exhibit **total participation** and share lifecycles.
3. **Relationship Relation (Cross-Reference):**
   - Create a separate junction table.
   - *Valid when:* Both participations are **partial** and instances are sparse.

#### Step 4: Binary 1:N Relationship Types
* Identify relation $S$ at the **$N$-side** (many-side).
* Place the primary key of relation $T$ (1-side) as a **foreign key** in $S$.
* Move any attributes of the relationship into $S$.

#### Step 5: Binary M:N Relationship Types
* Create a new junction relation $R$.
* Include the primary keys of both participating entities as foreign keys in $R$.
* The composite primary key of $R$ is the combination of both foreign keys:
  $$PK(R) = \{FK_1, FK_2\}$$
* Include any relationship attributes as columns in $R$.

#### Step 6: Multivalued Attributes
* Create a new relation $R$.
* Include the multivalued attribute $A$ plus the primary key $K$ of the parent entity as a foreign key.
* The composite primary key is:
  $$PK(R) = \{K, A\}$$

#### Step 7: N-ary Relationships ($n > 2$)
* Create a new relation $R$.
* Include the primary keys of all $n$ participating entity types as foreign keys.
* $PK(R)$ is typically the composite set of all $n$ foreign keys (unless structural constraints restrict it).

---

## 3. ⚖️ EER Specialization Mapping: The 4 Strategic Rules (Step 8)

When mapping a superclass $C$ with subclasses $\{S_1, \dots, S_m\}$, database architects must evaluate the performance and integrity trade-offs across four options:

```mermaid
flowchart TD
    C["Superclass C(k, a1...an)"]
    C --> R1["Rule 1: Superclass + Subclasses<br>L(k, a1...an)<br>Li(k, subclass_attrs)"]
    C --> R2["Rule 2: Subclass Tables Only<br>Li(k, a1...an, subclass_attrs)<br>(No Superclass Table)"]
    C --> R3["Rule 3: Single Table + 1 Type<br>L(k, a1...an, subclass_attrs, Type)"]
    C --> R4["Rule 4: Single Table + m Booleans<br>L(k, a1...an, subclass_attrs, flag1...flagm)"]
```

### Deep Comparative Analysis of Specialization Options

| Rule | Structural Mechanism | Constraint Requirements | Join Penalty | Storage & Null Penalty |
| :--- | :--- | :--- | :---: | :--- |
| **Rule 1** (8A) | $m+1$ tables: 1 superclass table + $m$ subclass tables | **Universally valid** (Disjoint or Overlapping, Total or Partial) | ⚠️ High (Requires `JOIN` to access full subclass entity) | 🟢 Cleanest normalization; zero nulls for subclass-specific fields. |
| **Rule 2** (8B) | $m$ tables: Subclass tables only (superclass omitted) | ⚠️ **Strictly Total AND Disjoint** | 🟢 Zero joins for subclass queries | ⚠️ Redundant superclass schema definitions; cannot represent superclass entities that belong to no subclass. |
| **Rule 3** (8C) | 1 unified wide table with **1 type discriminator column** | ⚠️ **Strictly Disjoint** (Total or Partial) | 🟢 Zero joins for any query | ⚠️ Significant `NULL` storage waste if subclasses have many distinct attributes. |
| **Rule 4** (8D) | 1 unified wide table with **$m$ boolean flags** | **Overlapping** (or Disjoint), Total or Partial | 🟢 Zero joins for any query | ⚠️ Widest table footprint; extensive `NULL` padding across inactive subclass columns. |

---

## 4. 🔀 Step 9: Categories (Union Types) & The Surrogate Key Mandate

A **Category (Union Type)** models a subclass whose entity collection is a subset of the **UNION** of two or more distinct superclasses:
$$C \subseteq (S_1 \cup S_2 \cup \dots \cup S_k)$$

### The Heterogeneous Key Dilemma
In a standard specialization, all subclasses share a common superclass and therefore share a common primary key (e.g., `Ssn`).
In a **Category**, the superclasses represent completely different entity types with **incompatible primary keys**:
* `PERSON` $\to$ primary key `Ssn`
* `BANK` $\to$ primary key `Bname`
* `COMPANY` $\to$ primary key `Cname`

If entity `OWNER` can be a person, a bank, or a company, what attribute should `OWNER` use as its primary key?

```mermaid
flowchart TD
    P["PERSON (Ssn PK)"] -->|"Union"| O["OWNER (Owner_id PK)"]
    B["BANK (Bname PK)"] -->|"Union"| O
    C["COMPANY (Cname PK)"] -->|"Union"| O
    
    style O fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
```

### The Architectural Solution
1. **Surrogate Key Creation:** Synthesize a new, artificial primary key: `Owner_id`.
2. **Category Table:** Create relation $\text{OWNER}(\underline{\text{Owner\_id}})$.
3. **Superclass Reference:** Add `Owner_id` as a foreign key attribute in `PERSON`, `BANK`, and `COMPANY`.
   - Each superclass tuple that is an owner points to its unique `Owner_id` in the `OWNER` table.
4. **Relationship Linking:** Any relationship involving the category (e.g., `OWNS` a vehicle) references `Owner_id`, completely insulating the schema from the differing keys of the individual owner types!

---

## 5. 🎯 High-Yield Exam & Quiz Preparation Questions

### Question 1 (1:1 Relationship Placement Heuristic)
* **Prompt:** An architect is mapping a binary 1:1 relationship `PRESIDES_OVER` between `FACULTY_MEMBER` and `SENATE_COMMITTEE`. Participation of `FACULTY_MEMBER` is partial (only 5% of professors chair a committee), while participation of `SENATE_COMMITTEE` is total (every committee must have a chair). Which relation should hold the foreign key, and why?
* **Master Solution:**
  - The foreign key must be placed in **`SENATE_COMMITTEE`** (the entity with **total participation**).
  - *Rationale:* If placed in `SENATE_COMMITTEE`, every row will contain a valid, non-null foreign key `Chair_ssn`. If placed in `FACULTY_MEMBER`, 95% of the rows in the faculty table would contain `NULL` in the committee foreign key column, wasting storage and requiring complex `WHERE ... IS NOT NULL` checks.

### Question 2 (Identifying Illegal Rule 2 Applications)
* **Prompt:** A student attempts to map an EER diagram where `VEHICLE` specializes into `TRUCK` and `CAR`. The specialization is **overlapping** ($o$) and **total**. Can the student use Rule 2 (subclass relations only, omitting `VEHICLE`)?
* **Master Solution:**
  - **No.** Rule 2 is strictly invalid for overlapping specializations.
  - *Technical Explanation:* If a vehicle is simultaneously a truck and a car (e.g., a hybrid utility vehicle), under Rule 2 that single vehicle entity would have to be inserted independently into both the `TRUCK` and `CAR` relations. Because all general attributes (`Make`, `Model`, `Year`, `Price`) are replicated in both tables, updating the price or model in one table without the other causes an immediate **update anomaly / data inconsistency**. Rule 2 is permitted **only** when the specialization is both **disjoint and total**.

### Question 3 (Weak Entity Primary Key Composition)
* **Prompt:** Relation `APARTMENT_BUILDING(BuildingID, Address)` is the owner of weak entity `APARTMENT(AptNo, SquareFeet)`. How is the primary key of `APARTMENT` constructed during ER-to-relational mapping?
* **Master Solution:**
  - The primary key of `APARTMENT` is the composite pair:
    $$PK(\text{APARTMENT}) = \{\text{BuildingID}, \text{AptNo}\}$$
  - $\text{BuildingID}$ is simultaneously a foreign key referencing `APARTMENT_BUILDING(BuildingID)` and a constituent part of the composite primary key. `AptNo` is the partial key (discriminator). Entity integrity requires that neither `BuildingID` nor `AptNo` be `NULL`.
