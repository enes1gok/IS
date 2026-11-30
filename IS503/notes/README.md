# IS 503 — Lecture Notes, Slide Transcriptions & Study Guides

This directory serves as the centralized repository for all lecture summaries, slide-by-slide markdown transcriptions, recorded lecture video transcripts, and graduate study guides for **IS 503 (Database Concepts and Applications)** at METU Informatics Institute.

---

## 📑 Course Notes & Study Guides Index

### Module 1: Foundational Database Concepts & Conceptual Modeling
* **Chapter 1: Introduction and Conceptual Modeling**
  * 📊 **Slide Notes:** [ch01_introduction_slides.md](ch01_introduction_slides.md) — 30-slide transcription covering data vs. metadata, mini-world, DBMS approach vs. file processing, program-data independence, multiple views, and when not to use a DBMS.
  * 📘 **Master Study Guide:** [week_01_introduction_and_conceptual_modeling.md](week_01_introduction_and_conceptual_modeling.md) — Comprehensive graduate briefing on database vs. file-system paradigms, redundancy hazards, and high-yield quiz review questions.
  * 📑 **Slide Deck:** [Ch01.pdf](../slides/Ch01.pdf)

---

### Module 2: Architecture & Data Independence
* **Chapter 2: Database System Concepts and Architecture**
  * 📊 **Slide Notes:** [ch02_concepts_and_architecture_slides.md](ch02_concepts_and_architecture_slides.md) — 35-slide transcription covering the Three-Schema Architecture, DDL/DML, DBMS interfaces, database utilities, and data dictionaries.
  * 📘 **Master Study Guide:** [week_02_database_system_concepts_and_architecture.md](week_02_database_system_concepts_and_architecture.md) — Deep-dive on Logical vs. Physical Data Independence, schema mapping mechanisms, and declarative vs. procedural languages.
  * 📑 **Slide Deck:** [Ch02.pdf](../slides/Ch02.pdf)

---

### Module 3: Conceptual Data Modeling using ER
* **Chapter 3 (Part 1): ER Model Concepts & Entities**
  * 📊 **Slide Notes:** [ch03_part1_er_model_slides.md](ch03_part1_er_model_slides.md) — 43-slide transcription on design phases (conceptual/logical/physical), attribute types (simple, composite, multivalued, derived), keys, entity sets, recursive relationships, and weak entity types.
  * 🎥 **Video Lecture Transcript & Study Notes:** [ch03_part1_lecture_transcript.md](ch03_part1_lecture_transcript.md) — Comprehensive spoken-lecture transcript and commentary analyzing the COMPANY database step-by-step.
  * 📑 **Slide Deck:** [Ch03-part1.pdf](../slides/Ch03-part1.pdf)

* **Chapter 3 (Part 2): Relationship Constraints, Notations & Design Issues**
  * 📊 **Slide Notes:** [ch03_part2_er_constraints_slides.md](ch03_part2_er_constraints_slides.md) — 21-slide transcription on cardinality ratios (1:1, 1:N, M:N), participation constraints, the (min, max) structural notation, higher-degree ($n$-ary) relationships, and Crow's Foot syntax.
  * 🎥 **Video Lecture Transcript & Study Notes:** [ch03_part2_lecture_transcript.md](ch03_part2_lecture_transcript.md) — Deep-dive transcript on relationship constraints, the "look-away" rule, ternary vs. binary equivalence, and real-world modeling pitfalls.
  * 📑 **Slide Deck:** [Ch03-part2.pdf](../slides/Ch03-part2.pdf)

