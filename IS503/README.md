# IS 503 - Database Concepts and Applications

This directory contains course materials, lecture notes, slide decks, assignments, quizzes, project deliverables, and exam preparation for **IS 503 (Database Concepts and Applications)** at Middle East Technical University (METU) Informatics Institute, Department of Information Systems.

---

## 📌 Course Information

* **Course Code:** 9010503 (IS 503)
* **Credits:** 3 METU / 8.0 ECTS
* **Department:** Information Systems, METU Informatics Institute
* **Curriculum Role:** Core Deficiency Course & Doctoral Qualifying Examination (DCE) Subject Area
* **Instructor:** Prof. Dr. Tuğba Taşkaya Temizel ([ttemizel@metu.edu.tr](mailto:ttemizel@metu.edu.tr))
* **Teaching Assistant:** Yağmur Kara ([yagmurk@metu.edu.tr](mailto:yagmurk@metu.edu.tr))
* **Learning Platforms:** [ODTUClass](https://odtuclass.metu.edu.tr/) (Materials & Submissions) & [DataCamp Classroom](https://www.datacamp.com/) (Interactive DB / SQL Training)
* **Pedagogical Model:** Flipped learning (recorded lecture video review prior to class, interactive problem-solving and modeling in class)

---

## 📖 Syllabus & Grading

See the full, detailed course syllabus, weekly chapter outline, learning outcomes, and course policies in [syllabus.md](file:///Users/enesgok/Github/IS/IS503/syllabus.md).

### 📊 Evaluation Scheme

| Component | Weight | Details |
| :--- | :---: | :--- |
| **Final Examination** | **30%** | Comprehensive end-of-semester examination |
| **Assignments** | **25%** | Problem sets, practical database design tasks & DataCamp exercises |
| **Quizzes & Mini Assignments** | **25%** | In-class quizzes (one lowest score discarded) + Mini Assignments (one lowest discarded; average counted as one quiz) |
| **Term Project** | **20%** | End-to-end relational database modeling, normalization, schema implementation & query design |
| **Total** | **100%** | |

---

## 📚 Course Textbook & References

* **Primary Textbook:** Ramez Elmasri, Shamkant B. Navathe, *Fundamentals of Database Systems*, Pearson / Addison-Wesley.
  * *Lecture slides are largely based on Elmasri & Navathe's instructional materials.*
* **Interactive Coursework:** DataCamp Classroom (practical SQL and database management modules).

---

## 📝 Lecture Notes & Study Guides

Detailed notes, slide transcriptions, diagrams, and video study guides are located in the [`notes/`](file:///Users/enesgok/Github/IS/IS503/notes) directory. See [`notes/README.md`](file:///Users/enesgok/Github/IS/IS503/notes/README.md) for the full index:

| Chapter / Topic | Slide Transcription | Graduate Study Guide / Video Transcript | Primary Diagrams & Schemas |
| :--- | :--- | :--- | :--- |
| **Ch. 1: Conceptual Modeling** | [ch01_introduction_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch01_introduction_slides.md) | [week_01_introduction_and_conceptual_modeling.md](file:///Users/enesgok/Github/IS/IS503/notes/week_01_introduction_and_conceptual_modeling.md) | University Mini-world |
| **Ch. 2: Database Architecture** | [ch02_concepts_and_architecture_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch02_concepts_and_architecture_slides.md) | [week_02_database_system_concepts_and_architecture.md](file:///Users/enesgok/Github/IS/IS503/notes/week_02_database_system_concepts_and_architecture.md) | Three-Schema Architecture |
| **Ch. 3 (Part 1): ER Modeling** | [ch03_part1_er_model_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch03_part1_er_model_slides.md) | [ch03_part1_lecture_transcript.md](file:///Users/enesgok/Github/IS/IS503/notes/ch03_part1_lecture_transcript.md) | COMPANY ER Schema (Fig 3.2) |
| **Ch. 3 (Part 2): ER Constraints**| [ch03_part2_er_constraints_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch03_part2_er_constraints_slides.md) | [ch03_part2_lecture_transcript.md](file:///Users/enesgok/Github/IS/IS503/notes/ch03_part2_lecture_transcript.md) | (min, max) Notation & Crow's Foot |
| **Ch. 3 (Practice): Discussion Cases**| [ch03_er_discussion_examples.md](file:///Users/enesgok/Github/IS/IS503/notes/ch03_er_discussion_examples.md) | Modeling Workshop & Practice Problem Sets | 7 In-Class Scenarios & 2 Full Case Studies |
| **Ch. 4: EER Modeling** | [ch04_eer_model_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch04_eer_model_slides.md) | [week_04_enhanced_entity_relationship_eer_modeling.md](file:///Users/enesgok/Github/IS/IS503/notes/week_04_enhanced_entity_relationship_eer_modeling.md) · [Transcript](file:///Users/enesgok/Github/IS/IS503/notes/ch04_lecture_transcript.md) | Specialization Lattice & Categories |
| **Ch. 5: Relational Data Model** | [ch05_relational_data_model_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch05_relational_data_model_slides.md) | [week_05_relational_data_model_and_constraints.md](file:///Users/enesgok/Github/IS/IS503/notes/week_05_relational_data_model_and_constraints.md) · [Transcript](file:///Users/enesgok/Github/IS/IS503/notes/ch05_part1_lecture_transcript.md) | Relational Schema & Integrity Arcs |
| **Ch. 6 (Part 1): ER Mapping** | [ch06_part1_er_to_relational_mapping_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch06_part1_er_to_relational_mapping_slides.md) | [week_06_er_and_eer_to_relational_mapping.md](file:///Users/enesgok/Github/IS/IS503/notes/week_06_er_and_eer_to_relational_mapping.md) · [Transcript](file:///Users/enesgok/Github/IS/IS503/notes/ch06_part1_lecture_transcript.md) | 7-Step Algorithm & COMPANY Relational |
| **Ch. 6 (Part 2): EER Mapping** | [ch06_part2_eer_to_relational_mapping_slides.md](file:///Users/enesgok/Github/IS/IS503/notes/ch06_part2_eer_to_relational_mapping_slides.md) | [week_06_er_and_eer_to_relational_mapping.md](file:///Users/enesgok/Github/IS/IS503/notes/week_06_er_and_eer_to_relational_mapping.md) | 4 Specialization Rules & Categories |
| **Ch. 7: Relational Algebra** | [Slide Deck](slides/Ch07%20Relational%20Algebra.pdf) | [Lecture Transcript](notes/ch07_lecture_transcript.md) | COMPANY Database Query Examples |
| **Ch. 10: Functional Dependencies and Normalization** | — | [Lecture 7, Part 1 Transcript](notes/ch10_part1_lecture_transcript.md) · [Part 2 Transcript](notes/ch10_part2_lecture_transcript.md) | Relational Design Guidelines, Functional Dependencies, Attribute Closure & Normal Forms |
| **Ch. 11: Relational Database Design Algorithms & Further Dependencies** | — | [Lecture 7, Part 3 Transcript](notes/ch11_part3_lecture_transcript.md) | Lossless Joins, Dependency Preservation, 3NF Synthesis & BCNF Decomposition |

---

## 📁 Directory Structure

```text
IS503/
├── README.md           # Course overview, quick links, and evaluation guide
├── syllabus.md         # Comprehensive syllabus, 12-chapter outline & policies
├── slides/             # Course lecture slides from ODTUClass (e.g., Ch01.pdf)
├── notes/              # Weekly lecture summaries, video transcripts, and study guides
├── assignments/        # Homework problem sets, SQL assignments & DataCamp reports
├── quizzes/            # In-class quiz preparation, cheatsheets & mini-assignment notes
├── project/            # 20% Course Project documentation, ER schemas, and SQL scripts
├── chapters/           # Detailed textbook chapter notes & concept references
└── exams/              # Midterm and Final exam preparation & review materials
```

---

## 🔗 Quick Links

* [Course Syllabus](file:///Users/enesgok/Github/IS/IS503/syllabus.md)
* [Lecture Slides Directory](file:///Users/enesgok/Github/IS/IS503/slides)
* [Lecture Notes Directory](file:///Users/enesgok/Github/IS/IS503/notes)
* [Assignments Directory](file:///Users/enesgok/Github/IS/IS503/assignments)
* [Quizzes Directory](file:///Users/enesgok/Github/IS/IS503/quizzes)
* [Term Project Directory](file:///Users/enesgok/Github/IS/IS503/project)
* [Exams Directory](file:///Users/enesgok/Github/IS/IS503/exams)
