# Deliverable 1: initial review

Review of the one-page scanned submission against `deliverable-1.pdf` and `project-overview.pdf`. This is formative feedback, not a predicted grade. Some handwritten cardinality labels are difficult to interpret, and the diagram appears to put the number of related objects at the opposite entity end; confirm the notation used in class before interpreting every label. The scan contains an ER diagram and one assumption, but no relational mapping is visible. If a separate mapping page exists, add it before concluding it was omitted.

## What is working

- The main entities — Customer, Vehicle, Appointment, Mechanic and Service Type — are present. VIN, customer ID, employee ID and service code are identified, and email and plate are marked as unique/key candidates.
- Appointment is shown as a weak entity with an identifying relationship to Vehicle, which fits numbering appointments separately within each vehicle's history.
- Customer phone numbers and mechanic expertise are drawn as multivalued attributes; hours worked is attached to the mechanic–appointment relationship. Responsible assignment and actual work are represented separately.
- The service–appointment relationship has an agreed price, and standard price belongs to the service type. The distinction is important even though the agreed-price notation needs correction.

## Priority corrections and questions

1. **Relational mapping:** The scanned page shows none. The assignment requires a complete schema with primary and foreign keys. In particular, the weak appointment's natural key is `(VIN, history_number)`, and this full key must be carried into association tables and their foreign keys. A primary key enforces uniqueness, not consecutive numbering; separately decide how numbering is assigned.
2. **Participation and cardinality:** Clearly label each *entity's own* participation using the lecture's notation. The intended limits are: Customer `(1,N)` vehicles and Vehicle `(1,1)` customer; Vehicle `(0,N)` appointments and Appointment `(1,1)` vehicle; Appointment `(1,N)` service types and Service Type `(0,N)` appointments; Appointment `(1,1)` responsible mechanic and Mechanic `(0,N)` responsible appointments; Appointment and Mechanic `(0,N)` on actual work. Some labels in the scan appear reversed or inconsistent; the notation convention should be checked before attributing each one to an error.
3. **Agreed price:** It appears as a dashed oval, the usual notation for a derived attribute. The scenario says it is stored for each appointment–service pair and can differ from standard price; use a normal relationship attribute. Appointment total is the derived sum and should not be stored.
4. **History number:** Mark it as the appointment's partial key (typically dashed underline in lecture notation). VIN plus this number identifies an appointment; the number alone does not.
5. **Responsible versus requested mechanic:** The customer–mechanic “is requested” relationship does not identify the appointment for which the request was made. The scenario requires exactly one responsible mechanic per appointment; it does not explicitly require retaining whether or whom the customer requested. If request history is kept, associate an optional requested mechanic with each appointment and state the assumption. Do not equate responsible assignment with actual work.
6. **Redundant mechanic–vehicle relationship:** The extra “works on” relationship directly between Mechanic and Vehicle is derivable through actual work on Appointment and its Vehicle. Keeping both without a separate meaning can create inconsistent facts; remove it unless a distinct business rule is justified.
7. **Supervision:** Model a recursive relationship with clearly labelled supervisor and subordinate roles: each mechanic has zero or one supervisor; a supervisor may supervise zero or many. Only senior mechanics may supervise, so represent senior status/subtype and explain how that restriction is enforced. Avoid assuming every mechanic must have a supervisor.
8. **Attributes and optionality:** Customer full name should show first and last name. Recommended mileage interval is optional; arrival mileage can be unknown before arrival and for a cancelled appointment. Do not confuse appointment history number with mileage. `vehicle name` on Appointment appears unnecessary because the appointment identifies its vehicle. Record the allowed statuses and unique email/license plate constraints explicitly.
9. **Customer booking:** Since each vehicle has an owner, a direct Customer–Appointment booking relationship may be derivable if only the owner books. If retaining it, state who may book and prevent it from conflicting with vehicle ownership. Do not impose a requirement that every customer has an appointment; only a vehicle is mandatory.
10. **Reminder:** Sending a reminder one day before is a behavior. It need not become a stored attribute or entity unless delivery tracking is an explicit design assumption; describe the scheduling responsibility separately.

## Mapping implications for the revision

A plausible starting point is CUSTOMER, CUSTOMER_PHONE, VEHICLE, APPOINTMENT, SERVICE_TYPE, APPOINTMENT_SERVICE, MECHANIC, MECHANIC_EXPERTISE and APPOINTMENT_WORK, plus an explicit senior representation if chosen. `APPOINTMENT_SERVICE` contains the agreed price; `APPOINTMENT_WORK` contains hours. This is a proposal to evaluate, not the final design or a substitute for the complete mapping.

Foreign keys and `NOT NULL` enforce the “exactly one” side in several relationships, but ordinary foreign keys alone do not guarantee that every parent has at least one child. For example, an appointment must have at least one service, yet creating parent and child requires an insertion workflow. MySQL enforcement must consider that workflow and deletion/update paths; a single trigger preventing deletion of the last service does not prevent an empty newly inserted appointment.

## Carry forward to Deliverable 2

Preserve the exact prompt and screenshots of relevant feedback. In the report, independently accept or reject each useful suggestion with reasons; do not represent a proposed decision as already made. Then draw the final diagram and mapping in lecture notation, implement the same design, and attempt the required complex queries yourself before seeking feedback.