* **Chapter 3 (Practice): Modeling Discussion Examples & Workshop**
  * 📝 **Discussion Guide & Case Analysis:** [ch03_er_discussion_examples.md](ch03_er_discussion_examples.md) — 7 in-depth classroom modeling scenarios and 2 comprehensive case studies: Entity vs. Attribute decisions, bioinformatics attribute placement, structural constraint assumptions, student loan contracts vs. products, cyclic redundant path traps, EER-to-ER flattening trade-offs (Vehicle Dealership), hospital event modeling, and Mini Assignment 1 instructor solutions (Lookbook & IntelligentSplit).
  * 📑 **Slide Decks:**
    * [Ch03_ER_discussion_examples -Part1.pdf](../slides/Ch03_ER_discussion_examples%20-Part1.pdf) (Parts 1–4, Examples 1–5: Entity vs. Attribute, Bioinformatics attribute placement, Structural constraints, Student loans)
    * [Ch03_ER_discussion_examples -Part2.pdf](../slides/Ch03_ER_discussion_examples%20-Part2.pdf) (Parts 5–6, Examples 6–7: EER to ER flattening loss, Hospital events & hierarchy)
    * [Ch03_ER_discussion_examples -Part3.pdf](../slides/Ch03_ER_discussion_examples%20-Part3.pdf) (Mini Assignment Case Studies 1 & 2: Lookbook & IntelligentSplit official designs, assumptions & questions)

---

### Module 4: Enhanced Entity-Relationship (EER) Modeling
* **Chapter 4: Enhanced Entity-Relationship (EER) Model**
  * 📊 **Slide Notes:** [ch04_eer_model_slides.md](ch04_eer_model_slides.md) — 38-slide transcription on superclasses/subclasses, type inheritance, specialization vs. generalization, 4 structural constraints, specialization lattices, and categories (union types).
  * 🎥 **Video Lecture Transcript & Study Notes:** [ch04_lecture_transcript.md](ch04_lecture_transcript.md) — Comprehensive spoken-lecture transcript on specialization/generalization hierarchies, lattices, and union categories.
  * 📘 **Master Study Guide:** [week_04_enhanced_entity_relationship_eer_modeling.md](week_04_enhanced_entity_relationship_eer_modeling.md) — Graduate-level synthesis of EER modeling, the 4 constraint quadrants, multiple inheritance origin rules, and Category ($\cup$) vs. Shared Subclass ($\cap$).
  * 📑 **Slide Deck:** [Ch04 EER Modelling.pdf](../slides/Ch04%20EER%20Modelling.pdf)

---

### Module 5: The Relational Data Model & Relational Database Constraints
* **Chapter 5: The Relational Data Model & Relational Database Constraints**
  * 📊 **Slide Notes:** [ch05_relational_data_model_slides.md](ch05_relational_data_model_slides.md) — 40-slide transcription on Dr. E.F. Codd's relational foundations, formal vs. informal terms, domain/Cartesian product definitions, superkeys vs. minimal keys, candidate/primary keys, entity integrity, referential integrity (foreign keys), semantic constraints, and update operations (INSERT/DELETE/UPDATE) with repair policies (`RESTRICT`, `CASCADE`, `SET NULL`).
  * 🎥 **Video Lecture Transcript & Study Notes:** [ch05_part1_lecture_transcript.md](ch05_part1_lecture_transcript.md) — Comprehensive spoken-lecture transcript and commentary analyzing the Relational Model, Cartesian products, integrity constraints (PK, FK, entity integrity), referential arcs, and update operations.
  * 📘 **Master Study Guide:** [week_05_relational_data_model_and_constraints.md](week_05_relational_data_model_and_constraints.md) — Graduate-level briefing on mathematical relations vs. SQL tables, integrity constraint proof patterns, update hazard matrices, and high-yield quiz review questions.
  * 📑 **Slide Deck:** [Ch05-The Relational Data Model and Relational Database Constraints.pdf](../slides/Ch05-The%20Relational%20Data%20Model%20and%20Relational%20Database%20Constraints.pdf)

---

### Module 6: Relational Database Design by ER- and EER-to-Relational Mapping
* **Chapter 6 (Part 1): ER-to-Relational Mapping**
  * 📊 **Slide Notes:** [ch06_part1_er_to_relational_mapping_slides.md](ch06_part1_er_to_relational_mapping_slides.md) — 27-slide transcription covering the 7-step ER-to-relational mapping algorithm (regular entities, weak entities, 1:1 foreign key/merge/cross-ref options, 1:N placement on $N$-side, M:N junction tables, multivalued attribute child tables, and $n$-ary relationships).
  * 🎥 **Video Lecture Transcript & Study Notes:** [ch06_part1_lecture_transcript.md](ch06_part1_lecture_transcript.md) — Comprehensive spoken-lecture transcript and commentary analyzing the 7-step mapping algorithm, query execution costs, join penalties, and NULL avoidance heuristics.
  * 📑 **Slide Deck:** [Ch06 part1-ERtoREL.pdf](../slides/Ch06%20part1-ERtoREL.pdf)

