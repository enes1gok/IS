# IS503 — Quiz 1

[Original ODTUClass attempt review](https://odtuclass2026f.metu.edu.tr/mod/quiz/review.php?attempt=18182&cmid=58009) · Saved October 20, 2026.

**17 questions · 23 original images · Completed attempt**

Includes all answer choices, your selections, the official correct answers, and all available review feedback. Option letters below follow the displayed order in this attempt and were added for reference. All diagrams and image-based choices are saved locally.

- **Status:** Finished
- **Started:** Tuesday, October 20, 2026, 11:33 AM
- **Completed:** Tuesday, October 20, 2026, 12:01 PM
- **Duration:** 28 mins 57 secs
- **Grade:** 7.67 out of 10.00 ( 76.73 %)

[Open the formatted offline HTML version](quiz_01.html).


## Question 1

**Result:** Correct · 0.50 points out of 0.50

Which of the following is **NOT** a motivation for using a database system instead of a file-based system?

### Answer choices

**A.**

A database maintains its own description and metadata, making it self-descriptive

**B.**

Applications are insulated from the physical details of how the data is stored

**C.** **[Your selection · Correct answer]**

Direct file access allows faster input/output operations

**D.**

Different users can have customized views of the same data

**E.**

Data can be shared among many users with proper transaction control

**Your selected option(s):** C  
**Correct option(s):** C

### Official correct answer and feedback

Your answer is correct.

The **real motivations** for using a DBMS are:

- Self-describing nature (metadata inside the system)

- Data abstraction and independence (programs not tied to data structure)

- Multi-user access with controlled transactions

- Multiple user views

**Direct file access allows faster input/output operations** is **not** a reason to use a database system. In fact, file systems can sometimes perform raw read/write operations faster because they don’t carry the overhead of transactions, concurrency control, recovery, or security. A DBMS introduces extra layers (metadata management, query processing, integrity checks, concurrency mechanisms, etc.). These make operations **safer, more reliable, and more manageable**, but not necessarily faster.

The correct answer is: 

Direct file access allows faster input/output operations


## Question 2

**Result:** Correct · 1.00 points out of 1.00

A gym database has the entities **Members**, **Fitness Packages**, and **Trainers**.

- Each member must purchase at least one fitness package to join the gym, but they may also purchase multiple packages if they wish.

- A fitness package may be supervised by multiple trainers.

- A fitness package may exist in the system without being purchased by any member, and it may also exist without having a trainer assigned to it yet.

- Every trainer must be assigned to at least one fitness package.

**Which of the following diagrams best illustrates this relationship?**

### Answer choices

**A.**

![Quiz diagram or table](assets/quiz_01/q02_answer_182419_6fb3cc21.png)

**B.**

![Quiz diagram or table](assets/quiz_01/q02_answer_182420_4f5f8e74.png)

**C.** **[Your selection · Correct answer]**

![Quiz diagram or table](assets/quiz_01/q02_answer_182421_25699aa5.png)

**D.**

![Quiz diagram or table](assets/quiz_01/q02_answer_182422_0cb7f85c.png)

**E.**

![Quiz diagram or table](assets/quiz_01/q02_answer_182423_62ac3230.png)

**Your selected option(s):** C  
**Correct option(s):** C

### Official correct answer and feedback

Your answer is correct.

The correct answer is: 

![Quiz diagram or table](assets/quiz_01/q02_answer_182421_25699aa5.png)


## Question 3

**Result:** Partially correct · 0.17 points out of 1.00

An airline database stores scheduled flights. In the table, a flight code such as TK 2120 is stored in two separate columns: Airline_code (TK) and Flight_no (2120). Different airlines may use the same Flight_no (TK 2120 and PC 2120 are two different flights), and each flight code is operated once every day. FLIGHT is modeled as a strong entity type. The table shows the current state of FLIGHT.

![Quiz diagram or table](assets/quiz_01/q03_questiontext_68992_0619d72f.png)

**Which of the following statement(s) is/are TRUE? (Select all that apply)**

### Answer choices

**A.** **[Your selection]**

{Airline_code, Flight_no} is a key.

**Review feedback for this choice:**

Each flight code is operated every day, so the same Airline_code and Flight_no appear on different dates: TK 2120 appears on both 2026-10-05 and 2026-10-06. Since two rows share these values, the set is not even a superkey, so it cannot be a key.

**B.** **[Correct answer]**

{Airline_code, Flight_no, Flight_date} is a key.

**C.** **[Your selection · Correct answer]**

{Airline_code, Flight_no, Flight_date, Gate} is a superkey, but not a key.

**Review feedback for this choice:**

The set contains the key {Airline_code, Flight_no, Flight_date}, so it is a superkey. It is not a key because it is not minimal: Gate can be removed and the remaining attributes still identify each flight uniquely.

**D.**

{Gate} is a partial key, because every Gate value in the table is different.

**E.** **[Your selection · Correct answer]**

If FLIGHT were modeled as a weak entity type owned by AIRLINE, {Flight_no, Flight_date} would be its partial key.

**Review feedback for this choice:**

A partial key distinguishes the weak entities that belong to the same owner. Within one airline, Flight_no alone is not enough, because the same flight number is operated every day. Flight_date alone is not enough either, because an airline operates many different flights on the same day. Since each flight code is operated only once per day, the combination of Flight_no and Flight_date is unique within an airline. Together with the owner’s key Airline_code, it identifies each flight in the whole database.

**F.** **[Your selection]**

{Airline_code, Flight_no, Departure_airport} is a superkey.

**Review feedback for this choice:**

This set does not include the date, and nothing guarantees that the same flight code departs from a different airport on different days; in fact, a flight code normally departs from the same airport every day. The same combination of values can therefore appear for flights on different days, so the set is not a superkey.

**G.** **[Your selection · Correct answer]**

Every key is a superkey, but not every superkey is a key.

**Review feedback for this choice:**

A key is defined as a minimal superkey, so every key is also a superkey. A superkey, however, may contain extra attributes that are not needed for uniqueness. For example, adding Gate to {Airline_code, Flight_no, Flight_date} still gives a superkey, but not a key, because Gate can be removed without losing uniqueness.

**H.** **[Your selection · Correct answer]**

If every flight (each row) also had a system-generated unique Flight_ID, Flight_ID would also be a key.

**Review feedback for this choice:**

A value that is unique for every row is a superkey, and a superkey consisting of a single attribute is automatically minimal, so Flight_ID would be a key. {Airline_code, Flight_no, Flight_date} would remain a key as well: an entity type can have more than one key.

**I.** **[Correct answer]**

{Airline_code, Flight_no, Flight_date} is a minimal key.

**J.**

{Airline_code, Flight_no, Flight_date, Gate} is a minimal key.

**Your selected option(s):** A, C, E, F, G, H  
**Correct option(s):** B, C, E, G, H, I

### Official correct answer and feedback

Your answer is partially correct.

The correct answers are: {Airline_code, Flight_no, Flight_date} is a key., {Airline_code, Flight_no, Flight_date, Gate} is a superkey, but not a key., If FLIGHT were modeled as a weak entity type owned by AIRLINE, {Flight_no, Flight_date} would be its partial key., Every key is a superkey, but not every superkey is a key., If every flight (each row) also had a system-generated unique Flight_ID, Flight_ID would also be a key., {Airline_code, Flight_no, Flight_date} is a minimal key.


## Question 4

**Result:** Correct · 1.00 points out of 1.00

An online learning platform models course prerequisites with the ER diagram below. Min_grade is the minimum grade a student needs in the prerequisite course to take the advanced course.

![Quiz diagram or table](assets/quiz_01/q04_questiontext_68993_3ad5ff8e.png)

**Which of the following statement(s) is/are TRUE? (Select all that apply)**

### Answer choices

**A.** **[Your selection · Correct answer]**

“requires” is a recursive relationship type.

**Review feedback for this choice:**

A recursive (self-referencing) relationship type is one in which the same entity type participates more than once, in different roles. In “requires”, COURSE participates twice: once in the role of advanced course and once in the role of prerequisite.

**B.**

“requires” is an identifying relationship type.

**C.** **[Your selection · Correct answer]**

A course can have at most three prerequisite courses.

**Review feedback for this choice:**

In (min,max) notation, the pair written on the line of a role shows how many relationship instances each entity takes part in when it plays that role. The advanced course role has [0,3]: a course, as an advanced course, takes part in at most three “requires” instances, so it can have at most three prerequisites. The minimum 0 means a course may also have no prerequisites at all.

**D.**

A course can be a prerequisite of at most three courses.

**E.**

Every course must have at least three prerequisite courses.

**F.**

Min_grade describes a single course, so it should be moved to the COURSE entity.

**G.** **[Your selection · Correct answer]**

The cardinality ratio of “requires” is M:N.

**Review feedback for this choice:**

The cardinality ratio is determined by the maximum values. A course can have up to three prerequisites, and a course can be a prerequisite of many courses, so both maximums are greater than one. A maximum of three still counts as “many”, because the cardinality ratio only distinguishes between one and more than one. Therefore the ratio is M:N.

**Your selected option(s):** A, C, G  
**Correct option(s):** A, C, G

### Official correct answer and feedback

Your answer is correct.

The correct answers are: “requires” is a recursive relationship type., A course can have at most three prerequisite courses., The cardinality ratio of “requires” is M:N.


## Question 5

**Result:** Correct · 0.50 points out of 0.50

Match each EER diagram (P, Q, R, S) with the scenario it represents. Each scenario is used exactly once.

(E = superclass, S1/S2 = subclasses)

![Quiz diagram or table](assets/quiz_01/q05_questiontext_68818_608fc2ac.png)

### Available matching answers

- Zoo: an ANIMAL may be classified as NEWBORN or SENIOR, never both; most animals are neither
- Hotel: every ROOM must be either a STANDARD ROOM or a SUITE, never both
- Airline: an EMPLOYEE may be a PILOT, a FLIGHT INSTRUCTOR, or both; most employees (e.g., ground staff) are neither
- App store: every APP must be published on at least one platform (ANDROID APP, iOS APP); many apps are on both

### Your matches

P

→ **App store: every APP must be published on at least one platform (ANDROID APP, iOS APP); many apps are on both** (Correct)

Q

→ **Zoo: an ANIMAL may be classified as NEWBORN or SENIOR, never both; most animals are neither** (Correct)

R

→ **Hotel: every ROOM must be either a STANDARD ROOM or a SUITE, never both** (Correct)

S

→ **Airline: an EMPLOYEE may be a PILOT, a FLIGHT INSTRUCTOR, or both; most employees (e.g., ground staff) are neither** (Correct)

### Official correct answer and feedback

Your answer is correct.

The correct answer is: 

P → App store: every APP must be published on at least one platform (ANDROID APP, iOS APP); many apps are on both,

Q → Zoo: an ANIMAL may be classified as NEWBORN or SENIOR, never both; most animals are neither,

R → Hotel: every ROOM must be either a STANDARD ROOM or a SUITE, never both,

S → Airline: an EMPLOYEE may be a PILOT, a FLIGHT INSTRUCTOR, or both; most employees (e.g., ground staff) are neither


## Question 6

**Result:** Correct · 1.00 points out of 1.00

The ER diagram models a property-management company. Flats are numbered locally inside each building (Door_no 1, 2, 3 … starts again in every building).

![Quiz diagram or table](assets/quiz_01/q06_questiontext_68994_4419e94f.png)

**Which of the following statement(s) is/are TRUE? (Select all that apply)**

### Answer choices

**A.**

Door_no alone uniquely identifies a flat in the whole database.

**B.** **[Your selection · Correct answer]**

A flat is uniquely identified by the combination of Building_ID and Door_no.

**Review feedback for this choice:**

FLAT is a weak entity type owned by BUILDING. A weak entity is identified by combining the key of its owner with its own partial key. Building_ID identifies the building, and Door_no distinguishes the flats within that building, so together {Building_ID, Door_no} uniquely identifies every flat. In the relational schema, this combination becomes the primary key of the flat relation.

**C.**

BUILDING is a weak entity type, because it has total participation in “manages”.

**D.** **[Your selection · Correct answer]**

“contains” is an identifying relationship, and the participation of FLAT in it is total.

**Review feedback for this choice:**

“contains” is drawn with a double diamond: it is the identifying relationship that connects the weak entity type FLAT to its owner BUILDING. A weak entity cannot be identified without its owner, so it must always take part in its identifying relationship. Its participation is therefore total (double line, [1,1]).

**E.** **[Your selection · Correct answer]**

A building can be registered before any of its flats are entered into the database.

**Review feedback for this choice:**

BUILDING participates in “contains” with [0,N]. The minimum 0 means a building may exist without any flats related to it, so a building can be inserted before its flats. The reverse is not possible: a flat cannot be inserted before its owner building exists.

**F.**

The same flat can belong to two different buildings.

**G.**

A management company must manage at least one building.

**Your selected option(s):** B, D, E  
**Correct option(s):** B, D, E

### Official correct answer and feedback

Your answer is correct.

The correct answers are: A flat is uniquely identified by the combination of Building_ID and Door_no., “contains” is an identifying relationship, and the participation of FLAT in it is total., A building can be registered before any of its flats are entered into the database.


## Question 7

**Result:** Correct · 1.00 points out of 1.00

For each of the following scenarios, select the database concept that best describes the given situation. Each option is used at most once; some options are not used.

### Available matching answers

- weak entity
- identifying relationship
- primary key
- owner entity
- partial key
- recursive relationship

### Your matches

In an airport-operations database, each airport has a unique IATA code (e.g., IST, ESB). Gates are labeled A1, A2, B1, … and these labels repeat in every airport, so a gate can only be identified together with the airport it belongs to. In this design, the Airport entity represents…

→ **owner entity** (Correct)

In an online marketplace, several sellers may list products with the same name and brand (e.g., "Wireless Mouse – Logitech"). To tell them apart, each product listing is given a unique SKU (Stock Keeping Unit) code when it is created. Even if two listings share the same name, brand and price, the SKU uniquely identifies each listing in the system. SKU represents…

→ **primary key** (Correct)

In an online exam system, each exam has a unique Exam ID. The questions of an exam are numbered Q1, Q2, Q3, … and this numbering restarts in every exam. A question cannot exist without its exam, and its Question Number only distinguishes it from the other questions of the same exam. Question Number represents…

→ **partial key** (Correct)

In a cargo company's database, each shipment has a unique Tracking Number. The packages inside a shipment are numbered 1, 2, 3, … and a package gets its identity from the shipment it belongs to. The relationship that connects each package to its shipment, and through which the package is identified, is called…

→ **identifying relationship** (Correct)

### Official correct answer and feedback

Your answer is correct.

The correct answer is: In an airport-operations database, each airport has a unique IATA code (e.g., IST, ESB). Gates are labeled A1, A2, B1, … and these labels repeat in every airport, so a gate can only be identified together with the airport it belongs to. In this design, the Airport entity represents…

 → owner entity, In an online marketplace, several sellers may list products with the same name and brand (e.g., "Wireless Mouse – Logitech"). To tell them apart, each product listing is given a unique SKU (Stock Keeping Unit) code when it is created. Even if two listings share the same name, brand and price, the SKU uniquely identifies each listing in the system. SKU represents… 
 → primary key, In an online exam system, each exam has a unique Exam ID. The questions of an exam are numbered Q1, Q2, Q3, … and this numbering restarts in every exam. A question cannot exist without its exam, and its Question Number only distinguishes it from the other questions of the same exam. Question Number represents… 
 → partial key, In a cargo company's database, each shipment has a unique Tracking Number. The packages inside a shipment are numbered 1, 2, 3, … and a package gets its identity from the shipment it belongs to. The relationship that connects each package to its shipment, and through which the package is identified, is called…
 → identifying relationship


## Question 8

**Result:** Partially correct · 0.67 points out of 1.00

A translation agency records which translator translates which document into which target language. The ER diagram and the current relationship set of TRANSLATES are given below. Each translation task (one translator translating one document into one target language) has its own fee and deadline.

![Quiz diagram or table](assets/quiz_01/q08_questiontext_68995_6db70642.png)

**Current relationship set of TRANSLATES**

**![Quiz diagram or table](assets/quiz_01/q08_questiontext_68995_ae09c0a9.png)**

**Which of the following statement(s) is/are TRUE? (Select all that apply)**

### Answer choices

**A.** **[Your selection]**

TRANSLATES is a relationship type of degree 2.

**Review feedback for this choice:**

The degree of a relationship type is the number of entity types that participate in it. TRANSLATES connects three entity types (TRANSLATOR, DOCUMENT and LANGUAGE), so it is a ternary relationship of degree 3.

**B.** **[Your selection · Correct answer]**

fee is an attribute of TRANSLATES, because its value depends on the translator–document–language combination.

**Review feedback for this choice:**

Each translation task (one translator translating one document into one target language) has its own fee. The fee cannot be stored in TRANSLATOR, DOCUMENT or LANGUAGE alone, because the same translator, the same document or the same language can take part in many tasks with different fees. Since its value depends on the whole combination, fee is an attribute of the relationship TRANSLATES.

**C.**

Adding the instance (Ayşe (T1), D1, English) a second time, with a different fee, is allowed.

**D.** **[Your selection · Correct answer]**

Adding the instance (Mehmet (T2), D1, English) is allowed, even though D1 is already being translated into English by Ayşe.

**Review feedback for this choice:**

(Mehmet, D1, English) is a different combination from (Ayşe, D1, English), because the translator is different, so it is a new relationship instance. The diagram does not show any constraint that limits a document to a single translator per target language, so this instance is allowed.

**E.** **[Your selection · Correct answer]**

Every document stored in the database must take part in at least one TRANSLATES instance.

**Review feedback for this choice:**

DOCUMENT is connected to TRANSLATES with a double line, which means total participation: every document in the database must take part in at least one translation task.

**F.**

Every language stored in the database must be the target language of at least one translation.

**Your selected option(s):** A, B, D, E  
**Correct option(s):** B, D, E

### Official correct answer and feedback

Your answer is partially correct.

The correct answers are: fee is an attribute of TRANSLATES, because its value depends on the translator–document–language combination., Adding the instance (Mehmet (T2), D1, English) is allowed, even though D1 is already being translated into English by Ayşe., Every document stored in the database must take part in at least one TRANSLATES instance.


## Question 9

**Result:** Correct · 0.50 points out of 0.50

Consider a database for a car-service garage that tracks service visits. ServiceVisit entity includes the following attributes:

- Visit ID: A unique identifier for each service visit.

- Visit Date: The date the car was brought to the garage.

- Mechanics: Each visit is handled by one or more mechanics (e.g., an engine specialist and an electrician).

- Customer Address: Consists of the street, building number, district and city of the customer.

- Labor Cost: The cost of the work done during the visit.

- Parts Cost: The cost of the replaced parts.

- Total Cost: This attribute is calculated by adding the Labor Cost and the Parts Cost of the visit.

**According to given information, classify each of the attributes in the ServiceVisit entity with the best alternative.**

### Available matching answers

- derived
- simple
- composite
- multivalued

### Your matches

Visit ID

→ **simple** (Correct)

Visit Date

→ **simple** (Correct)

Mechanics

→ **multivalued** (Correct)

Customer Address

→ **composite** (Correct)

Labor Cost

→ **simple** (Correct)

Parts Cost

→ **simple** (Correct)

Total Cost

→ **derived** (Correct)

### Official correct answer and feedback

Your answer is correct.

The correct answer is: Visit ID → simple, Visit Date → simple, Mechanics → multivalued, Customer Address → composite, Labor Cost → simple, Parts Cost → simple, Total Cost → derived


## Question 10

**Result:** Correct · 0.50 points out of 0.50

The ER diagram below models a city volunteering platform. **Given the ER diagram, which of the provided options best represents the ideal relational database schema?**

![Quiz diagram or table](assets/quiz_01/q10_questiontext_68997_a16e7b7d.png)

### Answer choices

**A.** **[Your selection · Correct answer]**

![Quiz diagram or table](assets/quiz_01/q10_answer_182946_9185c161.png)

**B.**

![Quiz diagram or table](assets/quiz_01/q10_answer_182947_442f0f43.png)

**C.**

![Quiz diagram or table](assets/quiz_01/q10_answer_182948_1112ee81.png)

**D.**

![Quiz diagram or table](assets/quiz_01/q10_answer_182949_08890ca7.png)

**Your selected option(s):** A  
**Correct option(s):** A

### Official correct answer and feedback

Your answer is correct.

A volunteer can join many events ([0,N]) and an event can have many volunteers ([1,N]). Both maximums are N, so “joins” is an M:N relationship. An M:N relationship is mapped to a separate relation that contains the keys of both entity types as foreign keys, and together they form its primary key {VID, EID}, so each volunteer–event pair is stored once. The attribute hours also goes into this relation, because it describes a pair: how long a particular volunteer worked at a particular event.

The correct answer is: 

![Quiz diagram or table](assets/quiz_01/q10_answer_182946_9185c161.png)


## Question 11

**Result:** Correct · 0.16 points out of 0.16

**Mark each of the following statements as True or False.**

It is mandatory for every strong entity to be associated with a weak entity.

### Answer choices

**A.**

True

**B.** **[Your selection · Correct answer]**

False

**Your selected option(s):** B  
**Correct option(s):** B

### Official correct answer and feedback

The correct answer is 'False'.


## Question 12

**Result:** Incorrect · 0.00 points out of 0.16

A weak entity always needs a partial key to be uniquely identifiable.

### Answer choices

**A.** **[Your selection]**

True

**B.** **[Correct answer]**

False

**Your selected option(s):** A  
**Correct option(s):** B

### Official correct answer and feedback

The correct answer is 'False'.


## Question 13

**Result:** Correct · 0.16 points out of 0.16

A derived attribute does not have to be stored physically in the database.

### Answer choices

**A.** **[Your selection · Correct answer]**

True

**B.**

False

**Your selected option(s):** A  
**Correct option(s):** A

### Official correct answer and feedback

The correct answer is 'True'.


## Question 14

**Result:** Correct · 0.16 points out of 0.16

In an ER diagram, a relationship can link two or more entities at the same time.

### Answer choices

**A.** **[Your selection · Correct answer]**

True

**B.**

False

**Your selected option(s):** A  
**Correct option(s):** A

### Official correct answer and feedback

The correct answer is 'True'.


## Question 15

**Result:** Correct · 0.16 points out of 0.16

In some cases, a weak entity can be uniquely identifiable on its own.

### Answer choices

**A.**

True

**B.** **[Your selection · Correct answer]**

False

**Your selected option(s):** B  
**Correct option(s):** B

### Official correct answer and feedback

The correct answer is 'False'.


## Question 16

**Result:** Correct · 0.20 points out of 0.20

A relationship can have its own attributes in an ER diagram.

### Answer choices

**A.** **[Your selection · Correct answer]**

True

**B.**

False

**Your selected option(s):** A  
**Correct option(s):** A

### Official correct answer and feedback

The correct answer is 'True'.


## Question 17

**Result:** Incorrect · 0.00 points out of 1.00

An online learning platform (similar to Coursera) models enrolments with the ER diagram below. enrol_date is recorded when a student enrolls; grade is added later, when the student finishes the course. A student who gets a grade below 50 may enroll in the same course again, and the platform must keep the date and grade of every attempt. Courses are short and self-paced, so a student may retake a course immediately, even on the same day.

![Quiz diagram or table](assets/quiz_01/q17_questiontext_68862_926e953c.png)

Sample enrolment records:

![Quiz diagram or table](assets/quiz_01/q17_questiontext_68862_2a280c6c.png)

The ER design above cannot correctly store the data in the table. **Which of the following relational schemas best addresses this problem?**

### Answer choices

**A.** **[Your selection]**

![Quiz diagram or table](assets/quiz_01/q17_answer_182454_2f99d3e7.png)

**B.** **[Correct answer]**

![Quiz diagram or table](assets/quiz_01/q17_answer_182455_4482c635.png)

**C.**

![Quiz diagram or table](assets/quiz_01/q17_answer_182456_a9a23bf8.png)

**D.**

![Quiz diagram or table](assets/quiz_01/q17_answer_182457_c2745507.png)

**E.**

![Quiz diagram or table](assets/quiz_01/q17_answer_182458_20b04f27.png)

**Your selected option(s):** A  
**Correct option(s):** B

### Official correct answer and feedback

Your answer is incorrect.

The correct answer is: 

![Quiz diagram or table](assets/quiz_01/q17_answer_182455_4482c635.png)

