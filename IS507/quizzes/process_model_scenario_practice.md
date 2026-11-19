# Process Model Selection: Scenario Practice

Based on lecturer guidance reported by the student on October 21, 2026. These are generated practice questions, not past exam questions. Use the models covered in the [Week 2](../notes/week_02_lecture_slides.md) and [Week 3](../notes/week_03_lecture_slides.md) notes.

For each scenario, **choose the best-fitting software process model and explain why without repeating the question**. Name one primary model and connect its mechanisms to the decisive constraints. Aim for 2–4 sentences; this is a practice suggestion, not an official length requirement.

## Questions

### 1. Documented complete handover

A supplier must replace an internal payroll system. Calculation rules and interfaces are agreed, the technology is familiar, and the schedule has been assessed as feasible. The customer requires signed requirements and design documents at sequential approval gates, followed by one complete accepted handover. Early partial releases offer no business value. Which model fits best, and why?

### 2. Deadline with staged delivery

A university needs course search and enrollment working in eight weeks. Its requirements are agreed, but reporting and timetable personalization can be delivered next term. Each release must include user instructions and test evidence. The team cannot build the entire feature set within eight weeks. Which model fits best, and why?

### 3. Technical investment risk

A manufacturer is funding software that depends on an unproven image-recognition algorithm operating on low-power hardware. Missing its accuracy or response-time targets would make the product unusable. The sponsor wants evidence of feasibility before approving each larger funding commitment. Which model fits best, and why?

### 4. Unclear requirements before commitment

Several departments disagree about approval workflows for a new service portal. They struggle to evaluate written descriptions but can attend demonstrations. Before approving production development, the sponsor requires an agreed specification. It authorizes a short discovery phase whose experimental code must be discarded. Which model fits the discovery phase best, and why?

### 5. Changing priorities with required documentation

A small experienced team is developing a customer-support tool. A customer representative can review working increments every two weeks and reorder priorities as usage data arrives. Internal policy requires maintained API documentation and release notes for every release. Which approach fits best, and why?

### 6. Verification before release

A controller has stable requirements and known interfaces. The customer requires documented links from each requirement and design level to corresponding tests, with test planning beginning during specification and design. Only a fully verified release may be accepted. Which model fits best, and why?

---

## Suggested Answers — Attempt the Questions First

These answers illustrate the intended reasoning. A defensible alternative must explain how it satisfies the decisive constraints; the suggestions are not an official marking scheme.

1. **Waterfall model.** Sequential specification, design, implementation, and testing support the required document approvals and complete handover. Stable requirements and familiar technology reduce the likelihood of costly changes after those approvals.

2. **Incremental model.** Prioritizing a usable enrollment core allows the first release to target the deadline while deferring optional functions to later increments. Including documentation and testing in each increment preserves the release conditions; the core scope must still be feasible within eight weeks.

3. **Spiral model.** Risk assessment and targeted experiments in each cycle can test accuracy and performance before larger investment. Review points let the sponsor continue, revise the approach, or stop based on feasibility evidence.

4. **Throwaway prototyping.** Demonstrating disposable workflow prototypes lets stakeholders evaluate alternatives and resolve ambiguity before baselining the specification. The prototypes support requirements discovery; production development follows after agreement.

5. **Agile development using Scrum.** Short feedback cycles and backlog reprioritization let the team adapt delivery to observed needs. Including API documentation and release notes in the Definition of Done makes those work products part of every completed increment.

6. **V-Model.** Pairing specification and design levels with corresponding test activities supports early test planning and traceability. Verification evidence can be collected against those planned tests before acceptance.

## Practice Feedback

Check whether the answer names a suitable model, explains how a specific mechanism addresses the decisive constraints, and avoids restating the prompt. A list of scenario facts or generic praise such as “it is flexible and efficient” does not provide a causal justification.