* **Chapter 6 (Part 2): EER-to-Relational Mapping**
  * 📊 **Slide Notes:** [ch06_part2_eer_to_relational_mapping_slides.md](ch06_part2_eer_to_relational_mapping_slides.md) — 17-slide transcription covering the 4 strategic mapping options for specialization/generalization hierarchies (Rule 1: Superclass + Subclasses, Rule 2: Subclasses only, Rule 3: Single relation + 1 type discriminator, Rule 4: Single relation + multiple booleans), mapping shared subclasses in lattices, and Step 9 mapping of categories (union types) requiring surrogate keys.
  * 📑 **Slide Deck:** [Ch06 part2-EERtoRelation.pdf](../slides/Ch06%20part2-EERtoRelation.pdf)

* 📘 **Master Study Guide (ER & EER Mapping):** [week_06_er_and_eer_to_relational_mapping.md](week_06_er_and_eer_to_relational_mapping.md) — Comprehensive graduate study guide unifying the complete 9-step mapping algorithm, comparative trade-off matrix of specialization rules, surrogate key mechanics, and high-yield exam scenarios.

---

### Module 7: Relational Algebra
* **Chapter 7: Relational Algebra**
  * 🎥 **Video Lecture Transcript:** [ch07_lecture_transcript.md](ch07_lecture_transcript.md) — Supplied lecture transcript covering selection, projection, renaming, set operations, joins, division, aggregate functions, and COMPANY database query examples.
  * 📑 **Slide Deck:** [Ch07 Relational Algebra.pdf](../slides/Ch07%20Relational%20Algebra.pdf)

---

### Chapter 10: Functional Dependencies and Normalization
* 🎥 **Lecture 7, Part 1 Transcript:** [ch10_part1_lecture_transcript.md](ch10_part1_lecture_transcript.md) — Informal relational design guidelines, functional dependencies, Armstrong’s axioms, and finding candidate keys using attribute closure.
* 🎥 **Lecture 7, Part 2 Transcript:** [ch10_part2_lecture_transcript.md](ch10_part2_lecture_transcript.md) — First through third normal forms, Boyce–Codd normal form, and an introduction to lossless decomposition.

---

### Chapter 11: Relational Database Design Algorithms & Further Dependencies
* 🎥 **Lecture 7, Part 3 Transcript:** [ch11_part3_lecture_transcript.md](ch11_part3_lecture_transcript.md) — Lossless joins, dependency preservation, 3NF synthesis, and BCNF decomposition.

---

## 🖼️ Extracted Visual Figures & Diagrams

