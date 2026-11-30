# IS 507 two-hour midterm review

**Saturday, 28 November 2026.** Prioritize the lecturer’s drawing, diagnosis, and rewrite questions. Use the elapsed times as checkpoints.

| Elapsed time | Topic | Practice output |
| --- | --- | --- |
| 0–5 min | Diagnostic | Brief answers from memory |
| 5–35 min | DFDs | Draw a context and Level 1 DFD. Diagnose bad flows and balance one decomposition. |
| 35–53 min | Requirements and NFRs | Name the defect, rewrite the requirement, and say how to verify it. |
| 53–68 min | Use cases | Write the main success scenario, one numbered extension, and the success guarantee. |
| 68–86 min | Process models | Choose and justify a model for scenarios with competing constraints. |
| 86–110 min | Class and object diagrams | Draw a class model with multiplicities and test it with an object snapshot. |
| 110–120 min | Mixed recall | Attempt short exam prompts from memory and correct mistakes. |

## How the questions connect

```mermaid
flowchart LR
    R[Stakeholder requirements] --> Q[Verifiable requirements and NFRs]
    R --> U[Use case: actor goal and interactions]
    R --> D[DFD: movement and transformation of data]
    R --> C[Class and object diagrams: structure and instances]
    P[Delivery, feedback, risk, and approvals] --> M[Process model choice]
```

## What to put on the exam page

### DFD

- Draw **external entities, processes, data stores, and directed data flows**. Give processes verb phrases and the other elements noun phrases. Label every flow by the data it carries.
- **Level 0** has a single process for the system, outside entities, and their external exchanges. **Level 1** exposes the major transformations and internal data stores. **Level 2** expands one Level 1 process, for example process 2 into 2.1 and 2.2.
- **Audit** each arrow for a process endpoint and direction. Check each process for input, output, and enough input data to derive the output. Check that the child diagram preserves the information and direction of flows across the parent boundary. Internal child flows can be added. If a composite boundary flow is split, its components must account for the original data.
- When a store is in scope, an arrow into it is a write and an arrow out is a read. The lecture shows only the write when the same data is read and written back for an update. Draw both arrows when they carry different data.

### Requirements and NFRs

- Diagnose the wording precisely. **Ambiguous** means multiple interpretations, **incomplete** means a necessary case or condition is missing, **inconsistent** means requirements conflict, and **unverifiable** means there is no practical pass/fail check as written. One sentence can have several defects.
- Rewrite with **condition or trigger + the system shall + observable response**. Preserve the source intent and the stated thresholds. Mark any necessary, unstated target as an assumption or a value to confirm.
- A functional requirement specifies a service or behavior. An NFR specifies a quality target or constraint, such as response time, availability, recovery time, usability, or portability. For a measurable quality target, state **what is measured, its threshold, and the operating or test conditions**. For a security or organizational constraint, state the concrete rule and how to verify it.

### Textual use case

- Use a goal as the name. Identify the system scope, primary actor, supporting actors when relevant, the trigger, and preconditions that already hold.
- Number the main success steps. Describe observable actor–system interactions, validations, and state changes. Write branches below the main flow as `3a`, `3b`, and so on, with the condition, the response, and where the flow ends or resumes.
- Describe facts that hold on success. For a use-case diagram, `«include»` points from the including case to the included case. `«extend»` points from the extending case to the base case.

### Process model

| Decisive condition | Model and mechanism |
| --- | --- |
| Stable scope, phase approvals, one complete handover | **Waterfall** uses sequential phases and reviewable deliverables. |
| Traceable verification and acceptance tests against stable specifications | **V-Model** pairs specification and design levels with corresponding test levels. |
| Stakeholders need to clarify an unclear workflow before production work | **Throwaway prototyping** tests a quick mock-up with stakeholders and discards it after learning. |
| The team can deliver a usable core early and add capabilities in planned releases | **Incremental** produces tested, usable slices of functionality. |
| A working initial system will evolve substantially with user feedback | **Evolutionary** improves the initial implementation through successive versions. |
| A major unproven assumption could invalidate the project or design | **Spiral** identifies and reduces major risks before committing to the next cycle. |
| Priorities change and users can give frequent feedback | **Agile** uses short iterations and frequent inspection to adapt priorities. Scrum organizes the work, and XP supplies engineering practices such as test-first development. |
| Formal correctness work and statistical reliability assessment are central | **Cleanroom** combines formal specification and correctness verification with statistical testing. |

Name one model first. In two or three sentences, explain how a specific mechanism meets the decisive need and, when useful, addresses a competing constraint. Weigh risk, requirements stability, approvals, deadline and budget, release conditions, and access to users.

### Class and object diagrams

- A class diagram records types, associations, and multiplicities. Fix **one object at the opposite end** and ask how many objects may be linked at the end you are labeling. Read both directions.
- An object diagram is a snapshot. Underline `instanceName:ClassName`, add attribute values when relevant, and draw links between instances. Check the links and counts against the class model. A snapshot shows what occurred in that example. Universal bounds come from business rules.
- Place the filled diamond for composition at the whole end. Point the hollow generalization triangle toward the superclass. Use an association class when an attribute belongs to the relationship itself.

## Course sources

- [DFD slides, PDF pages 19–41](<Week 7 - Functional Analysis and Design Modelling-(DFDs)_revised.pdf>)
- [Requirements slides](week_05_software_requirements_v2.0.pdf) and [use-case template, PDF pages 35–47](week_06_requirements_elicitation_and_analysis_major_revision.pdf)
- [Process models](week_02_lecture_slides.md), [Agile, Scrum, and XP](week_03_lecture_slides.md), and [lecturer-style scenarios](../quizzes/process_model_scenario_practice.md)
- [Class and object slides](<Week 8 - OO Analysis and Design-Modelling-Class-ObjectDiagrams_revised.pdf>)
