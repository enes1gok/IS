# IS 507 Midterm 1 mastery blueprint

The syllabus lists the midterm for Saturday, November 28, 2026, worth 30% of the course grade. This study plan follows the topics scheduled before the midterm. State diagrams are covered in the revised Week 8 slides. Sequence and activity diagrams appear in the tentative Week 9 plan and their exam coverage is unconfirmed.

## Big picture

Software engineering connects project decisions to evidence that the resulting system meets stakeholder needs. A process model organizes the work. Requirements specify expected behavior and constraints. Models make different aspects of those requirements precise enough to review and test.

```mermaid
flowchart TD
  A[Project goals and constraints] --> B[Choose a development process]
  B --> C[Elicit, analyze, specify and validate requirements]
  C --> D[Actor goals and alternate flows in use cases]
  C --> E[Functional view in DFDs]
  C --> F[Structural view in class and object diagrams]
  C --> G[Behavioral view in state, sequence and activity diagrams]
  D --> H[Acceptance evidence]
  E --> H
  F --> H
  G --> H
  H -->|Find gaps and resolve conflicts| C
```

## Learning units

| Unit | What to know | What to do under exam conditions |
| --- | --- | --- |
| 1. Foundations | Software product, lifecycle, quality, maintenance, ethics, Brooks’s essential and accidental difficulties | Apply Brooks’s distinction to a new example and explain how a maintenance change can affect quality. |
| 2. Process selection | Waterfall, V-Model, throwaway prototyping, incremental, evolutionary, Spiral, Cleanroom, code-and-fix and hybrids. Agile values, Scrum accountabilities, events and artifact commitments, and XP engineering practices. | Pick one model for a case with competing constraints. Give a short justification that connects a model mechanism to the decisive constraint. Distinguish Scrum Review from Retrospective and explain how XP practices work together. |
| 3. Requirements and use cases | User and system requirements, functional and non-functional requirements, domain rules, elicitation, SRS quality, validation, traceability, actor goals, main success scenarios and extensions | Rewrite vague wording into a verifiable requirement. Choose an elicitation technique, write an acceptance check, and describe a branch from a numbered use-case step. |
| 4. Functional modeling | Context boundary, external entities, processes, data stores, data flows, decomposition, balancing, data dictionaries and the purpose of an ERD | Draw and balance a DFD, check whether outputs follow from inputs, and define a data flow’s contents. |
| 5. Structural modeling | Class and object, association and link, multiplicity, roles, qualifier, association class, generalization, aggregation, composition and constraints | Derive associations from a scenario, read both ends and test the result against an object snapshot. |
| 6. Behavioral modeling | States, events, guards, effects, entry and exit actions. Sequence and activity diagrams if in scope. | Model an object’s response to events, check that each branch respects the requirements, and connect each behavioral view to the question it answers. |

The prerequisites are identifying the system boundary, separating external actors from internal components, and distinguishing a business rule from a technical design decision. ChargeShare is the shared example for transferring those skills across diagrams.

## Notation and exam checks

- Use-case relationships read `Base → Included` for `«include»` and `Extending → Base` for `«extend»`. A numbered textual extension branches from a use-case step and can remain inside that use case.
- A DFD child diagram accounts for all flows crossing the parent process boundary. New internal flows can appear in the child. Read the arrows as data exchanges.
- Read UML multiplicity at one end for a single instance at the opposite end. Use `objectName:ClassName` for an object and underline the label when drawing it. The filled composition diamond sits at the whole end.
- Read `event [guard] / effect` as the trigger, the condition for taking the transition, and the action performed on that transition.
- Attach a measure, threshold and applicable conditions to a quality requirement. Tie the requirement to its source and to a way to verify it.
- In process scenarios, weigh technical risk, documentation and approval requirements, time and budget, release conditions, requirements stability and feedback availability. Lead with one model and link its mechanism to your choice in 2–4 sentences. That length is a practice default.

## Course references

- [Syllabus](../syllabus.md) and [midterm study map](../exams/midterm_study_map.md)
- [Foundations](week_01_lecture_slides.md), [process models](week_02_lecture_slides.md), and [Agile, XP and Scrum](week_03_lecture_slides.md)
- [Requirements slides](week_05_software_requirements_v2.0.pdf), [elicitation and analysis slides](week_06_requirements_elicitation_and_analysis_major_revision.pdf), and [use-case notes](mastery_week_06_use_cases.md)
- [DFD notes](mastery_week_07_dfd_assignment.md), [class and object notes](week_08_class_object_diagrams.md), and [class, object and state slides](Week%208%20-%20OO%20Analysis%20and%20Design-Modelling-Class-ObjectDiagrams_revised.pdf)
- [Process scenario guidance](../exams/midterm_scenario_questions_guide.md) and [ChargeShare assignment brief](../assignments/assignment_04_class_diagram_brief.md)

## Mock exam checkpoint

Practice score **64/100**. The student selected the V-Model, spotted the extra external DFD flow and gave a valid fix, placed the composition diamond at the whole end, and identified the purpose of a Sprint Retrospective.

Priorities for the next practice round

1. Answer every requested part. The transcript requirement question also asked for validation, the use-case question also asked for the numbered alternate flow, and the Scrum question asked for two events.
2. Give repeated transactions their own objects. Use one ordinary `TranscriptRequest` object per request when a student can request the same type repeatedly.
3. Tie state transition labels to facts in the scenario. Use completion of the hold check as the event, absence of an active hold as the success guard, and notification as the effect.
4. Assess new DFD flows individually. Internal flows can appear during decomposition. An external flow to a new recipient needs a parent counterpart.
5. Match the engineering practice to the failure. Continuous integration integrates small changes frequently and runs automated tests to reveal integration issues earlier.
