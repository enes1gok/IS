# IS 507 Midterm Exam Master Guide: Scenario-Based Process Model Selection

> **Course:** IS 507 — Introduction to Software Engineering (METU Informatics Institute)  
> **Target Assessment:** Midterm Examination (30% of total grade) — **November 28th**  
> **Instructor Directive:** *"I will ask scenario questions like: 'What kind of model is proper for this scenario?'"*  
> **Related Notes:** [`week_02_lecture_slides.md`](file:///Users/enesgok/Github/IS/IS507/notes/week_02_lecture_slides.md), [`week_03_lecture_slides.md`](file:///Users/enesgok/Github/IS/IS507/notes/week_03_lecture_slides.md), and [`ch02_process_models.md`](file:///Users/enesgok/Github/IS/IS507/chapters/ch02_process_models.md)

---

## Table of Contents
1. [The Midterm Scenario Evaluation Framework](#1-the-midterm-scenario-evaluation-framework)
2. [The Six-Axis Decision Matrix](#2-the-six-axis-decision-matrix)
3. [Visual Decision Flowchart](#3-visual-decision-flowchart)
4. [Master Answer Template (How to Score Full Marks)](#4-master-answer-template-how-to-score-full-marks)
5. [8 High-Yield Exam Scenarios with Model Answers](#5-8-high-yield-exam-scenarios-with-model-answers)
   - [Scenario 1: Commercial Avionics Flight Control System](#scenario-1-commercial-avionics-flight-control-system)
   - [Scenario 2: Fast-Moving FinTech Consumer Mobile App](#scenario-2-fast-moving-fintech-consumer-mobile-app)
   - [Scenario 3: Hospital Information System with Novel Tele-Health Portal](#scenario-3-hospital-information-system-with-novel-tele-health-portal)
   - [Scenario 4: E-Commerce Platform with Immediate Need for Core Checkout](#scenario-4-e-commerce-platform-with-immediate-need-for-core-checkout)
   - [Scenario 5: Multi-Million Dollar Deep-Space Sensor with Unproven Hardware](#scenario-5-multi-million-dollar-deep-space-sensor-with-unproven-hardware)
   - [Scenario 6: Fixed-Price Enterprise Contract with Ambiguous User Workflows](#scenario-6-fixed-price-enterprise-contract-with-ambiguous-user-workflows)
   - [Scenario 7: Embedded Firmware for a Safety-Critical Drug Infusion Pump](#scenario-7-embedded-firmware-for-a-safety-critical-drug-infusion-pump)
   - [Scenario 8: Autonomous Warehouse Fleet with Dynamic Routing Requirements](#scenario-8-autonomous-warehouse-fleet-with-dynamic-routing-requirements)
6. [Top Midterm "Traps" & Gotchas](#6-top-midterm-traps--gotchas)

---

## 1. The Midterm Scenario Evaluation Framework

**Lecturer guidance reported by the student on October 21, 2026:** Scenarios describe risks, documentation requirements, time limits, and delivery conditions. Select the best-fitting software process model and explain your reason **without repeating the question**. Use this format in future quizzes, practice sessions, and midterm preparation whenever process models are in scope.

Analyze the decisive constraints privately, then write the model choice and its causal justification. Explain what the model does and why that addresses the project's needs. Do not open with a summary of the scenario. Discuss an alternative or hybrid only when it helps resolve competing constraints or the question requests it.

The examples below are extended study analyses, not the required exam-answer length. Their attribute lists are analysis aids; do not copy that structure into a short answer. The suggested answer style and practice feedback here are not an official marking scheme.

---

## 2. The Six-Axis Decision Matrix

When analyzing any midterm exam prompt, evaluate the scenario across these six orthogonal axes:

| Evaluation Axis | Plan-Driven Indicators (Waterfall / V-Model / Cleanroom) | Risk / Evolutionary Indicators (Spiral / Prototyping) | Agile Indicators (Scrum / XP / Incremental) |
| :--- | :--- | :--- | :--- |
| **1. Requirements Stability** | Fixed, well-understood, verifiable upfront, rarely changes | High ambiguity, exploratory, domain unknowns | Volatile, emergent, frequent customer pivots |
| **2. Technical & Project Risk** | Low technical risk, proven architecture, standard technology | **Severe technical risk**, novel algorithms, unproven hardware | Schedule risk, competitive market pressure, user adoption risk |
| **3. Criticality & Reliability** | High integrity, formal verification, safety/life-critical | High financial, mission, or schedule exposure | Business critical, rapid user feedback prioritized |
| **4. Customer Involvement** | Formal milestone sign-offs (IEEE 12207 reviews) | Consulted at phase boundaries & risk reviews | **Continuous / Daily collaboration**, on-site customer, Product Owner |
| **5. Team Dynamics & Size** | Large, distributed, contractually bound, mixed skill levels | Multidisciplinary teams guided by experienced risk analysts | Small (< 12), co-located or tightly coordinated, senior, autonomous |
| **6. Regulatory / Governance** | Heavy documentation audit trails (FDA, FAA, ISO 12207) | Structured gate reviews per spiral cycle | Lightweight documentation, automated test suites serve as proof |

---

## 3. Visual Decision Flowchart

```mermaid
flowchart TD
    Start([Read Midterm Scenario]) --> Q1{Are requirements well-understood & stable upfront?}

    %% Branch: Stable Requirements
    Q1 -- YES --> Q2{Is it safety-critical, life-critical, or heavily regulated?}
    Q2 -- YES --> Q3{Is near-zero defect density mathematically required?}
    Q3 -- YES --> Cleanroom[Cleanroom Software Engineering\nDefect prevention, formal proofs, SQC]
    Q3 -- NO --> VModel[V-Model\nShift-left testing, verification gates]
    Q2 -- NO --> Q4{Is there a compelling need for early partial market release?}
    Q4 -- YES --> IncModel[Incremental Model\nPre-planned functional releases, core product first]
    Q4 -- NO --> Waterfall[Classic Waterfall\nDocument-driven, linear, gated sign-offs]

    %% Branch: Volatile / Unknown Requirements
    Q1 -- NO --> Q5{Is technical / financial risk severe with unproven tech?}
    Q5 -- YES --> Spiral[Boehm's Spiral Model\nExplicit risk assessment, multi-cycle prototyping]
    Q5 -- NO --> Q6{Is the primary unknown the UI/UX or user workflow?}
    Q6 -- YES --> Proto[Throwaway Prototyping\nBuild once to learn, discard, then build real system]
    Q6 -- NO --> Q7{Is there an available customer and high focus on code craft?}
    Q7 -- XP --> XPModel[Extreme Programming - XP\nTDD, Pair Programming, Continuous Integration]
    Q7 -- Scrum --> ScrumModel[Scrum\nTime-boxed Sprints, Product Backlog, PO / SM]
    Q7 -- Subsystems Differ --> Hybrid[Hybrid Model\ne.g., Waterfall for core DB + Agile for frontend]
```

---

## 4. Master Answer Template (How to Score Full Marks)

### Concise Answer Pattern

> **[Model name].** Its **[specific mechanism]** addresses **[decisive constraint]** by **[explain the effect]**. **[A second mechanism or relevant tradeoff, if needed].**

Aim for 2–4 focused sentences in practice unless the question specifies another length. This is a study recommendation, not a reported lecturer word limit or a guarantee of full marks.

**Example — early working delivery, with remaining features allowed later:**

> **Incremental model.** Prioritizing a usable core release lets the team deliver essential functions by the first deadline while scheduling optional features in later increments. Each increment still includes the necessary testing and documentation.

**Example — costly uncertainty about technical feasibility:**

> **Spiral model.** Each cycle evaluates the highest-impact risks and uses experiments or prototypes to reduce uncertainty before further investment. Review points support changing direction or stopping if feasibility cannot be demonstrated.

### Reasoning Checklist

- **Risk:** Is the main issue technical feasibility, uncertain requirements, or delivery planning? Explain how the chosen model addresses that particular risk.
- **Documentation:** Are specifications, traceability, or signed approvals required? Explain how these work products fit the process; documentation alone does not determine the model.
- **Time limit:** Can scope be prioritized, or must the complete system be delivered at once? No process model makes an infeasible deadline feasible by itself.
- **Delivery conditions:** Distinguish a disposable prototype, usable functional increments, and one complete accepted handover. A prototype is not automatically a production release.
- **Competing constraints:** Choose the best fit across the conditions, rather than treating one keyword as a rule. Agile can include required documentation; risk management and verification can be combined with iterative delivery.

For questions to attempt before seeing solutions, use the [scenario practice set](../quizzes/process_model_scenario_practice.md).

---

## 5. 8 High-Yield Exam Scenarios with Model Answers

---

### Scenario 1: Commercial Avionics Flight Control System
**Prompt:**  
*A defense and aerospace contractor is commissioned by a civil aviation authority to build next-generation autopilot flight control software for a commercial airliner. The aerodynamic flight laws and hardware interfaces are thoroughly specified and mathematically defined. The system is subject to stringent FAA / EASA regulatory certification where every functional requirement must have demonstrable verification artifacts before deployment. Failure of the software can lead to loss of life.*

#### Model Answer:
1. **Project Attributes:**
   * Requirements: Completely defined, mathematically stable, highly detailed upfront.
   * Criticality: Life-critical (DO-178C Level A safety compliance required).
   * Governance: Heavy regulatory scrutiny; strict verification audits.
2. **Disqualified Models:**
   * *Agile / XP / Scrum:* Disqualified because emergent requirements, informal documentation, and ongoing scope refactoring violate FAA certification standards.
   * *Evolutionary / Prototyping:* Unsuitable because building throwaway versions without full formal verification creates safety hazards.
3. **Recommended Model:** **The V-Model** (or a **V-Model / Cleanroom Hybrid**).
4. **Justification:**
   * The V-Model establishes explicit, bidirectional traceability between requirements and verification activities *before* coding begins.
   * System requirements map directly to Acceptance/Flight Testing; Architectural Design maps to Integration Testing; Detailed Component Design maps to Unit Verification.
   * Shift-left test design ensures that safety cases and test harnesses are engineered during the specification phase, directly satisfying certification mandates.

---

### Scenario 2: Fast-Moving FinTech Consumer Mobile App
**Prompt:**  
*A financial technology startup with 8 senior full-stack developers is launching a novel peer-to-peer micro-investing mobile app. The founders have a broad vision, but exact user interaction flows, gamification features, and social sharing mechanics are speculative and must evolve based on beta user feedback. The company has 4 months of seed runway to demonstrate product-market fit and active weekly user engagement to venture capital investors.*

#### Model Answer:
1. **Project Attributes:**
   * Requirements: Highly volatile, emergent, market-driven.
   * Team: Small (8 developers), highly experienced, co-located.
   * Criticality: Time-to-market and user adoption are paramount; schedule runway is short (4 months).
2. **Disqualified Models:**
   * *Waterfall / V-Model:* Disqualified because spending 2–3 months on exhaustive upfront specifications would exhaust runway without validating user adoption. Late delivery would mean company bankruptcy.
   * *Cleanroom:* Disqualified due to massive mathematical overhead and zero flexibility for changing requirements.
3. **Recommended Model:** **Scrum** or **Extreme Programming (XP)** (Agile Methodology).
4. **Justification:**
   * Time-boxed 2-week Sprints ensure working, potentially shippable mobile builds are deployed rapidly to TestFlight/Beta testers.
   * The Product Owner continuously prioritizes the Product Backlog based on actual user engagement metrics.
   * XP practices (Continuous Integration, Test-Driven Development) prevent codebase degradation as features pivot rapidly.

---

### Scenario 3: Hospital Information System with Novel Tele-Health Portal
**Prompt:**  
*A regional healthcare provider is overhauling its hospital enterprise infrastructure. The system consists of two major components: (1) A core electronic medical records (EMR) and billing backend that must strictly comply with national healthcare data laws, international HL7/FHIR data standards, and legacy database schemas; and (2) An innovative AI-driven tele-health triage portal for patients where user experience, accessibility, and symptom-checking flows are largely experimental.*

#### Model Answer:
1. **Project Attributes:**
   * System Architecture: Heterogeneous / Multi-subsystem enterprise system.
   * Subsystem 1 (EMR/Billing): Stable requirements, heavy regulatory compliance (HIPAA), strict schema constraints.
   * Subsystem 2 (Tele-Health Portal): High ambiguity, novel user workflows, rapid iteration needed.
2. **Disqualified Models:**
   * *Uniform Waterfall:* Would stifle innovation and user-centric discovery on the tele-health portal.
   * *Uniform Scrum / Agile:* High risk of failing formal HIPAA audit and data integrity compliance on the EMR billing backend.
3. **Recommended Model:** **Hybrid Process Model**:
   * **Subsystem 1 (Backend EMR & Billing):** **Waterfall or V-Model** — Document-driven, systematic specification, gated compliance sign-offs, and exhaustive verification against HL7/FHIR standards.
   * **Subsystem 2 (Tele-Health Patient Portal):** **Evolutionary Model / Scrum** — Iterative releases, rapid stakeholder feedback, and UI experimentation layered on top of stable backend APIs.
4. **Justification:**
   * Pressman and Sommerville emphasize that large systems are comprised of diverse subsystems. Applying the same process model across fundamentally different risk profiles is a major engineering anti-pattern.

---

### Scenario 4: E-Commerce Platform with Immediate Need for Core Checkout
**Prompt:**  
*A retail corporation needs to launch a new e-commerce storefront before the upcoming holiday shopping season (3 months away). The executive team insists that customers MUST be able to search the catalog, add items to a cart, and securely check out with credit cards by November 1st. Advanced secondary capabilities (personalized AI recommendations, loyalty rewards programs, multi-currency wallets, and third-party vendor fulfillment) are already specified and planned, but cannot delay the critical holiday launch.*

#### Model Answer:
1. **Project Attributes:**
   * Requirements: Overall scope is well understood, but hard calendar constraints preclude a single "Big Bang" delivery.
   * Business Urgency: Non-negotiable core revenue path needed immediately; secondary features can follow.
2. **Disqualified Models:**
   * *Classic Waterfall:* Disqualified because all phases (including non-essential features) must complete before any working software is deployed, missing the holiday shopping window.
   * *Code-and-Fix:* Catastrophic failure risk for financial transactions and security.
3. **Recommended Model:** **The Incremental Model**.
4. **Justification:**
   * Scope is partitioned into prioritized, pre-planned increments:
     * **Increment #1 (Core Product - Delivered Month 2):** Catalog search, shopping cart, and secure checkout. Meets the holiday deadline.
     * **Increment #2 (Month 4):** Loyalty rewards and multi-currency support.
     * **Increment #3 (Month 6):** AI recommendations and vendor fulfillment.
   * Once Increment 1 commences, its scope is frozen, ensuring on-time delivery while subsequent increments evolve safely.

---

### Scenario 5: Multi-Million Dollar Deep-Space Sensor with Unproven Hardware
**Prompt:**  
*A space agency is developing autonomous navigation software for an interplanetary probe. The software relies on an experimental deep-space optical sensor that has never been flown in space. There are critical technical unknowns regarding radiation tolerance, sensor noise, optical distortion, and CPU thermal throttling under vacuum. Total mission budget exceeds \$300 million, and a technical miscalculation could destroy the spacecraft.*

#### Model Answer:
1. **Project Attributes:**
   * Technical Risk: **Extreme / Critical**. Novel, unproven sensor physics and hardware constraints.
   * Financial Impact: Catastrophic mission failure (\$300M loss).
   * Requirements: Core objective is known, but implementation alternatives and technical constraints are deeply uncertain.
2. **Disqualified Models:**
   * *Waterfall:* Disqualified because unvalidated hardware assumptions would remain untested until system integration, causing catastrophic late-stage failure.
   * *Standard Scrum:* Disqualified because two-week software sprints cannot resolve deep physical/optical hardware engineering unknowns without structured risk modeling.
3. **Recommended Model:** **Boehm's Spiral Model**.
4. **Justification:**
   * The Spiral Model is explicitly **risk-driven**. Each loop around the spiral focuses on the highest-risk technical unknown.
   * **Quadrant 2 (Risk Assessment & Reduction):** Mandates prototyping, sensor simulation, optical bench-testing, and radiation benchmarks to systematically drive down technical risk *before* committing capital to the next phase.
   * Radial dimension tracks cumulative expenditure; angular dimension tracks risk resolution. If the sensor proves unfeasible in Loop 1, the mission can pivot without wasting \$300M.

---

### Scenario 6: Fixed-Price Enterprise Contract with Ambiguous User Workflows
**Prompt:**  
*A municipal government issues a tender to build a citizen complaints and permits portal. The procurement laws strictly require a **fixed-price, legally binding contract** with a clear scope before awarding the project. However, interviews with city department heads reveal that they have vague, conflicting ideas about how permit applications should actually be routed and approved.*

#### Model Answer:
1. **Project Attributes:**
   * Commercial Constraint: Fixed-price contract mandated by municipal procurement regulations.
   * Requirements Maturity: Ambiguous, conflicting stakeholder expectations.
2. **Disqualified Models:**
   * *Pure Agile:* City procurement cannot sign a contract with open-ended scope and emergent billing.
   * *Pure Waterfall:* Committing to a fixed specification immediately will result in building the wrong system, causing massive disputes and rework during delivery.
3. **Recommended Model:** **Phased Throwaway Prototyping followed by Waterfall / Incremental Delivery**.
4. **Justification:**
   * **Phase 1 (Discovery & Throwaway Prototyping):** Build quick, interactive UI mockups and throwaway prototypes with department heads. The prototype serves as an elicitation tool to resolve ambiguities and reach consensus.
   * **Phase 2 (Formal Specification & Contract Award):** Once workflows are clarified via the prototype, write a rigorous, unambiguous SRS and sign the fixed-price contract.
   * **Phase 3 (Implementation):** Build the production system using Waterfall or the Incremental Model, ensuring full contractual compliance and maintainability.

---

### Scenario 7: Embedded Firmware for a Safety-Critical Drug Infusion Pump
**Prompt:**  
*A biomedical company is developing the embedded micro-controller firmware for a patient-controlled intravenous morphine infusion pump. The pump regulates dosage volume, bolus lockout intervals, and anti-tamper sensors. An overdose will cause patient death; an underdose causes severe medical trauma. The algorithms are compact (< 15,000 lines of C/Ada), requirements are mathematically specified, and testing alone is deemed insufficient to prove zero-defect safety.*

#### Model Answer:
1. **Project Attributes:**
   * Codebase: Compact, safety-critical, bounded domain.
   * Defect Tolerance: **Zero defect tolerance** (life-critical).
   * Requirements: Fixed, mathematically certifiable.
2. **Disqualified Models:**
   * *Agile / XP:* Developer-driven debugging and unit tests cannot mathematically certify absence of concurrency race conditions or dosage faults.
   * *Evolutionary:* Shipping early buggy versions to "see how users react" is illegal and unethical in medical devices.
3. **Recommended Model:** **Cleanroom Software Engineering**.
4. **Justification:**
   * Cleanroom replaces developer debugging with **mathematical defect prevention**.
   * Functional specifications and state-box designs are converted into formal mathematical proofs of correctness.
   * Software is not debugged by developers; it is proven correct logically.
   * Independent quality teams perform **Statistical Quality Control (SQC)** using randomized operational profiles to certify Mean Time To Failure (MTTF) to an exact mathematical confidence interval.

---

### Scenario 8: Autonomous Warehouse Fleet with Dynamic Routing Requirements
**Prompt:**  
*A logistics giant has a co-located team of 10 experienced software engineers developing fleet coordination software for 200 automated guided vehicles (AGVs) in a major fulfillment center. Requirements for warehouse path optimization, battery recharging stations, and congestion avoidance are modified weekly based on facility expansion. High code craftsmanship, rapid bug resolution, and high automated test coverage are paramount.*

#### Model Answer:
1. **Project Attributes:**
   * Requirements: High volatility, weekly algorithm adjustments.
   * Team: Small (10 engineers), co-located, highly skilled.
   * Engineering Focus: High technical quality, automated regression suites, zero regression tolerance.
2. **Disqualified Models:**
   * *Waterfall:* Incapable of accommodating weekly adjustments to warehouse layout and path algorithms.
   * *Cleanroom:* Far too slow and rigid for weekly functional adjustments.
3. **Recommended Model:** **Extreme Programming (XP)**.
4. **Justification:**
   * **Test-Driven Development (TDD):** Writing automated unit tests before routing code guarantees that newly added route optimizations never break existing collision-avoidance logic.
   * **Pair Programming:** Ensures that complex multi-vehicle pathing algorithms are co-designed and continuously reviewed by two pairs of eyes, eliminating bugs in real time.
   * **Continuous Integration & 100% Automated Testing:** The entire fleet navigation test harness runs multiple times daily.
   * **Refactoring:** Allows algorithmic improvements without changing external system behavior.

---

## 6. Top Midterm "Traps" & Gotchas

Be alert to these common pitfalls that cost students marks on IS 507 exams:

| The Trap | Why It Is a Mistake | The Correct Graduate Insight |
| :--- | :--- | :--- |
| **"Agile has no documentation"** | False. Agile values working software *over* comprehensive documentation, but still produces essential architecture and user stories. | Agile avoids *unnecessary overhead*; it does not eliminate documentation where required for compliance or operations. |
| **"Prototypes can just be released as Version 1.0"** | Fatal mistake in rapid prototyping. | Prototypes take shortcuts with security, error handling, and performance. They **must be thrown away** unless built within a formal evolutionary framework. |
| **"Waterfall is obsolete and never used"** | False. In regulated, stable, contractually fixed domains, Waterfall/V-Model remains an industry standard. | Choose Waterfall when requirements are stable, interfaces fixed, and compliance audits mandated. |
| **"Spiral Model is just an Agile sprint"** | False. Spiral is explicitly **risk-driven**, not velocity-driven. | Spiral loops revolve around risk reduction (benchmarks, prototypes, cost-benefit analysis) and apply across the entire multi-year lifecycle. |
| **"One project = One model"** | Real enterprise systems have disparate subsystems. | Always consider **Hybrid Process Models** (e.g., Waterfall for the core accounting backend + Scrum for the mobile app). |
