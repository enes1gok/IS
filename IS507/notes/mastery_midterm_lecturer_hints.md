# IS 507 mastery plan for the lecturer’s midterm hints

The November 28, 2026 midterm practice follows the seven question formats reported by the student. The syllabus and earlier mastery blueprint provide the broader course context. [Syllabus](../syllabus.md) · [Earlier mastery blueprint](mastery_midterm_01_software_engineering.md)

## How the topics fit together

```mermaid
flowchart LR
    A[Stakeholder needs] --> B[Find and repair requirement defects]
    B --> C[Specify quality and constraints]
    B --> D[Write a use case]
    B --> E[Draw a DFD from prose]
    E --> F[Audit a DFD]
    B --> G[Convert between class and object diagrams]
    H[Project constraints] --> I[Select and justify a process model]
```

## Practice sequence

| Unit | Skills to demonstrate | What to check |
| --- | --- | --- |
| 1. Requirements | Diagnose and rewrite a flawed requirement. Classify and specify non-functional requirements. | Preserve the intended behavior. Pinpoint ambiguity, missing conditions, contradictions or unverifiable language. For performance, specify the measure, threshold and applicable conditions. Flag assumptions when a value is missing. |
| 2. DFDs | Draw a DFD from prose and diagnose a flawed DFD. | Identify the boundary, external entities, transformations, data stores and named data flows. Check prohibited direct connections, unsupported outputs and parent–child balancing. |
| 3. Use cases | Write a textual use case for an actor’s goal. | Include a trigger, applicable preconditions, a main success scenario, extensions tied to numbered steps and a success guarantee. |
| 4. Process models | Choose one primary model and justify the choice in a scenario with competing constraints. | Consider technical risk, documentation and approvals, time and budget, release conditions, requirements stability and feedback availability. Name the model first, then explain the mechanism that addresses the decisive condition. |
| 5. Class and object diagrams | Produce a valid object snapshot from a class model and infer a candidate class model from a snapshot. | Match instances and links to classes and associations. Read multiplicity from the opposite end. Use explicit business rules to justify bounds that a snapshot alone cannot establish. |

Start by identifying the system boundary, the actor’s goal and the relevant business rules. In each unit, attempt a new problem, revise after feedback and explain the rule in your own words. Finish with a mixed mock exam covering all seven formats.

## Common exam traps

- Adding a response-time target beyond the prompt without identifying it as an assumption.
- Treating DFD arrows as an execution sequence or checking balancing by counting arrows alone.
- Writing a use-case exception without the step that triggers it and the resulting outcome.
- Picking a process model from one clue such as documentation or a deadline.
- Treating links visible in one object snapshot as proof of all possible multiplicities.

## Course references

- [Week 5 requirements slides](week_05_software_requirements_v2.0.pdf) and [Week 6 use-case notes](mastery_week_06_use_cases.md)
- [Week 7 DFD notes](mastery_week_07_dfd_assignment.md) and [Week 8 class and object notes](week_08_class_object_diagrams.md)
- [Process model slides](week_02_lecture_slides.md) and [scenario practice guide](../exams/midterm_scenario_questions_guide.md)
