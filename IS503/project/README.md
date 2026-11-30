# IS 503 - Term Project

> The actual 2026–2027 project instructions, scanned submission, and initial review are in [term_project](../term_project/README.md). The lifecycle below is a general overview; use the official project PDFs for submission requirements.

> **Weight:** 20% of Course Grade  
> **Course:** IS 503 Database Concepts and Applications  
> **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel  
> **Teaching Assistant:** Yağmur Kara  

---

## 🎯 Project Overview

The term project is an end-to-end database engineering project where students (or designated teams) analyze, design, normalize, implement, and query a complete relational database for a realistic enterprise mini-world.

---

## 🛠️ Typical Project Lifecycle & Deliverables

```mermaid
flowchart TD
    P1["Phase 1: Domain & Requirements Specification<br>(Mini-World Definition, Entity & Rule Elicitation)"] --> P2["Phase 2: Conceptual Schema Design<br>(Complete ER / EER Diagram with Cardinalities)"]
    P2 --> P3["Phase 3: Relational Schema Mapping & Normalization<br>(7-Step Mapping, 3NF / BCNF Decomposition Verification)"]
    P3 --> P4["Phase 4: Physical Implementation & SQL<br>(DDL Scripts, Constraints, Triggers, Views & Queries)"]
    P4 --> P5["Phase 5: Application Integration & Final Report<br>(Frontend / CLI Demo, Test Cases, Final Documentation)"]
```

### Phase 1: Requirements Specification & Mini-World
* Detailed narrative describing the target organization or domain.
* Identification of all business rules, structural constraints, and transactional query requirements.

### Phase 2: Conceptual Design (ER / EER Modeling)
* Comprehensive Entity-Relationship or Enhanced Entity-Relationship diagram.
* Notation: Entities, Weak Entities, Attributes (composite, multivalued, derived, key), Relationships, Cardinality ratios (1:1, 1:N, M:N), and Participation constraints (Total vs. Partial).
* Specialization/Generalization hierarchies and Category union types where applicable.

### Phase 3: Logical Schema Mapping & Normalization
* Step-by-step application of the formal 7-step ER-to-Relational mapping algorithm.
* Relational schema representation with Primary Keys and Foreign Keys explicitly indicated.
* Formal Functional Dependency analysis and Normalization to Third Normal Form (3NF) or Boyce-Codd Normal Form (BCNF).

### Phase 4: Database Implementation (SQL Scripts)
* `schema.sql`: Table creation statements (`CREATE TABLE`), check constraints, primary/foreign keys with referential actions (`CASCADE`, `SET NULL`).
* `sample_data.sql`: Realistic dataset for testing.
* `queries.sql`: Practical reporting queries covering joins, aggregations, nested subqueries, and views.
* `triggers.sql`: Programmable business rules, stored procedures, and triggers.

### Phase 5: Final Submission & Demonstration
* Comprehensive project report.
* Code repository containing all SQL scripts and optional application interface.
* Project demonstration to course instructor and teaching assistant.
