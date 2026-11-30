# Assignment 4: ChargeShare analysis class diagram

Source: [Assignment 4](Assignment%204.pdf). This is an assignment brief and study aid, not a completed submission.

## Task and assessment
Draw an **analysis class diagram** for ChargeShare representing the real-world entities in the scenario. Show relationships, multiplicities, and applicable class attributes. The single diagram task is worth 100 points. The assignment does not explicitly require operations or an object diagram.

## Scenario and modeling evidence
The central platform, driver mobile app and staff web portal form the stated ChargeShare boundary; station controllers, the building EMS, payment gateway and SMS/email service are external. Analysis classes represent relevant domain information: an external actor or system does not automatically become an internal software component, and its role in an analysis model depends on the chosen scope.

The scenario describes drivers, vehicles and connector compatibility; sites and charging points; site affiliations and approval; access hours, tariffs and capacity; reservations and waiting-list offers; payment tokens, preauthorizations, charges and receipts; charging sessions and meter readings; and fault/technician handling. These are **candidate concepts**, not a mandated class list. Choose classes and attributes based on identity, relationships and information the system must represent.

Rules to test against the model include: an affiliation may be pending, approved or rejected; reservations require successful preauthorization and a final availability check; a session becomes active only after controller acknowledgement; a driver may charge immediately without a reservation; and completed sessions use final meter readings and payment capture. The system stores a payment token, not card details. Requirements for waiting-list expiry, fees, priority and capacity affect the domain but need not all be encoded as classes or multiplicity; capture relevant constraints or explain assumptions.

Beware of forcing every session to have a reservation: immediate charging is permitted. The scenario does not specify every minimum, maximum or lifecycle rule, so label defensible assumptions and avoid treating an example as proof of a universal constraint.

## Submission instructions
Submit one DOC, DOCX or PDF file, with drawings embedded and the student's name on the first page; no cover page is necessary. Hand-drawn scans or diagrams made with any tool are permitted if readable and syntactically correct. The lecturer suggests explaining and justifying acceptable alternative interpretations. If using draw.io, retain the editable XML separately for future editing. No due date is specified in the supplied PDF.
