# Deliverable 2 relational mapping draft

This mapping starts from the submitted ER diagram and the follow-up review. In the revised Chen diagram, keep Appointment as a weak entity, dash-underline `history_no` as its partial key, and keep its identifying relationship to Vehicle. In the mapping, VIN and `history_no` together identify the appointment.

| Relation | Attributes | Keys and references |
| --- | --- | --- |
| Customer | customer_id, first_name, last_name, email, password_hash | PK customer_id. Unique email. |
| CustomerPhone | customer_id, phone_number | PK (customer_id, phone_number). FK customer_id → Customer. |
| Vehicle | vin, customer_id, plate, brand, model, production_year | PK vin. Required FK customer_id → Customer. Unique plate. |
| Mechanic | employee_id, full_name, hire_date | PK employee_id. |
| MechanicExpertise | employee_id, expertise | PK (employee_id, expertise). FK employee_id → Mechanic. |
| SeniorMechanic | employee_id | PK and FK employee_id → Mechanic. |
| Supervision | subordinate_id, supervisor_id | PK subordinate_id and FK to Mechanic. Required FK supervisor_id → SeniorMechanic. |
| Appointment | vin, history_no, scheduled_at, problem_description, status, arrival_mileage_km, responsible_mechanic_id | PK (vin, history_no). FK vin → Vehicle. Required FK responsible_mechanic_id → Mechanic. Arrival mileage can be unknown. |
| ServiceType | service_code, name, standard_price, recommended_interval_km | PK service_code. Recommended interval is optional. |
| AppointmentService | vin, history_no, service_code, agreed_price | PK (vin, history_no, service_code). Composite FK (vin, history_no) → Appointment. FK service_code → ServiceType. |
| AppointmentWork | vin, history_no, employee_id, hours_worked | PK (vin, history_no, employee_id). Composite FK (vin, history_no) → Appointment. FK employee_id → Mechanic. |

The draft assumes only the vehicle's registered owner books appointments and ownership history is outside scope. It omits a separate Books relationship. It also assumes a service code appears at most once per appointment and each mechanic's work is recorded as one total per appointment.

The proposed senior subtype allows a senior to have zero subordinates and guarantees that every recorded supervisor is senior. A mechanic without a Supervision row has no supervisor. The agreed price follows the brief's requirement to store the agreed price on each appointment service. The appointment total is calculated from those stored prices.

If we retain the customer's request, add nullable `requested_mechanic_id` on Appointment as an FK to Mechanic. The responsible mechanic remains required. The draft derives mechanic–vehicle work history from AppointmentWork and Appointment. Confirm whether there is any independent mechanic–vehicle assignment to track.

Document the reminder as behavior scheduled one day before the appointment. A record of messages sent would be a separate design choice. The SQL phase still needs a numbering workflow and checks for minimum participation where foreign keys alone do not enforce it.
