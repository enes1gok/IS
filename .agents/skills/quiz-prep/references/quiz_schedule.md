# Course Quiz Schedule & Topic Matrix

This document indexes all scheduled quizzes across **IS 507** and **IS 501** at METU Informatics Institute, with corresponding textbook chapters and high-yield focus areas.

---

## 📙 IS 507: Introduction to Software Engineering
> **Grading Impact:** Quizzes account for **25%** of the final course grade. Around 5–7 in-class quizzes will be administered. Presence is crucial.

| Quiz # | Week | Primary Focus & Topics | Textbook Chapters | Key Terms & Formulas to Master |
| :---: | :---: | :--- | :--- | :--- |
| **Quiz 1** | **Week 4** | **Agile Development, XP & Scrum**<br>• Extreme Programming (XP) practices<br>• Scrum roles, ceremonies, and artifacts | Pressman Ch. 3 (p. 65–94) | • Pair programming, continuous integration, refactoring, test-first development<br>• Product Owner, Scrum Master, Dev Team<br>• Sprint Planning, Daily Scrum, Sprint Review, Retrospective<br>• Product Backlog, Sprint Backlog, Burndown chart, Velocity |
| **Quiz 2** | **Week 6** | **Requirements Elicitation & Analysis**<br>• FAST & QFD<br>• Story cards & interviews<br>• Context diagrams & Use Cases<br>• Viewpoint analysis & partitioning | Pressman Ch. 5 & 6 (p. 119–185) | • Functional vs Non-functional requirements<br>• FAST (Facilitated Application Specification Technique)<br>• QFD (Quality Function Deployment: normal, expected, exciting requirements)<br>• Use Case components (primary actor, preconditions, flow of events, postconditions)<br>• Inception, Elicitation, Elaboration, Negotiation, Specification, Validation, Management |
| **Quiz 3** | **Week 7** | **Analysis & Design Modelling (Part 1)**<br>• Functional vs Behavioral vs Structural models<br>• Data Flow Diagrams (DFD)<br>• UML Class & Object diagrams | Pressman Ch. 6 & 7 (p. 148–214)<br>Blaha & Rumbaugh | • DFD notation (processes, data stores, external entities, data flows), Level 0 (Context) vs Level 1<br>• Balancing DFDs<br>• Class diagram fundamentals: attributes, operations, visibility (+, -, #, ~)<br>• Association, Aggregation (hollow diamond), Composition (filled diamond), Inheritance/Generalization (empty triangle) |
| **Quiz 4** | **Week 8** | **Analysis & Design Modelling (Part 2)**<br>• Advanced UML Class & Object models<br>• Multiplicity & Constraints<br>• CRC (Class Responsibility Collaborator) modeling | Pressman Ch. 6, 7, 8 (p. 148–240)<br>Blaha & Rumbaugh | • Multiplicity notations (0..1, 1..*, 0..*, m..n)<br>• Association classes and qualified associations<br>• CRC card design: Responsibilities, Collaborators, Entity vs Boundary vs Control classes<br>• High cohesion and low coupling in class structures |
| **Quiz 5** | **Week 10** | **Software Project Management & Metrics**<br>• Size-oriented metrics (LOC)<br>• Function-oriented metrics (Function Points)<br>• COCOMO II estimation model<br>• Project scheduling (PERT/CPM, Gantt)<br>• Risk analysis | Pressman Ch. 26 & 27 (p. 705–762) | • Function Point calculation formula: $FP = \text{Count Total} \times [0.65 + 0.01 \times \sum(F_i)]$, 5 information domain characteristics (ILF, EIF, EI, EO, EQ)<br>• Basic vs Intermediate vs Detailed COCOMO; COCOMO II stages (Application Composition, Early Design, Post-Architecture)<br>• Critical Path Method (CPM), Early Start/Finish, Late Start/Finish, Float/Slack time |
| **Quiz 6** | **Week 13** | **AI in Software Engineering**<br>• Generative AI & LLMs in development<br>• Autonomous AI coding agents<br>• Automated test generation & code review | Current literature | • LLM capabilities & limits in software engineering<br>• Code generation, translation, doc generation, vulnerability detection<br>• Hallucinations, security risks, license compliance, human-in-the-loop validation |

---

## 📘 IS 501: Introduction to Information Systems
> **Assessment Context:** In-class closed-book exams/quizzes evaluating socio-technical MIS principles.

| Quiz / Review Module | Topics | Laudon & Laudon Chapters | Core Themes & Must-Know Frameworks |
| :--- | :--- | :--- | :--- |
| **Module 1: Enterprise & Strategy** | Organizations, Management, Networked Enterprise, Strategy & Ethics | Chapters 1, 2, 3, 4 | • Dimensions of Information Systems (Organization, Management, Technology)<br>• TPS, MIS, DSS, ESS hierarchy<br>• Porter's Competitive Forces Model & Value Chain Model<br>• 5 Moral Dimensions of the Information Age |
| **Module 2: Key System Applications** | Enterprise Applications, E-Commerce, Knowledge Management, Decision Making | Chapters 9, 10, 11, 12 | • ERP, Supply Chain Management (SCM - push vs pull), CRM (analytical vs operational)<br>• E-commerce business models (B2B, B2C, C2C) & digital goods economics<br>• Tacit vs Explicit knowledge; Enterprise KMS; Expert systems<br>• Simon's 4 stages of decision making; Business Intelligence (BI) vs Business Analytics (BA) |
| **Module 3: Building Systems & Management** | System Building, Project Management, Global Systems, Security | Chapters 8, 13, 14, 15 | • Traditional SDLC vs Prototyping vs Agile; Conversion strategies (direct cutover, parallel, phased, pilot)<br>• Runaway projects; Capital budgeting (ROI, payback period); Portfolio analysis & scoring models<br>• Global system configurations (centralized, duplicated, decentralized, networked)<br>• Malware categories; Encryption (symmetric vs asymmetric/public-key PKI); Disaster recovery vs Business continuity |

---

## 📕 IS 503: Database Concepts and Applications
> **Grading Impact:** Quizzes & Mini Assignments account for **25%** of the final course grade.
> **Drop Policy:** One lowest quiz grade is discarded. One lowest mini-assignment grade is discarded; the remaining mini-assignments are averaged and counted as one quiz score.

| Quiz / Review Module | Topics | Elmasri & Navathe Chapters | Core Themes & Must-Know Frameworks |
| :--- | :--- | :--- | :--- |
| **Module 1: Foundations & Architecture** | Conceptual Modeling, DBMS Approach vs File Processing, Three-Schema Architecture | Chapters 1 & 2 | • Data vs metadata; System catalog self-describing nature<br>• Program-data independence vs data abstraction; Multiple user views<br>• 3-schema architecture: internal, conceptual, external; Logical vs physical data independence<br>• DDL vs DML vs VDL; DBMS architectures (client-server, 2-tier, 3-tier) |
| **Module 2: Conceptual & EER Modeling** | Entity-Relationship (ER) & Enhanced ER (EER) Modeling | Chapter 3 | • Entity types, weak entities, identifying relationships<br>• Attributes (composite, multivalued, derived, key)<br>• Cardinality ratios (1:1, 1:N, M:N) and participation constraints (total vs partial)<br>• Specialization/generalization constraints (disjoint vs overlapping, total vs partial)<br>• Union types (categories) and multiple inheritance |
| **Module 3: Relational Model & Mapping** | Relational Data Model, Constraints, and ER/EER-to-Relational Mapping | Chapters 4, 5, 6 | • Domains, tuples, attributes, relations; Superkey, candidate key, primary key<br>• Entity integrity & referential integrity constraints (foreign keys)<br>• 7-step ER-to-relational mapping algorithm<br>• 4 options for mapping specialization/generalization hierarchies; Mapping categories |
| **Module 4: Formal Languages & SQL** | Relational Algebra & SQL | Chapters 7 & 8 | • Relational algebra operations: $\sigma, \pi, \rho, \cup, \cap, -, \times, \bowtie, \div, \Im$<br>• SQL DDL (constraints, default, cascade/set null rules)<br>• SQL complex queries: joins, subqueries (`EXISTS`, `IN`, `ALL`, `ANY`), grouping (`GROUP BY`, `HAVING`) |
| **Module 5: Database Programming & Triggers** | Stored Procedures, Views, Triggers | Chapter 9 | • Active databases: Event-Condition-Action (ECA) triggers<br>• Views: view definition, query modification, view updatability rules<br>• Stored procedures, functions, JDBC/ODBC connectivity |
| **Module 6: Normalization & Design Theory** | Functional Dependencies, Normal Forms, Relational Design Algorithms | Chapters 10 & 11 | • Update anomalies (insertion, deletion, modification)<br>• Functional Dependencies (FDs) & Armstrong's axioms; Attribute closure $X^+$<br>• 1NF, 2NF (full functional dependency), 3NF (no transitive dependency), BCNF<br>• Minimal cover algorithm; Lossless join decomposition test; Dependency preservation |
| **Module 7: Transactions & Concurrency** | Transaction Processing, ACID, Schedules, Serializability | Chapter 12 | • Transaction states; System log; Write-Ahead Logging (WAL)<br>• ACID properties (Atomicity, Consistency, Isolation, Durability)<br>• Conflict serializability & Precedence (serialization) graph testing<br>• Recoverability, cascadeless schedules, strict schedules |