All slide diagrams have been extracted and optimized in the [slides/figures/](../slides/figures/) directory:
* **Three-Schema Architecture:** [ch02_p21.jpg](../slides/figures/ch02_p21.jpg)
* **Student Affairs Three-Schema Example:** [ch02_p23.jpg](../slides/figures/ch02_p23.jpg)
* **Database Design Process (Figure 3.1):** [ch03-part1_p03.jpg](../slides/figures/ch03-part1_p03.jpg)
* **Chen vs. Crow's Foot Notation Comparison:** [ch03-part1_p09.jpg](../slides/figures/ch03-part1_p09.jpg)
* **COMPANY ER Schema Diagram (Figure 3.2):** [ch03-part1_p33.jpg](../slides/figures/ch03-part1_p33.jpg)
* **COMPANY (min, max) Diagram (Figure 3.15):** [ch03-part2_p07.jpg](../slides/figures/ch03-part2_p07.jpg)
* **Ternary SUPPLY Relationship (Figure 3.17):** [ch03-part2_p12.jpg](../slides/figures/ch03-part2_p12.jpg)
* **Crow's Foot COMPANY Diagram:** [ch03-part2_p16.jpg](../slides/figures/ch03-part2_p16.jpg)
* **Ch. 3 Practice — Chocolate Bar Candidate Designs:** [ch03-disc_p04.jpg](../slides/figures/ch03-disc_p04.jpg)
* **Ch. 3 Practice — Bioinformatics Interpretations A & B:** [ch03-disc_p09.jpg](../slides/figures/ch03-disc_p09.jpg), [ch03-disc_p11.jpg](../slides/figures/ch03-disc_p11.jpg)
* **Ch. 3 Practice — Student Loans Contracts vs. Products:** [ch03-disc_p24.jpg](../slides/figures/ch03-disc_p24.jpg), [ch03-disc_p26.jpg](../slides/figures/ch03-disc_p26.jpg)
* **EER Specialization of EMPLOYEE (Figure 8.1):** [ch04_p11.jpg](../slides/figures/ch04_p11.jpg)
* **Specialization Lattice with Multiple Inheritance (Figure 8.7):** [ch04_p27.jpg](../slides/figures/ch04_p27.jpg)
* **Union Categories OWNER & REGISTERED_VEHICLE (Figure 7.26):** [ch04_p32.jpg](../slides/figures/ch04_p32.jpg)
* **Shared Subclass vs. Category Comparison (Figure 7.24 / 7.26):** [ch04_p33.jpg](../slides/figures/ch04_p33.jpg), [ch04_p34.jpg](../slides/figures/ch04_p34.jpg)
* **STUDENT Relation Example Table (Figure 5.1):** [ch05_p06.jpg](../slides/figures/ch05_p06.jpg)
* **CAR Table with Two Candidate Keys:** [ch05_p20.jpg](../slides/figures/ch05_p20.jpg)
* **COMPANY Relational Schema (Figure 5.5):** [ch05_p23.jpg](../slides/figures/ch05_p23.jpg)
* **Referential Integrity Constraints for COMPANY (Figure 5.7):** [ch05_p30.jpg](../slides/figures/ch05_p30.jpg)
* **Populated Database State for COMPANY (Figure 5.6):** [ch05_p33.jpg](../slides/figures/ch05_p33.jpg)
* **In-Class Exercise 5.15 Schema:** [ch05_p40.jpg](../slides/figures/ch05_p40.jpg)
* **COMPANY ER Schema Diagram for Mapping (Figure 7.1):** [ch06-part1_p04.jpg](../slides/figures/ch06-part1_p04.jpg)
* **Mapping Regular Entities (EMPLOYEE, DEPARTMENT, PROJECT):** [ch06-part1_p05.jpg](../slides/figures/ch06-part1_p05.jpg)
* **Mapping Weak Entity DEPENDENT:** [ch06-part1_p07.jpg](../slides/figures/ch06-part1_p07.jpg)
* **Mapping 1:1 and 1:N Relationships:** [ch06-part1_p17.jpg](../slides/figures/ch06-part1_p17.jpg)
* **Mapping M:N WORKS_ON Relationship:** [ch06-part1_p20.jpg](../slides/figures/ch06-part1_p20.jpg)
* **Mapping Ternary SUPPLY Relationship:** [ch06-part1_p25.jpg](../slides/figures/ch06-part1_p25.jpg)
* **Movie Database In-Class Exercise:** [ch06-part1_p27.jpg](../slides/figures/ch06-part1_p27.jpg)
* **EER Mapping Rule 1 (Superclass & Subclasses):** [ch06-part2_p04.jpg](../slides/figures/ch06-part2_p04.jpg)
* **EER Mapping Rule 2 (Subclass Relations Only):** [ch06-part2_p06.jpg](../slides/figures/ch06-part2_p06.jpg)
* **EER Mapping Rule 3 (Single Table + 1 Type Discriminator):** [ch06-part2_p08.jpg](../slides/figures/ch06-part2_p08.jpg)
* **EER Mapping Rule 4 (Single Table + Multiple Booleans):** [ch06-part2_p10.jpg](../slides/figures/ch06-part2_p10.jpg)
* **Specialization Lattice Mapping (University DB):** [ch06-part2_p12.jpg](../slides/figures/ch06-part2_p12.jpg)
* **Motor Vehicle Registration EER & Relational Schemas:** [ch06-part2_p15.jpg](../slides/figures/ch06-part2_p15.jpg), [ch06-part2_p16.jpg](../slides/figures/ch06-part2_p16.jpg)
* **Car Dealer Generalization In-Class Exercise:** [ch06-part2_p17.jpg](../slides/figures/ch06-part2_p17.jpg)
