# IS 507: DFD mastery — ChargeShare assignment

Sources: [Assignment 3](../assignments/assignment_03_dfd.pdf) and [revised Week 7 slides](Week%207%20-%20Functional%20Analysis%20and%20Design%20Modelling-(DFDs)_revised.pdf); related course material: `chapters/ch06_requirements_analysis.md` and `chapters/ch07_design_modelling.md`.

## Goal and map
Model the movement and transformation of information within the stated system boundary, then decompose it consistently.

```mermaid
flowchart TD
  A[System boundary and external entities] --> B[Context / level-0 DFD]
  B --> C[Level-1 processes, data stores and flows]
  C --> D[Level-2 decomposition of one process]
  D --> E[Balancing across levels]
  C --> F[Data dictionary: five data items]
```

## Inventory
- Prerequisites: functional requirements, actors, system boundaries and use cases.
- Process: transforms input data into output data; use an action-oriented name.
- External entity: a person or external system exchanging data with the system.
- Data flow: named information moving in a direction; a data store holds data at rest.
- Context diagram: represents the whole system as one process and shows its external exchanges. Level-1 decomposes that process; level-2 decomposes one level-1 process. Numbering conventions can vary; this document uses the assignment's level labels.
- Balancing: the parent process's external input and output flows must be accounted for in its child diagram; internal flows can appear at the more detailed level.
- Data dictionary: define five distinct data items or flows and their component fields, meanings and relevant constraints.
- Lecturer's diagram conventions: name processes with verb phrases and data flows, stores, and external entities with noun phrases; every process needs inputs and outputs, and its outputs must be derivable from its inputs. Each flow is one-directional and has a process at one end.
- DFD arrows represent data rather than sequence; do not add decision constructs. The slides advise deferring error handling during initial modeling. The assignment's significant alternatives still need to be accounted for when refining the model.
- Slide-specific store convention: when exactly the same data is read and written back for an update, show the write only; if read and write carry different data, show both. A flow into a store represents a write; a flow out represents a read.
- Dictionary entries can include name, aliases, where/how used, content description, and constraints. Apply these to the five items requested by the assignment.
- Common traps: treating an internal app as an external actor; confusing physical electricity with data; drawing direct entity-to-store exchanges without a process; losing an input or output across levels; showing a confirmed start or reservation before its required checks and acknowledgment; including card details as platform-stored data.
- Practice patterns: identify the boundary; classify components; find missing exchanges; balance a decomposition; define a composite data flow.

## Learning units
1. Boundary, data flow and four DFD elements.
2. Context diagram and external exchanges.
3. Level-1 processes and stores.
4. Level-2 decomposition, balancing and exception paths.
5. Data dictionary and review of the complete submission.

## Assignment requirements
Level-0 DFD (20 points), level-1 (45), level-2 for one level-1 process (25), and data dictionary for five different data items (10). Submit one DOC, DOCX or PDF with all drawings embedded and name on the first page. Diagrams may be hand-drawn if legible; any tool is allowed if syntax is correct. The submission details are in the assignment PDF.

## Progress
Initial definitions: the student recognizes an external entity and data store; refine the distinction between an event and a process, and the possible endpoints of a data flow. Applying the elements to ChargeShare is the next check.
