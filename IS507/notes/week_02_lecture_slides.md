# Software Process Models

> **Course:** IS 507 — Introduction to Software Engineering (METU Informatics Institute)  
> **Lecturer:** Assoc. Prof. Dr. Özden Özcan Top  
> **Source:** Week 2 In-Class Lecture Slides (Based on slides by Ian Sommerville & Roger S. Pressman)  
> **Companion Textbook Chapter:** [`ch02_process_models.md`](file:///Users/enesgok/Github/IS/IS507/chapters/ch02_process_models.md) (Pressman 7th Ed., Ch. 2)  
> **Original PDF:** [`week_02_software_process_models.pdf`](file:///Users/enesgok/Github/IS/IS507/notes/week_02_software_process_models.pdf)

---

## Table of Contents
1. [Foundations of Software Processes](#1-foundations-of-software-processes)
   - [What is a Process?](#what-is-a-process)
   - [The Software Process Lifecycle](#the-software-process-lifecycle)
   - [ISO/IEC 12207 International Standard](#isoiec-12207-software-life-cycle-processes)
   - [Core Generic Process Activities](#core-generic-process-activities)
2. [Detailed Software Development Phases & Deliverables](#2-detailed-software-development-phases--deliverables)
   - [Requirements Analysis & Specification (SRS)](#requirements-analysis--specification)
   - [Software Design & Design Principles](#software-design)
   - [Implementation & Code Quality Attributes](#implementation)
   - [Testing & Integration (V&V, Metrics)](#testing-and-integration)
   - [Software Maintenance & Evolution (Types)](#maintenance)
3. [Software Process Models: Overview & Context](#3-software-process-models-overview--context)
   - [The What, Who, Why of Process Models](#the-what-who-and-why-of-process-models)
   - [Taxonomy of Process Models](#taxonomy-of-process-models)
4. [Traditional & Prescriptive Process Models](#4-traditional--prescriptive-process-models)
   - [Code-and-Fix (Anti-Pattern)](#code-and-fix-model)
   - [The Waterfall Model (Classic Life Cycle)](#the-waterfall-model)
   - [Document-Driven Engineering & Rationale](#document-driven-engineering)
   - [Waterfall Limitations & The Escher Analogy](#waterfall-problems-and-the-escher-analogy)
   - [The V-Model (Verification & Validation Model)](#the-v-model)
5. [Iterative, Incremental & Evolutionary Models](#5-iterative-incremental--evolutionary-models)
   - [Rapid Prototyping (Throwaway Prototypes)](#rapid-prototyping-throwaway-prototyping)
   - [The Incremental Model](#the-incremental-model)
   - [The Evolutionary Model](#the-evolutionary-model)
   - [Deep Comparison: Incremental vs. Evolutionary](#deep-comparison-incremental-vs-evolutionary)
   - [Output Progression Over Time](#output-progression-over-time)
6. [Risk-Driven & Formal Process Models](#6-risk-driven--formal-process-models)
   - [Risk Management Fundamentals](#risk-in-software-projects)
   - [Hybrid Process Models](#hybrid-process-models)
   - [Boehm's Spiral Model](#boehms-spiral-model)
   - [Cleanroom Software Engineering](#cleanroom-software-engineering)
7. [The Modern Frontier: AI-Assisted vs. Agentic Development](#7-the-modern-frontier-ai-assisted-vs-agentic-development)
   - [AI-Assisted vs. Agentic Paradigms](#ai-assisted-vs-agentic-development)
   - [How AI Changes Process Execution Across 7 Dimensions](#how-ai-changes-process-execution)
8. [Summary & Model Selection Cheatsheet](#8-summary--model-selection-cheatsheet)

---

## 1. Foundations of Software Processes

### What is a Process?
* **Webster's Dictionary Definition:** A system of operations in producing something; a series of actions, changes, or functions that achieve an end or a result.
* **IEEE Definition:** A sequence of steps performed for a given purpose.

### The Software Process Lifecycle
A **Software Process** is a structured set of activities that leads to the production of a software product. It manages the full continuum of software from inception to retirement:

```mermaid
flowchart LR
    Need([Customer Need]) --> Development[Software Process / Development]
    Development --> Product[Software Product]
    Product --> Operations[Operations & Evolution]
    Operations --> Retired([Retired])
    Operations -.-> Reuse[(Reuse Experience & Assets)]
    Reuse -.-> Development
```

### ISO/IEC 12207 Software Life Cycle Processes
* **Standard Origin:** **IEEE Std 12207** (*"Systems and software engineering — Software life cycle processes"*), identical to **ISO/IEC 12207:2008**.
* **Purpose:** Establishes a common international framework and standardized terminology for the entire software life-cycle, spanning the initial concept phase through active development, deployment, operation, maintenance, and ultimate decommissioning.
* **Hierarchical Structure:**
  * Defines high-level **Processes**
  * Decomposed into specific **Activities**
  * Further broken down into atomic **Tasks**
* **Four Broad Categories:**
  1. *Primary Life Cycle Processes* (Acquisition, Supply, Development, Operation, Maintenance)
  2. *Supporting Life Cycle Processes* (Documentation, Configuration Management, Quality Assurance, Verification, Validation, Joint Review, Audit, Problem Resolution)
  3. *Organizational Life Cycle Processes* (Management, Infrastructure, Improvement, Human Resource Management)
  4. *Tailoring Process* (Adapting standard processes to specific organizational contexts)

### Core Generic Process Activities
Regardless of which development lifecycle model is selected, all software processes comprise four fundamental engineering activities:

1. **Specification:** Defining what the system should do, its operational constraints, and stakeholder requirements.
2. **Design & Implementation:** Defining the software architecture and component organization, followed by executable coding.
3. **Validation:** Checking and proving that the system satisfies the customer's actual operational needs (*"Are we building the right product?"*).
4. **Evolution:** Continually modifying, updating, and adapting the system in response to changing customer requirements, environments, and business strategies.

> **Key Takeaway:** A **Software Development Process** acts as a roadmap. It provides the disciplined structure within which software engineers operate and coordinate their work.

---

## 2. Detailed Software Development Phases & Deliverables

*(Based on Barry W. Boehm's seminal paper, "Software Engineering," IEEE Transactions on Computers, Vol. C-25, No. 12, 1976)*

| Phase | Core Objective | Primary Deliverables / Work Products |
| :--- | :--- | :--- |
| **Requirements Analysis & Specification** | Understand problem domain, assess feasibility, formalize functional & non-functional requirements | Software Requirements Specification (**SRS**), Feasibility Study |
| **Design** | Determine system architecture, module division, data structures, and interfaces | Software Design Specification, Architectural Models, CRC Cards, UML Diagrams |
| **Implementation** | Translate design models into maintainable, efficient, executable code | Documented Source Code, Build Configurations, Internal API Docs |
| **Testing & Integration** | Verify conformance to specification and validate system functionality against errors | Test Plan, Test Cases, Automated Test Suites, Test Reports, Defect Logs |
| **Maintenance & Evolution** | Fix latent bugs, adapt to new platforms, enhance existing capabilities | Change Requests, Patches, Release Notes, Updated SRS & Design Documents |

---

### Requirements Analysis & Specification
* **Feasibility Exploration:**
  * Client conceptualizes the desired product.
  * Developers perform concept exploration: *Is the product technically feasible? Can we deliver within client constraints (budget, deadline, size, regulatory)?*
* **The SRS Document:**
  * Must be **complete, consistent, and unambiguous**.
  * Covers *System Requirements* (hardware + software interfaces), *Functional Requirements* (capabilities/features), and *Quality/Non-Functional Requirements* (security, performance, reliability, scalability).
  * **Golden Rule:** The specification must describe **what** the software must do, **not how** to implement it.
* **Why the SRS is Mission-Critical:**
  * Without an SRS, designers do not know where to begin or what boundaries exist.
  * Without an SRS, objective testing is impossible because there is no benchmark for correctness.
  * Lack of clear scope leads to chronic misunderstandings between developers and stakeholders.
  * **Cost Asymmetry:** Fixing a requirements error during testing or deployment is **50–100× more expensive** than fixing it during the requirements phase.

---

### Software Design
* **Primary Goal:** Decide *how* to realize the requirements formalized in the SRS.
* **Fundamental Design Principles:**
  * **Modularization:** Decompose the system into distinct modules with well-defined public interfaces and minimal coupling.
  * **Abstraction:** Focus on essential external characteristics while concealing low-level implementation complexities.
  * **Information Hiding:** Enforce strict encapsulation where a module's internal state and implementation details are concealed from external components.
  * **Separation of Concerns (SoC):** Isolate distinct responsibilities into dedicated layers (e.g., separating user interface presentation, business domain logic, and data persistence). This maximizes comprehensibility, simplifies unit testing, and reduces regression blast radius.
* **Design Notations & Techniques:**
  * *Object-Oriented Design:* Class-Responsibility-Collaboration (**CRC**) cards, UML Class diagrams, Sequence diagrams.
  * *Detailed Design:* Program Design Language (**PDL** / Pseudocode), UML Activity diagrams.

---

### Implementation
* **Primary Goal:** Translate design artifacts into functional, high-quality code.
* **Core Quality Attributes of Implementation:**
  * **Correctness:** Code must strictly fulfill the design specification.
  * **Maintainability:** Code must be clear, readable, and structured for future engineers.
  * **Self-Documentation:** Leveraging tools like Javadoc (Java) or Doxygen (C++) to automatically generate HTML API documentation directly from structured inline comments.
  * **Traceability:** Every code unit should be traceable back to a specific design element and user requirement.
  * **Efficiency:** Judicious use of computational resources (CPU, memory, I/O) without compromising readability.

---

### Testing and Integration
* **Deliverables:** Test Plan, Test Cases, Defect Reports.
* **Dijkstra's Axiom:** 
  > *"Testing can be used to show the presence of errors, but never to show their absence!"*
* **Validation Across All Phases:**
  * Quality assurance is not merely post-coding execution; each intermediate artifact (SRS, design specs) must undergo validation via formal inspections, peer walkthroughs, and automated verification tools.
* **Testing Levels:**
  * **Module / Unit Testing:** Verifying individual functions, classes, or modules in isolation.
  * **Integration Testing:** Verifying inter-module communication and system behavior when components are assembled.
* **Testing Paradigms & Metrics:**
  * **Black-box Testing:** Specification-based testing without knowledge of internal code structure.
  * **White-box Testing:** Structural testing based on execution paths through the code.
  * **Coverage Metrics:** *Statement coverage* (% of executable lines hit) and *Branch coverage* (% of decision outcomes traversed).

---

### Maintenance
* **Definition:** Any modifications made to the software product following initial delivery and deployment.
* **Economic Reality:** Software maintenance frequently accounts for **60% to 80%** of total lifecycle expenditure, often surpassing all earlier phases combined.
* **Three Canonical Maintenance Types:**
  1. **Corrective Maintenance:** Diagnosing and resolving latent defects, crashes, and residual errors uncovered during production use.
  2. **Adaptive Maintenance:** Modifying software to accommodate changes in its external operating environment (new OS versions, database upgrades, hardware shifts, regulatory changes).
  3. **Perfective Maintenance:** Enhancing functionality, improving performance, optimizing maintainability, and refactoring code based on ongoing user requests.

---

## 3. Software Process Models: Overview & Context

### The What, Who, and Why of Process Models

| Question | Core Concept |
| :--- | :--- |
| **What is it?** | A predictable roadmap of structured steps designed to deliver timely, high-quality software products. |
| **Who uses it?** | Software engineers, technical leads, project managers, and client stakeholders. |
| **Why use it?** | It injects stability, control, repeatable quality, and disciplined coordination into an engineering activity that would otherwise descend into chaos. |
| **What work products are produced?** | Executable programs, documentation, architectural schemas, configuration files, test suites, and data models. |
| **How to choose steps?** | The chosen process depends strictly on project context: safety-critical avionics demands a formal, highly prescriptive process; a novel consumer web app thrives on agile or evolutionary processes. |
| **How to assess maturity?** | Formally measured via models like CMMI (Capability Maturity Model Integration). Ultimately, **product quality, timeliness, and long-term viability** are the true indicators of process efficacy. |

### Taxonomy of Process Models
1. **Ad-hoc:** Code-and-Fix
2. **Sequential / Linear:** Waterfall, V-Model
3. **Iterative & Incremental:** Incremental Model, Rapid Prototyping
4. **Evolutionary:** Evolutionary Model, Spiral Model
5. **Formal Methods:** Cleanroom Model
6. **Agile Methods:** XP, Scrum, Kanban *(covered in Week 3)*

---

## 4. Traditional & Prescriptive Process Models

### Code-and-Fix Model
The historical default approach used prior to the emergence of software engineering discipline:

```
  Step 1: Write some code
           │
           ▼
  Step 2: Fix problems as the code executes
           ▲              │
           └──────────────┘ (Repeat indefinitely)
```

* **Characteristics:** It represents the *lack* of an engineering model. It is identical to how novices write one-off programming homework assignments.
* **When It Works:** Only tolerable for throwaway, single-user scripts (< 100 lines) with zero long-term maintenance requirements.
* **Fatal Deficiencies:**
  1. *Architectural degradation:* Repeated fixes turn code into brittle "spaghetti" (requires an upfront design phase).
  2. *Customer divergence:* Programmers build what they assume is needed rather than what the user requires (requires requirements engineering).
  3. *Exponential rework costs:* Modifying un-architected code without automated regression tests is exorbitantly expensive.
  4. *Unusable for teams:* Cannot scale beyond a single individual.

---

### The Waterfall Model
First documented formally by Winston Royce (1970). It prescribes a strict, systematic, linear-sequential progression through distinct lifecycle phases:

```mermaid
flowchart TD
    Req[Requirements Analysis & Definition] --> Design[System & Software Design]
    Design --> Impl[Implementation & Unit Testing]
    Impl --> Test[Integration & System Testing]
    Test --> Ops[Operation & Maintenance]
```

* **Core Characteristics:**
  * **Plan-Driven:** Complete upfront specification precedes all downstream construction.
  * **Gated Milestones:** A phase must be 100% complete and signed off before the next phase begins.
  * **Sign-Off Deliverables:** Each phase concludes with formal, approved documentation.
* **When Waterfall Works Best:**
  * Well-understood, stable requirements that are unlikely to change radically.
  * Re-engineering or well-defined extensions to existing systems with proven architectures.
  * Systems requiring extensive compliance audits, regulatory sign-offs, and legal contracts.

---

### Document-Driven Engineering
Waterfall is explicitly **document-driven** (SRS, Architectural Design Document, Interface Control Documents, Test Plans).

**Why extensive documentation is mandated at each gate:**
1. **Verbal agreements are intangible:** Management cannot evaluate progress or make financial commitments based on informal discussions.
2. **Tangible evidence of completion:** Writing a comprehensive technical specification prevents the infamous **"I am 90% done" syndrome**, forcing engineers to address edge cases.
3. **Early Phase Equivalence:** In initial phases, *the document IS the software* (`design = documentation`, `specification = documentation`).
4. **Process Visibility:** Allows project managers to accurately track schedule adherence against the baseline plan.
5. **Team Onboarding & Traceability:** Facilitates structured redesign, architectural continuity, and institutional memory when team members turn over.

---

### Waterfall Problems and the Escher Analogy

```
                   M.C. Escher "Waterfall" Analogy
   ┌─────────────────────────────────────────────────────────────┐
   │ Just like M.C. Escher's famous lithograph (1961) where     │
   │ water appears to flow smoothly downward in an impossible,   │
   │ perpetual loop, the classic Waterfall model looks perfectly │
   │ orderly and elegant on paper — yet encounters severe,       │
   │ irreconcilable paradoxes in real-world practice.             │
   └─────────────────────────────────────────────────────────────┘
```

**Fundamental Limitations:**
* **Real projects rarely follow pure linearity:** Iteration and discovery are intrinsic to software engineering.
* **Premature commitment:** Customers rarely know their exact requirements in detail at day one; forcing upfront lock-in breeds project failure.
* **Late integration & deferred risk:** Working software is not assembled until late in the lifecycle. Critical architectural flaws remain hidden until system testing.
* **Catastrophic rework cost:** Finding a fundamental requirements flaw during final integration forces the team to redo requirements, redesign architecture, and rewrite code at massive expense.
* **Ignores human factors:** Standard Waterfall assumes static team dynamics, ignoring real-world disruptions like staff turnover, team friction, and learning curves.

**Standard Workarounds:**
* **Formal Customer Reviews:** Mandating milestone reviews (e.g., the 9 formal reviews specified in IEEE 12207).
* **Throwaway Prototyping:** Building exploratory prototypes upfront before locking down the baseline specification.

---

### The V-Model
A standard variation of the Waterfall model that explicitly couples each development phase on the downward slope with its corresponding quality assurance/testing phase on the upward slope:

```mermaid
flowchart TD
    subgraph Development [Down the V: Decomposition & Design]
        REQ[Requirements Analysis]
        SYS[System / Architectural Design]
        DET[Detailed / Component Design]
        CODE[Coding & Construction]
    end

    subgraph Testing [Up the V: Integration & Verification]
        UT[Unit Testing]
        IT[Integration Testing]
        ST[System Testing]
        AT[Acceptance Testing]
    end

    REQ -. Validated by .-> AT
    SYS -. Verified by .-> ST
    DET -. Verified by .-> IT
    CODE -. Verified by .-> UT
    
    REQ --> SYS --> DET --> CODE --> UT --> IT --> ST --> AT
```

* **Key Advantage:**
  * **Shift-Left Testing:** Test planning and test case generation occur *concurrently* with design activities, long before any code is written. Acceptance test cases are written directly from the SRS; integration test suites are written from the architectural design.
* **Tradeoffs:**
  * **Pros:** Highly disciplined, unambiguous verification criteria, significantly reduces defects compared to basic Waterfall.
  * **Cons:** Inherits Waterfall's rigidity; changes remain expensive; no early working software; user feedback is deferred until acceptance testing.

---

## 5. Iterative, Incremental & Evolutionary Models

### Rapid Prototyping (Throwaway Prototyping)
* **Objective:** Clarify ambiguous or contested user requirements before committing to expensive production engineering.
* **Mechanism:**
  * Quick analysis $\rightarrow$ Quick design focusing solely on user-visible inputs/outputs $\rightarrow$ Construct prototype.
  * Evaluate with stakeholders $\rightarrow$ Refine requirements $\rightarrow$ **Discard the prototype** $\rightarrow$ Engineer real system.
  * *"Build once to get feedback. Build the second time to deliver."*
* **Critical Risks & Pitfalls:**
  1. *Code contamination:* Quick and dirty design choices made during prototyping can accidentally bleed into the production system.
  2. *Unrealistic customer expectations:* Stakeholders seeing a functioning UI often demand immediate delivery, unaware that backend reliability, security, and scalability do not exist.
  3. *Unsuitable contracts:* Prototypes make poor contractual specifications because they do not capture non-functional constraints, error handling, or performance baselines.

---

### The Incremental Model
Combines elements of linear waterfall flows with an iterative delivery cycle. The total functional scope is partitioned into discrete, pre-planned releases ("increments"):

```mermaid
flowchart TD
    subgraph Inc1 [Increment 1: Core Functionality]
        A1[Analysis] --> D1[Design] --> C1[Code] --> T1[Test & Deploy]
    end
    subgraph Inc2 [Increment 2: Secondary Features]
        A2[Analysis] --> D2[Design] --> C2[Code] --> T2[Test & Deploy]
    end
    subgraph Inc3 [Increment 3: Advanced Features]
        A3[Analysis] --> D3[Design] --> C3[Code] --> T3[Test & Deploy]
    end
    Inc1 --> Inc2 --> Inc3
```

* **Operating Rules:**
  * **Increment #1** delivers the core product (essential business value).
  * Once work begins on an increment, its scope is **frozen**. However, requirements for future increments may continue to be refined based on evaluation of the current release.
  * Each increment produces a fully tested, functional, deliverable piece of software.
* **Advantages:**
  * Early delivery of usable customer value (shortens time-to-market).
  * High-priority core services undergo cumulative testing across every subsequent release, drastically minimizing fatal failures in critical paths.
  * Lower overall risk of catastrophic project cancellation.
* **Problems:**
  * *Architecture / Common facilities:* Identifying shared infrastructure (database schemas, auth subsystems, networking layers) up front is difficult when future increment details remain high-level.
  * *Contractual friction:* Clashes with traditional enterprise procurement models that demand complete specifications before awarding a fixed-price contract.

---

### The Evolutionary Model
* **Philosophy:** Complex software systems are organic and evolve over time. Business conditions, user mental models, and market landscapes shift while development is underway, making fixed upfront targets unrealistic.
* **Mechanism:**
  * Develop an initial working implementation $\rightarrow$ Expose it to user scrutiny $\rightarrow$ Evolve the system across successive versions based on real-world telemetry and user feedback.
* **When to Use:**
  * Core system requirements are loosely understood, but detailed functional extensions and user interaction paradigms are completely undefined.
  * Cutting-edge domains where developers are uncertain of algorithm efficiency or human-computer interaction ergonomics.
* **Tradeoffs:**
  * Highly responsive to user feedback and dynamic market conditions.
  * *Risk:* Developers may make expedient architectural compromises to deliver early working versions quickly, resulting in technical debt that becomes permanent.

---

### Deep Comparison: Incremental vs. Evolutionary

```
+---------------------------------------------------------------------------------------+
| FEATURE               | INCREMENTAL MODEL             | EVOLUTIONARY MODEL            |
+-----------------------+-------------------------------+-------------------------------+
| Usability of Release  | Each increment delivers a     | Early iterations may only be  |
|                       | fully functional, usable part | exploratory prototypes to     |
|                       | of the system.                | gather feedback.              |
+-----------------------+-------------------------------+-------------------------------+
| Planning Rigor        | Each increment is pre-planned | Initial version is planned;   |
|                       | and scoped in advance.        | subsequent versions are       |
|                       |                               | dynamically shaped by feedback|
+-----------------------+-------------------------------+-------------------------------+
| Requirements Maturity | Best when requirements are    | Best when requirements are    |
|                       | reasonably well understood.   | uncertain, volatile, or novel.|
+-----------------------+-------------------------------+-------------------------------+
```

### Output Progression Over Time

```
Output Functionality
    ^
    |                                   Evolutionary (Organic refinement)
    |                                 . - ' ' ' 
    |                             . '    ┌─────── Increment 3
    |                         . '        │
    |                     . '     ┌──────┴─────── Increment 2
    |                 . '         │
    |             . '     ┌───────┴────────────── Increment 1 (Core product)
    |         . '         │
    |     . '             │
    | . '                 │
    |---------------------┴---------------------- Waterfall (Big Bang Delivery)
    +--------------------------------------------> Time
```

---

## 6. Risk-Driven & Formal Process Models

### Risk in Software Projects
* **Definition:** A risk is any possible situation or event that can cause a project to fail to meet its goals (budget, schedule, quality, viability).
* **The Information-Risk Law:**
  $$\text{Risk} \propto \frac{1}{\text{Available Information}}$$
  The less verifiable information available at project inception, the higher the project risk.
* **Risk Management Plan:** Formally enumerates, categorizes, and prioritizes project risks by calculating:
  $$\text{Risk Exposure} = \text{Probability (Likelihood)} \times \text{Impact (Severity)}$$

### Hybrid Process Models
* Large enterprise systems are rarely uniform; they comprise diverse subsystems.
* **Best Practice:** Apply different process models to different subsystems:
  * **Evolutionary / Agile Model:** For high-risk, volatile, user-facing interfaces or unproven algorithmic components.
  * **Waterfall / V-Model:** For well-understood, mission-critical subsystems with fixed external interfaces (e.g., standard database schemas, banking transaction backends).

---

### Boehm's Spiral Model
Formulated by Barry Boehm (1988), the **Spiral Model** is an evolutionary, risk-driven process model where development proceeds through repeated cyclic iterations:

```
                                  1. Determine objectives,
                                     alternatives & constraints
                       |
                       |       Quadrant 1: Objective Setting
                       |
  Quadrant 4: Planning | Quadrant 2: Risk Assessment & Reduction
                       |
  ---------------------+--------------------------------------------> Angular Progress
                       |
  Quadrant 3: Develop  |
              & Verify |
                       |
                       V Cumulative Cost (Radial Dimension)
```

* **Geometry of the Spiral:**
  * **Radial Dimension:** Distance from the origin represents **cumulative cost** incurred.
  * **Angular Dimension:** Angular traversal within each loop represents **progress** made in resolving risks and completing the phase.
* **The Four Quadrant Cycle (Repeated for every loop):**
  1. **Objective Setting:** Define specific phase objectives, evaluate alternative implementation strategies (build vs. buy vs. reuse), and identify constraints (budget, timeline, hardware).
  2. **Risk Assessment and Reduction:** Systematically evaluate alternatives against objectives; identify technical and management risks; actively mitigate risks using rapid prototypes, simulations, benchmarking, and formal analysis.
  3. **Development and Validation:** Build and verify the next-level deliverable (can range from a refined SRS or architectural prototype to a production build).
  4. **Planning:** Review progress with stakeholders, decide whether to commit to the next cycle, and plan the next spiral loop.
* **The "Chameleon" Nature of the Spiral:**
  * The spiral adapts its personality to match project risk profiles:
  * If UI/requirements risk is low but budget/schedule predictability risk is high $\rightarrow$ The spiral behaves like the **Waterfall Model**.
  * If requirements are highly ambiguous $\rightarrow$ The spiral behaves like **Prototyping**.
* **Full-Lifecycle Scope:** Unlike models that terminate upon deployment, the spiral applies across the entire lifecycle:
  * Circuit 1: *Concept Development Project*
  * Circuit 2: *New Product Development Project*
  * Circuit 3: *Product Enhancement Project*
* **Drawbacks & Difficulties:**
  * *Contractual incompatibility:* Fixed-bid commercial contracts rarely accommodate the flexible, step-by-step commitment cycles of the spiral.
  * *Risk analysis expertise:* Heavily relies on deep, subjective risk assessment acumen. Failure to identify high-risk elements up front undermines the model.

---

### Cleanroom Software Engineering
* **Philosophy:** Originating from semiconductor fabrication where defect prevention in cleanrooms replaces defect cleaning. Emphasizes **mathematical defect prevention** over debugging.
* **Key Principles:**
  1. **Formal Specification:** Requirements and architectural designs are specified using formal mathematical logic (state boxes, functions).
  2. **Incremental Development:** The system is verified in small mathematical increments.
  3. **Correctness Proofs, Not Debugging:** Developers *prove* program correctness logically using formal inspection proofs. Unit execution and developer debugging are prohibited!
  4. **Statistical Quality Control (SQC):** Independent testing teams execute tests using randomized, statistically representative operational profiles to certify mean-time-to-failure (**MTTF**).
* **Tradeoffs:**
  * **Pros:** Produces near-zero-defect, ultra-high-reliability software; drastically reduces post-delivery rework. Ideal for safety-critical systems (medical robotics, flight controllers, nuclear safety).
  * **Limitations:** Exorbitant upfront engineering cost; requires specialized mathematical expertise; virtually no tolerance for rapidly shifting requirements.

---

## 7. The Modern Frontier: AI-Assisted vs. Agentic Development

*(Covering Slides 67–68: Emerging paradigms in contemporary software engineering)*

### AI-Assisted vs. Agentic Development

```
┌─────────────────────────────────────────┐  ┌─────────────────────────────────────────┐
│        AI-ASSISTED DEVELOPMENT          │  │          AGENTIC DEVELOPMENT            │
├─────────────────────────────────────────┼──┼─────────────────────────────────────────┤
│ • Human engineers drive all activities  │  │ • AI agents plan & execute bounded,     │
│ • Generative AI acts as a reactive      │  │   multi-step software tasks autonomously │
│   copilot (drafts, explains, translates)│  │ • Agents directly inspect artefacts,     │
│ • Human decides what to apply           │  │   run shell tools, tests, and linters    │
│ • Process model remains unchanged       │  │ • Multiple agents operate asynchronously │
│   (AI layered onto existing workflow)   │  │ • Human engineers act as supervisors &   │
│                                         │  │   final approval gates                   │
└─────────────────────────────────────────┘  └─────────────────────────────────────────┘
```

> **Core Difference:** Generative AI assists existing human workflows; Agentic AI fundamentally alters how engineering work is **allocated, coordinated, and controlled**.

---

### How AI Changes Process Execution

The integration of agentic AI disrupts 7 key dimensions of traditional software processes:

| Process Dimension | Emerging Process Transformation |
| :--- | :--- |
| **1. Task Allocation** | Bounded lifecycle tasks (e.g., test generation, refactoring, boilerplate CRUD synthesis, dependency updates) are delegated to autonomous agents rather than human engineers. |
| **2. Parallelism** | Multiple agents work concurrently across decoupled modules and branches, compressing implementation and verification cycles. |
| **3. Documentation** | Project artifacts must now serve a dual purpose: legible specifications for human stakeholders **and** structured machine-readable context/prompts for AI agents. |
| **4. Coordination** | Communication models expand beyond human-to-human standups to govern **human-agent** directives and **agent-to-agent** task handoffs. |
| **5. Review & Verification** | Generated code cannot enter production automatically; it mandates structured, evidence-based human verification (diff reviews, automated CI test validations, security scans). |
| **6. Bottleneck Shift** | The primary engineering bottleneck shifts away from *code/artifact production* toward **specification precision, architectural review, and systems integration**. |
| **7. Governance & Control** | Demands rigorous execution permissions, sandboxed environments, artifact provenance/traceability, and explicit human sign-off gates. |

> [!IMPORTANT]
> **Key Academic Insight:** AI is currently an **augmentative process-transformation layer**; it has not yet replaced established lifecycle models (Agile, Waterfall, Spiral) but rather accelerates activities within them.

---

## 8. Summary & Model Selection Cheatsheet

> [!IMPORTANT]
> **Midterm Examination Alert (Lecturer Directive):**  
> The course lecturer has explicitly indicated that the **Midterm Exam (Nov 28, 30% of grade)** will feature scenario-based selection questions:  
> *"What kind of process model is proper for this scenario?"*  
> To master these questions, review the dedicated exam preparation guide:  
> 🔗 **[`midterm_scenario_questions_guide.md`](file:///Users/enesgok/Github/IS/IS507/exams/midterm_scenario_questions_guide.md)** — Contains the 6-axis decision matrix, decision flowchart, and 8 fully solved real-world scenarios (Avionics, FinTech, Hospital EMR, Satellite Sensors, etc.).

| Process Model | Best Suited Project Context | Major Strength | Critical Vulnerability |
| :--- | :--- | :--- | :--- |
| **Waterfall** | Stable, unambiguous requirements; regulatory / compliance systems | Systematic, visible milestones, complete documentation | Inflexible to change; late risk discovery |
| **V-Model** | High-reliability systems with clear upfront specs | Explicit verification mapping; early test planning | Rigid; delays working software and feedback |
| **Prototyping** | Novel UI/UX; ambiguous or poorly understood requirements | Clarifies user needs; rapid exploration | Prototype may become buggy production codebase |
| **Incremental** | Large projects needing early time-to-market with prioritized features | Early customer value; reduced project cancellation risk | Difficult to identify shared architectural infrastructure |
| **Evolutionary** | Dynamic business environments; experimental product development | Highly responsive to customer feedback | Risk of uncontrolled architectural erosion |
| **Spiral** | Large, expensive, technically risky, mission-critical systems | Explicit, continuous risk evaluation and mitigation | High cost; depends heavily on expert risk assessment |
| **Cleanroom** | Safety-critical systems requiring mathematical certitude | Near-zero defect density | Inflexible; demands rare mathematical expertise |
| **Agentic AI Layer**| Bounded sub-tasks across all models (test writing, migrations, refactoring) | Massive speedup and high parallelism | Requires strict human verification and governance |

---

> **Next Topic:** Week 3 — Software Process Models (Cont.): Agile Methodologies, Extreme Programming (XP), and Scrum.

