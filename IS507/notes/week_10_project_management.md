# Week 10 Project Management, Part 1

Software project planning turns requirements into a forecast. Define the work, estimate its size and effort, then use dependencies and resource availability to work out when it can finish. Update the plan as scope, estimates and actual progress change.

The guide follows the [Part 1 lecture slides](Week%2010%20-%20Project%20Management_Part1.pdf). Pressman, 7th ed., Chapter 26 (*Estimation for Software Projects*, printed p. 691) and Chapter 27 (*Project Scheduling*, p. 721) support these topics. The [tentative syllabus](../syllabus.md) lists a Week 10 quiz without a confirmed date or scope. COCOMO appears in the syllabus, and the deck lists risk identification as a planning step. Detailed COCOMO and risk analysis are outside this deck's coverage.

```mermaid
flowchart LR
    A["Set scope and choose lifecycle"] --> B["Build WBS and identify tasks"]
    B --> C["Estimate size and effort"]
    B --> D["Identify dependencies"]
    C --> E["Assign resources and estimate durations"]
    D --> F["Build and track schedule"]
    E --> F
    F -->|"New information or actual progress"| B
```

## Planning and the work breakdown structure

The lecture gives three planning principles. **Precedence** means planning guides the other management activities. **Effective planning** aligns the project with organizational policy and strategy. The **living document** principle means revisiting the plan as the project changes. The 12-step sequence starts with goals and scope, lifecycle, organization and team selection, and initial risk identification. It proceeds through the WBS, task identification, size and effort estimation, dependencies, resource assignment and scheduling. [Slides, PDF pp. 2–5](Week%2010%20-%20Project%20Management_Part1.pdf#page=2)

A **work breakdown structure (WBS)** decomposes the scope into manageable work packages. Include management, testing, documentation, installation and training wherever the project requires them. Trace packages to requirements and check for omissions and duplication. Choose a level of detail at which each package can be estimated and tracked without excessive reporting overhead. The **WBS dictionary** records details such as inputs, outputs, reviews and measurable exit criteria. The WBS supports the initial cost and schedule estimates, tracking during execution and historical estimates on future projects. Dependencies are established separately from the WBS hierarchy. [Slides, PDF pp. 6–11](Week%2010%20-%20Project%20Management_Part1.pdf#page=6)

## Estimating size and effort

**Size** measures the amount of software in units such as LOC or CFP. **Effort** measures human work in units such as person-days. **Duration** measures elapsed working time and depends on sequencing and available resources. Where historical productivity is comparable, 40 CFP at 2 CFP per person-day implies roughly 20 person-days of effort. The calendar schedule still depends on who can do the work and what can proceed in parallel.

| Measure or method | How to use it | Main limitation |
| --- | --- | --- |
| Physical or logical lines of code (LOC) | Count text lines or defined language constructs. Specify rules for comments, blanks, generated code and the logical unit before comparing counts. | Formatting, language, tools and coding style can change counts. Early counts are uncertain. |
| Functional size | Count functionality within a defined scope from functional user requirements. COSMIC is the method worked in the deck. | The result depends on the boundary, scope and requirements. Productivity data are needed to turn size into effort. |
| Historical analogy or standard components | Use completed comparable work to estimate the new work. | Compare scope, technology, team and counting rules before borrowing a rate. |
| Component-by-component estimate | Estimate each part and add the results. The breakdown helps track actuals afterward. | It takes time and enough detail to define each component and account for shared work. |
| Wideband Delphi | Ask experts for independent estimates, have a moderator summarize them anonymously, discuss assumptions and revise in rounds. | Consensus can preserve a shared bias. Record assumptions and recalibrate with actuals. |

When historical data and comparable code are scarce, use the functional requirements to estimate size if they are clear enough. Early estimates can be revised as the requirements and implementation become better understood. The deck shows a separate FP-to-LOC conversion of `LOC = FP × ADJ × conversion factor`. Use it when an exercise supplies a compatible FP method, adjustment and calibrated factor. The COSMIC example ends in CFP. [Slides, PDF pp. 13–23, 37–42](Week%2010%20-%20Project%20Management_Part1.pdf#page=13)

### Counting COSMIC function points

Set the measurement scope and software boundary first. Identify the **functional users** that exchange data across that boundary, including people, devices or other software. For each triggering event, identify the **functional process** that handles it and the data groups moved in response. Use cases, user stories and data or behavioral models can help identify the functional user requirements (FUR). [Slides, PDF pp. 24–36](Week%2010%20-%20Project%20Management_Part1.pdf#page=24)

| Movement | Direction |
| --- | --- |
| Entry (E) | Functional user → functional process |
| Exit (X) | Functional process → functional user |
| Read (R) | Persistent storage → functional process |
| Write (W) | Functional process → persistent storage |

Count **1 CFP per identified movement of a data group**. A functional process starts with a triggering Entry and has at least one Exit or Write. Classify the movements within each process, then sum across the processes in scope. Repeated occurrences of the same movement for different data values count once within the process. [COSMIC Measurement Manual, Part 1, Rules 10, 15 and 21–23](https://cosmic-sizing.org/wp-content/uploads/2022/11/Combination-of-Parts-v5.0-Sep-2024.pdf#page=13)

In the lecture's employee-address example, listing employees is **E + R + X = 3 CFP**, retrieving the selected employee is **E + R + X = 3 CFP**, and saving the update is **E + W = 2 CFP**. The total is **8 CFP** under the stated requirements. An explicit confirmation output would need to be considered if a scenario required one. [Slide, PDF p. 36](Week%2010%20-%20Project%20Management_Part1.pdf#page=36)

### Accounting for reuse

Track new, modified and reused size separately. The **delivered size** is their sum. The **equivalent new size** weights each category by the relative effort to develop, adapt or reuse it. Use factors calibrated from experience and account for integration, retesting and documentation. A change can also create a separate version to maintain.

The slides sum `2,138 + 1,782 + 1,201 = 5,121 delivered LOC`. With weights of 100%, 60% and 30%, the exact equivalent is `2,138 + 1,069.2 + 360.3 = 3,567.5 LOC`. The slide shows **3,567** by rounding the two weighted components before adding them. [Slides, PDF pp. 68–72](Week%2010%20-%20Project%20Management_Part1.pdf#page=68)

## Scheduling with PERT and Gantt charts

The lecture draws **PERT** networks with activities and durations on arrows and events on nodes. At a merge, the next activity must wait for **all** its predecessors. With the fixed activity durations used in the deck, the **critical path** is the longest start-to-finish path by total duration. Its length is the earliest finish allowed by the dependency network. The schedule can take longer if tasks compete for limited resources.

To calculate the schedule, work forward from time zero. At each merge, take the largest predecessor finish time. For a task, earliest finish = earliest start + duration. A backward pass from the project finish gives each task's latest start, using the earliest of the successor latest starts as the latest finish. **Total slack** = latest start − earliest start. Critical tasks have zero slack when the schedule is calculated against its earliest finish. Consecutive tasks can share slack along a path. Recompute after shortening a task, since a different path may then determine the finish. If several paths tie for longest, each is critical.

A **Gantt chart** shows activities as time-scaled bars so planned dates and overlaps are visible. A **milestone chart** tracks significant events such as design approval or delivery. Use the dependency network to calculate the schedule and the Gantt view to communicate and track it. [Slides, PDF pp. 44–52](Week%2010%20-%20Project%20Management_Part1.pdf#page=44)

### Worked example from the compiler slides

Design takes 6 days. Scanner (4), parser (5), code generator (7) and manual (4) can start after design. Integration and testing (7) wait for all three implementation tasks. With sufficient resources, code generation sets the merge at elapsed day 13. The critical path is **Design → Code generator → Integration and testing**, so the project takes **20 days**. Parser and scanner have 2 and 3 days of slack, respectively. The manual can start at elapsed day 6 and finish at day 10. The slide's Gantt chart places it later, which still fits the stated dependencies and finish date. [Slides, PDF pp. 50–52](Week%2010%20-%20Project%20Management_Part1.pdf#page=50)

## Applying the lesson

- **ChargeShare planning example.** A team planning a new session-history screen can estimate functional size from its use case before implementation, create WBS packages for development, data migration, testing and rollout, and schedule integration after the API and UI are ready. Giving migration an exit criterion and tracking it as its own package makes its cost and effect on delivery visible. This is an illustrative extension of the [course's ChargeShare scenario](../assignments/assignment_04_class_diagram_brief.md).
- **James Webb Space Telescope schedule.** GAO reported that integration and test issues consumed the project's remaining schedule reserve, including time spent addressing an anomaly found in vibration testing. For software projects, the analogous planning lesson is to estimate integration and testing explicitly and update the forecast as results change. Schedule reserve is time set aside for uncertainty, while task slack follows from the dependency network and durations. [GAO report](https://www.gao.gov/products/gao-18-273)

## Practice questions

These are practice questions. Try each before opening the answer key.

1. **WBS and estimation.** A team is replacing a portal. It has documented use cases, little comparable code history, and a fixed acceptance date. Its WBS contains implementation tasks but omits training and acceptance testing, both of which are required. What would you change in the WBS and which size measure would you start with? Explain how you would validate the estimate.
2. **COSMIC and requirements.** An administrator submits an employee ID. The application reads one employee data group from persistent storage and displays it. Give the movement sequence and size. Then identify the NFR type and violated condition in each test result. **(a)** The result takes 4 seconds against a 2-second maximum. **(b)** A user without the administrator role can retrieve the record even though access is restricted to administrators.
3. **Critical path and slack.** Three start-to-finish paths are A–B–C–E–I (13 days), A–B–D–F–I (14 days) and A–G–H–I (12 days). What are the project duration and the slack for C and G? In a separate schedule revision with no delays, D and F are each shortened by one day. How much time does the project gain?

<details>
<summary>Answer key</summary>

1. Add training and acceptance-testing packages with owners or planned resources, deliverables and completion criteria. Start with functional size such as COSMIC CFP, since the use cases support a count before code exists. Estimate effort using any relevant functional productivity data or structured expert judgment, then revise when actual effort is available. The deadline is a constraint to test against the schedule.
2. **E + R + X = 3 CFP.** The administrator's ID crosses the boundary as an Entry, the system reads persistent data, and the record returns as an Exit. **(a) Performance (response time)** because 4 seconds exceeds 2 seconds. **(b) Security (authorization)** because a user outside the allowed role can access the record. Both constraints can affect effort and testing. The retrieval still has the three stated movements.
3. **14 days**, with **A–B–D–F–I** critical. C has **1 day** of total slack and G has **2 days**. After the change, the three path lengths are 13, 12 and 12 days. A–B–C–E–I becomes critical and the project gains **1 day**, even though two days were removed from the former critical path. [Lecture exercise, PDF pp. 57–64](Week%2010%20-%20Project%20Management_Part1.pdf#page=57)

</details>
