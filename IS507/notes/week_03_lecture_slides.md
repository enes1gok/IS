# Software Process Models: Agile, Scrum, and Extreme Programming (XP)

> **Course:** IS 507 — Introduction to Software Engineering (METU Informatics Institute)  
> **Lecturer:** Assoc. Prof. Dr. Özden Özcan Top  
> **Source:** Week 3 In-Class Lecture Slides (Based on slides by Ian Sommerville, XP & Scrum frameworks, and Kenneth S. Rubin's *Essential Scrum*)  
> **Companion Textbook Chapters:** [`ch02_process_models.md`](file:///Users/enesgok/Github/IS/IS507/chapters/ch02_process_models.md) & [`ch03_agile_development.md`](file:///Users/enesgok/Github/IS/IS507/chapters/ch03_agile_development.md) (Pressman 7th Ed., Ch. 2–3)  
> **Original PDF:** [`week_03_software_process_models_agile_XP_2.0.pdf`](file:///Users/enesgok/Github/IS/IS507/notes/week_03_software_process_models_agile_XP_2.0.pdf)

---

## Table of Contents
1. [The Agile Paradigm & Historical Context](#1-the-agile-paradigm--historical-context)
   - [The Shift from Heavyweight to Agile](#the-shift-from-heavyweight-to-agile)
   - [The Agile Manifesto: 4 Core Values](#the-agile-manifesto-4-core-values)
   - [The 12 Principles of Agile Software](#the-12-principles-of-agile-software)
   - [What is "Agility" & The Cost of Change Curve](#what-is-agility--the-cost-of-change)
2. [Agile vs. Plan-Driven Decision Framework](#2-agile-vs-plan-driven-decision-framework)
   - [Home Ground Comparison (Boehm & Turner)](#home-ground-comparison-boehm--turner)
   - [Technical, Human & Organizational Factors](#technical-human-and-organizational-factors)
   - [Known Challenges of Agile Development](#known-challenges-of-agile-development)
3. [The Scrum Framework](#3-the-scrum-framework)
   - [Scrum Origins & Core Mechanics](#scrum-origins--core-mechanics)
   - [Sprints, Sprint Goals & Timeboxing](#sprints-sprint-goals--timeboxing)
   - [Definition of Ready (DoR) vs. Definition of Done (DoD)](#definition-of-ready-dor-vs-definition-of-done-dod)
   - [Product Backlog Management & Grooming](#product-backlog-management--grooming)
   - [Scrum Core Roles & Responsibilities](#scrum-core-roles--responsibilities)
4. [Extreme Programming (XP)](#4-extreme-programming-xp)
   - [The Extreme Philosophy & Release Cycles](#the-extreme-philosophy--release-cycles)
   - [XP Planning: User Stories, Velocity & Iterations](#xp-planning-user-stories-velocity--iterations)
   - [XP Design: Simplicity, Spike Solutions & CRC Cards](#xp-design-simplicity-spike-solutions--crc-cards)
   - [XP Coding: Pair Programming & Collective Ownership](#xp-coding-pair-programming--collective-ownership)
   - [XP Testing: Test-First Development (TDD) & Acceptance Testing](#xp-testing-test-first-development-tdd--acceptance-testing)
   - [XP Management: Continuous Integration, 40-Hour Week & On-Site Customer](#xp-management-continuous-integration-40-hour-week--on-site-customer)
5. [Summary Matrix: Waterfall vs. Scrum vs. XP](#5-summary-matrix-waterfall-vs-scrum-vs-xp)

---

## 1. The Agile Paradigm & Historical Context

### The Shift from Heavyweight to Agile
* **Pre-1990s Era:** Process models (Waterfall, Spiral) were designed for large, critical systems (aerospace, defense, government).
  * High-overhead, plan-driven processes with extensive documentation were justified because systems had long lifespans and were maintained by rotating teams across decades.
* **The Problem:** In business, consumer, and web software, excessive process overhead crippled responsiveness.
* **The Agile Emergence:** Dissatisfaction with heavyweight 1980s/90s methods inspired Agile.
  * **Objective:** Deliver working software quickly, evolve it in short iterative cycles, eliminate unnecessary bureaucracy, and accommodate changes without prohibitive rework.

### The Agile Manifesto: 4 Core Values
Created in 2001 in Snowbird, Utah by 17 software luminaries (Kent Beck, Jeff Sutherland, Ken Schwaber, Alistair Cockburn, Martin Fowler, etc.):

| Value Statement | Clarification |
| :--- | :--- |
| **Individuals and interactions** *over* processes and tools | People and direct collaboration solve problems, not dogmatic tooling. |
| **Working software** *over* comprehensive documentation | A functioning build provides true ground truth of progress. |
| **Customer collaboration** *over* contract negotiation | Partnering with customers dynamically yields better outcomes than rigid legal scope battles. |
| **Responding to change** *over* following a plan | Embracing reality and adjusting direction beats sticking to an obsolete baseline plan. |

> *"While there is value in the items on the right, we value the items on the left more."*

---

### The 12 Principles of Agile Software
1. **Customer Satisfaction:** Highest priority is early and continuous delivery of valuable software.
2. **Welcome Changing Requirements:** Harness change for the customer's competitive advantage, even late in development.
3. **Frequent Delivery:** Deliver working software frequently, from a couple of weeks to a couple of months (shorter preferred).
4. **Daily Collaboration:** Business stakeholders and developers must work together daily throughout the project.
5. **Motivated Individuals:** Build projects around motivated people. Give them the environment, trust, and support needed.
6. **Face-to-Face Conversation:** The most efficient and effective method of conveying information to and within a development team.
7. **Working Software as Metric:** Working software is the primary measure of project progress.
8. **Sustainable Pace:** Agile processes promote sustainable development. Sponsors, developers, and users should maintain a constant pace indefinitely (avoid burnout).
9. **Technical Excellence:** Continuous attention to technical excellence and good architecture/design enhances agility.
10. **Simplicity:** The art of maximizing the amount of work **not done** is essential.
11. **Self-Organizing Teams:** The best architectures, requirements, and designs emerge from self-organizing teams.
12. **Regular Reflection:** At regular intervals, the team reflects on how to become more effective, then tunes and adjusts behavior accordingly.

---

### What is "Agility" & The Cost of Change

```mermaid
flowchart LR
    A[Effective Response to Change] --> D[Agile Capability]
    B[Effective Stakeholder Communication] --> D
    C[Drawing Customer into the Team] --> D
    E[Self-Organizing Team Control] --> D
    D --> Output([Rapid, Incremental Delivery of Business Value])
```

#### Agility and the Cost of Change Curve

```
Cost of
Change
   ^
   |                      / Heavyweight / Plan-Driven Cost Curve
   |                     /  (Exponential increase in later phases)
   |                    /
   |                   /
   |                  /
   |                 /
   |                /------------------ Flattened Agile Cost Curve
   |               /                    (Supported by automated testing, TDD,
   |              /                      continuous integration & refactoring)
   +-------------/------------------------> Project Schedule / Lifecycle
```

* In traditional plan-driven development, accommodating a change in late stages is **exponentially expensive**.
* Agile engineering practices (automated unit testing, continuous integration, refactoring, and simple design) **flatten the cost-of-change curve**, making late adaptations economically viable.

---

## 2. Agile vs. Plan-Driven Decision Framework

### Home Ground Comparison (Boehm & Turner)

```
+-----------------------------------------------------------------------------------------+
| DIMENSION             | AGILE HOME GROUND                 | PLAN-DRIVEN HOME GROUND     |
+-----------------------+-----------------------------------+-----------------------------+
| Developers            | Experienced, senior, autonomous   | Blend of junior and senior; |
|                       | developers requiring minimal rule | requires procedural guidance|
+-----------------------+-----------------------------------+-----------------------------+
| Requirements          | High turbulence, volatile,        | Low turbulence, stable,     |
|                       | unpredictable change              | predictable specifications  |
+-----------------------+-----------------------------------+-----------------------------+
| Culture               | Thrives on chaos, empowerment,    | Demands order, stability,   |
|                       | and emergent solutions            | predictability, repeatability|
+-----------------------+-----------------------------------+-----------------------------+
| Project Size          | Small to medium teams (< 15–20)   | Large, distributed systems, |
|                       | in close communication            | multi-team coordination     |
+-----------------------+-----------------------------------+-----------------------------+
| Primary Criticality   | Speed to market, user delight     | Safety-critical, life-critical|
+-----------------------+-----------------------------------+-----------------------------+
```

### Technical, Human, and Organizational Factors
* **System Type:** Systems requiring intensive pre-implementation mathematical proof, safety certification, or hard real-time timing constraints necessitate plan-driven models.
* **System Lifetime:** Systems expected to run for 20+ years require comprehensive architectural documentation for successor maintenance teams.
* **Tooling Support:** Agile methods rely on automated toolchains (automated testing frameworks, CI/CD pipelines, refactoring engines).
* **Team Distribution:** Outsourced, geographically dispersed teams with language/timezone barriers often require formal interface control documents.
* **External Regulation:** Regulatory bodies (FDA, FAA, banking regulators) mandate audited document trails as part of the safety case.

### Known Challenges of Agile Development
1. **Customer Availability Burnout:** Expecting business representatives to be continuously embedded with the engineering team is difficult in enterprise settings.
2. **Prioritization Conflicts:** Multiple competing stakeholders make ranking backlog priorities contentious.
3. **Personnel Skill Ceiling:** Agile demands self-discipline and communicative versatility that not all engineers possess.
4. **Maintenance Overhead of Simplicity:** Continuous refactoring demands relentless discipline.
5. **Contractual Clashes:** Traditional fixed-price, fixed-scope commercial procurement models directly contradict iterative, scope-flexible Agile delivery.

---

## 3. The Scrum Framework

### Scrum Origins & Core Mechanics
* **Etymology:** Coined from rugby, referring to restarting play after an infringement via a tightly coordinated team effort.
* **Creators:** Jeff Sutherland and Ken Schwaber (1993).
* **Core Premise:** Scrum is **lightweight, simple to understand, but difficult to master**. It does not prescribe minute-by-minute coding practices; rather, it provides an empirical process control framework based on transparency, inspection, and adaptation.

```mermaid
flowchart LR
    PB[(Product Backlog)] --> SP[Sprint Planning]
    SP --> SB[(Sprint Backlog)]
    SB --> Sprint[Sprint Execution: 1-4 Weeks]
    Sprint --> DS[Daily Scrum: 15 min]
    DS --> Sprint
    Sprint --> PotShip([Potentially Shippable Product Increment])
    Sprint --> SR[Sprint Review / Demo]
    SR --> Retro[Sprint Retrospective]
    Retro -. Continuous Improvement .-> SP
```

---

### Sprints, Sprint Goals & Timeboxing
* **Sprint Characteristics:**
  * **Time-boxed:** Fixed duration, typically 1 to 4 weeks (consistent cadence across all sprints).
  * **Sprint Goal:** A clear, unified business objective (e.g., *"Support initial PDF report generation"*).
  * **Goal Invariance:** Once a sprint begins, **no changes are permitted that compromise or alter the Sprint Goal**.
  * Terminates only if the goal becomes obsolete (decided exclusively by the Product Owner).

### Definition of Ready (DoR) vs. Definition of Done (DoD)

```
+------------------------------------------------------------------------------------------+
| DEFINITION OF READY (DoR)                 | DEFINITION OF DONE (DoD)                     |
+-------------------------------------------+----------------------------------------------+
| • Applied BEFORE a PBI enters a Sprint    | • Applied BEFORE declaring a PBI complete    |
| • PBI is clear, estimated, testable, and  | • PBI is coded, reviewed, unit tested,      |
|   free of external blockers               |   integrated, documented, and deployable     |
| • Prevents premature commitments         | • Guarantees shippable product quality       |
+-------------------------------------------+----------------------------------------------+
```

### Product Backlog Management & Grooming
* **Product Backlog Items (PBIs):** User stories, technical spikes, defects, and non-functional requirements prioritized by business value.
* **Backlog Grooming / Refinement:**
  * Three core activities: **creating & elaborating details**, **estimating effort**, and **re-prioritizing**.
  * **Time Allocation Rule:** Development teams should allocate up to **10% of their time** in each sprint to assist the Product Owner with grooming future PBIs.

---

### Scrum Core Roles & Responsibilities

```mermaid
classDiagram
    class ProductOwner {
        +Represents Business & Customer
        +Owns & Prioritizes Product Backlog
        +Defines Release Goals & Budget
        +Accepts or Rejects Work
    }
    class ScrumMaster {
        +Servant Leader & Agile Coach
        +Protects Team from Distractions
        +Removes Blockers & Impediments
        +Facilitates Scrum Ceremonies
    }
    class DevelopmentTeam {
        +Cross-Functional & Self-Organizing
        +Estimates Story Points & Tasks
        +Designs, Builds, Tests, Integrates
        +Decides HOW Work Gets Done
    }
```

1. **Product Owner (PO):**
   * The single, empowered point of leadership for the product.
   * Maximizes product value; owns ROI and product roadmap.
2. **Scrum Master (SM):**
   * A servant leader ensuring the team understands and follows Scrum principles.
   * Shields the team from external interruptions and eradicates organizational impediments.
3. **Development Team:**
   * A cross-functional group (developers, QA, designers, architects) with all necessary skills to produce a working increment.
   * Self-organizing: no one (not even the Scrum Master or PO) tells the team *how* to convert backlog items into working software.

---

## 4. Extreme Programming (XP)

### The Extreme Philosophy & Release Cycles
* Created by **Kent Beck** (1996) on the Chrysler Comprehensive Compensation system.
* **Why "Extreme"?** It takes recognized software engineering best practices and pushes them to extreme levels:
  * If code reviews are good, review code constantly $\rightarrow$ **Pair Programming**.
  * If testing is good, test continuously before writing code $\rightarrow$ **Test-Driven Development (TDD)**.
  * If design simplicity is good, keep architecture minimal for current stories $\rightarrow$ **Simple Design & Refactoring**.
  * If integration is good, integrate multiple times daily $\rightarrow$ **Continuous Integration**.

```mermaid
flowchart TD
    Stories[User Stories on Story Cards] --> ReleasePlan[Release Planning]
    ReleasePlan --> IterationPlan[Iteration Planning: 1-2 Weeks]
    IterationPlan --> Tasks[Programming Tasks]
    Tasks --> TDD[Write Unit Tests First]
    TDD --> PairProg[Pair Programming Construction]
    PairProg --> CI[Continuous Integration & Automated Test Suite]
    CI --> Shippable[Working Software Increment]
    Shippable --> Acceptance[Customer Acceptance Tests]
```

---

### XP Planning: User Stories, Velocity & Iterations
* **User Stories:**
  * Concise scenarios written on index cards describing business value from an end-user perspective.
  * Formula: *"As a [user], I want [feature] so that [business benefit]."*
* **Project Velocity:**
  * The actual number of story points or task-days completed during the previous iteration.
  * Used as an objective boundary to prevent overbooking future iterations.
* **Customer Selection:**
  * Customers select user stories from the release plan whose total estimate does not exceed the demonstrated team velocity.

---

### XP Design: Simplicity, Spike Solutions & CRC Cards
* **Keep It Simple Principle (YAGNI — You Aren't Gonna Need It):**
  * Never add functionality based on anticipated future requirements. Focus strictly on today's user story.
* **Spike Solutions:**
  * A throwaway, exploratory prototype implemented to resolve a difficult design, architectural, or algorithmic unknown before estimating or committing to a story.
* **CRC Cards (Class-Responsibility-Collaboration):**
  * Physical index cards used in group design sessions to model object-oriented architectures:
    * *Class Name* at top
    * *Responsibilities* on the left column
    * *Collaborators* (interacting classes) on the right column

---

### XP Coding: Pair Programming & Collective Ownership
* **Pair Programming Mechanics:**
  * Two programmers collaborate at one workstation on a single display and keyboard.
  * **Driver:** Actively writes code, focusing on syntax and local implementation.
  * **Navigator / Observer:** Reviews code in real-time, spots defects, anticipates edge cases, and thinks strategically about architectural alignment.
  * Roles rotate frequently throughout the day; pairing partners swap dynamically.
* **Proven Advantages:**
  * Serves as continuous, informal peer review.
  * Broadens knowledge dissemination across the entire team, reducing **bus factor** risk.
  * Evidence shows two programmers pairing achieve comparable or superior throughput with significantly fewer defects than two working in isolation.
* **Collective Ownership:**
  * No individual "owns" a file or module. Any developer can modify, improve, or refactor any line of code anywhere in the repository at any time.

---

### XP Testing: Test-First Development (TDD) & Acceptance Testing

```mermaid
flowchart LR
    A[Write Automated Test] --> B[Run Test: FAILS (Red)]
    B --> C[Write Minimal Production Code]
    C --> D[Run Test: PASSES (Green)]
    D --> E[Refactor Code for Simplicity]
    E --> A
```

* **Test-First Development (TDD):**
  * Writing unit tests *before* writing code forces developers to clarify requirements and module interface contracts up front.
  * Tests are executable automated programs (e.g., JUnit), not static test checklists.
* **Regression Protection:**
  * All unit tests must pass before code can be checked into the main trunk.
* **Customer Acceptance Testing:**
  * Acceptance tests are specified by the customer to validate customer-visible behavior. The team publishes pass/fail metrics openly.

---

### XP Management: Continuous Integration, 40-Hour Week & On-Site Customer
* **Continuous Integration (CI):**
  * Code is integrated, compiled, and verified against the comprehensive test suite multiple times a day. Only one pair integrates at a time to prevent branch divergence.
* **40-Hour Sustainable Pace:**
  * Working overtime is considered a structural management failure. Fatigued engineers produce defective code; sustainable pace maintains mental sharpness and long-term delivery velocity.
* **On-Site Customer:**
  * A full-time business customer is embedded directly with the development team to resolve disputes, clarify user stories, and provide real-time acceptance feedback.
* **Coding Standards:**
  * Universal coding conventions are strictly enforced to enable frictionless collective code ownership and refactoring.

---

## 5. Summary Matrix: Waterfall vs. Scrum vs. XP

| Feature | Classic Waterfall | Scrum | Extreme Programming (XP) |
| :--- | :--- | :--- | :--- |
| **Primary Focus** | Predictable planning & compliance | Project management & team agility | Engineering practices & code craftsmanship |
| **Iteration Length** | Single linear pass (months/years) | Sprints (1 to 4 weeks) | Iterations (1 to 2 weeks) |
| **Requirements Scope** | Frozen upfront in SRS | Prioritized in Product Backlog | User stories prioritized by customer |
| **Change Policy** | Formal Change Control Board (CCB) | Changes allowed between sprints | Changes welcomed; stories swapped via velocity |
| **Testing Approach** | Late phase following coding | Defined in DoD; sprint-by-sprint | Test-First (TDD) + Customer Acceptance Tests |
| **Code Ownership** | Component / module assigned | Team accountability | 100% Collective Code Ownership |
| **Documentation** | Heavyweight, phase-gated | Minimal; Backlog & DoD | Self-documenting code, automated tests, User Stories |
| **Customer Role** | Involved at start (SRS) & end (UAT)| Embedded Product Owner | Dedicated, full-time On-Site Customer |

---

> [!NOTE]
> **Key Study Alert:** In-class quizzes and the **Midterm Exam (Nov 28)** in IS 507 heavily test the differences between Scrum roles (PO vs SM vs Dev Team), XP engineering practices (Pair Programming, TDD, Spike Solutions, Refactoring), and scenario-based selection of Agile vs. Plan-driven models.  
> See the dedicated guide: 🔗 **[`midterm_scenario_questions_guide.md`](file:///Users/enesgok/Github/IS/IS507/exams/midterm_scenario_questions_guide.md)**.

