# IS 507 — Mastery Blueprint: Use Case Modeling & Actor-Goal Analysis
**Course:** IS 507 (Introduction to Software Engineering) — METU Informatics Institute  
**Week / Topic:** Week 06 — Requirements Elicitation & Analysis: Use Cases, Actors, and System Modeling  
**Date:** Monday, 09 November 2026 (In-Class Quiz Preparation)  
**Primary References:** Pressman (7th Ed., Ch. 5 & 6 / Ch. 11), Cockburn (*Writing Effective Use Cases*), Week 06 Lecture Slides.

---

## 1. Whole-Lecture Big Picture & Disciplined Foundation

In software engineering requirements analysis, **Use Case Modeling** bridges informal stakeholder wishes and formal system architecture. 
A Use Case is **not fundamentally a diagram**; it is a **textual story** describing how an external actor interacts with the System Under Discussion (SuD) to achieve an **observable, business-valuable goal**.

```mermaid
flowchart TD
    subgraph ProblemDomain["External Problem Domain"]
        PA["Primary Actor\n(Has user goal; initiates)"]
        SA["Supporting / Secondary Actor\n(Provides service to SuD)"]
        OA["Offstage Actor\n(Passive stake / regulatory)"]
    end

    subgraph SystemBoundary["System Under Discussion (SuD Boundary)"]
        direction TB
        UC_Base["User-Goal Use Case\n(Elementary Business Process - EBP)"]
        UC_Inc["Included Subfunction\n(Shared / mandatory logic)"]
        UC_Ext["Extending Behavior\n(Optional / conditional branch)"]
        UC_Gen["Parent / Specialized Use Case\n(Generalization)"]

        UC_Base -. "«include» (points to target)" .-> UC_Inc
        UC_Ext -. "«extend» (points to base!)" .-> UC_Base
        UC_Gen -- "Generalization (hollow arrow to parent)" --> UC_Base
    end

    PA ---|"Association (initiates)"| UC_Base
    UC_Base ---|"Association (uses service)"| SA
    OA -.-|"Interests monitored in template"| UC_Base
```

---

## 2. Mastery Knowledge Inventory

### A. The Actor Hierarchy
An **Actor** is an external entity with behavior that interacts directly with the SuD. An actor represents a **role**, not a specific person.
1. **Primary Actor:** Initiates the interaction to achieve a specific personal or business goal (e.g., `Cashier`, `Patient`, `GP`, `Registered Customer`).
2. **Supporting (Secondary) Actor:** Provides a service or data to the SuD to enable completion of a use case (e.g., `Payment Authorization Service`, `Remote Diagnosis Agent (RDA)`, `Citizens Records Office`).
3. **Offstage Actor:** Does not interact directly with the system, but has a vested interest in the behavior or outcome (e.g., `Ministry of Health`, `Tax Authority`, `Pharmacy Stocks`).
4. **Non-Actors (Exam Traps!):**
   - The system itself (`SuD`) (e.g., the ATM, the Patient Access System).
   - Internal hardware/components (e.g., ATM card reader, front panel, internal email sender).
   - Passive data carriers (e.g., ATM card, paper receipt, account number).

---

### B. Use Case Scoping & The EBP Rule
A Use Case must correspond to an **Elementary Business Process (EBP)**:
> *"A task performed by one person in one place at one time, in response to a business event, which adds measurable business value and leaves the data in a consistent state."* (Typically 2–20 minutes).

#### ⚠️ High-Frequency Exam Trap: Use Case vs. Internal Task
The lecturer frequently tests whether you can filter out internal system tasks:
- **Valid Use Cases:** `Process Sale`, `Make GP Appointment`, `Prescribe Drugs`, `View Test Results`.
- **NOT Use Cases (Internal Tasks / Steps):**
  - `Send notification email` (internal side effect)
  - `Authenticate users` (subfunction / internal security mechanism)
  - `Send statistics` (subsequent reporting task performed by an external agent)
  - `Connect to RDA` (technical protocol step)
  - `Enter amount` / `Enter PIN` (simple input steps)

---

### C. Relationship Mechanics & Directionality
1. **Association (Solid line):** Connects an Actor to a Use Case. No arrow is needed (or an open arrow showing who initiates).
2. **`«include»`:**
   - **Meaning:** Base use case *unconditionally* requires the behavior of the included use case to complete. Used to factor out common/duplicate behavior.
   - **Arrow:** Dashed arrow pointing **from Base to Included** (`Base` $\xrightarrow{\ll include \gg}$ `Included`).
3. **`«extend»`:**
   - **Meaning:** Adds *optional, conditional* behavior to a complete base use case without altering the base use case's text.
   - **Components:** Requires an **Extension Point** and a **Trigger/Condition**.
   - **Arrow:** Dashed arrow pointing **from Extending Use Case to Base Use Case** (`Extending` $\xrightarrow{\ll extend \gg}$ `Base`).
4. **Generalization (Solid line with hollow triangle):**
   - "Is-a-kind-of" relationship. Points from the specialized child to the general parent (`Child` $\longrightarrow$ `Parent`). Applicable to both Actors and Use Cases.

---

## 3. Sequential 5-Unit Learning Plan

- **Unit 1:** Scenario Extraction & Actor Taxonomy (Primary, Supporting, Offstage vs. Non-Actors).
- **Unit 2:** Scoping Use Cases via EBP (Differentiating true goals from low-level tasks and implementation details).
- **Unit 3:** Relationship Architecture (`«include»`, `«extend»`, Generalization, and Arrow Directionality).
- **Unit 4:** Use Case Elaboration & Templates (Casual vs. Fully Dressed: Preconditions, Happy Path, Extension Scenarios).
- **Unit 5:** End-to-End Simulation & Lecturer-Style Exam Defense (Synthesizing real-world scenarios under timed quiz conditions).
