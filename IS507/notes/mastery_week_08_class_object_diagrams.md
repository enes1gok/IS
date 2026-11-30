# Week 8 mastery blueprint: Class and object diagrams

Sources: [Week 8 lecture](Week%208%20-%20OO%20Analysis%20and%20Design-Modelling-Class-ObjectDiagrams_revised.pdf), class and object diagrams section; [Assignment 4](../assignments/Assignment%204.pdf). Quiz scope supplied by student: class and object diagrams, 23 November 2026. See [lecture notes](week_08_class_object_diagrams.md) and [assignment brief](../assignments/assignment_04_class_diagram_brief.md).

## Core idea and prerequisites
Structural models describe classes, their properties and relationships; object diagrams show particular instances and links at a moment. Prerequisites: system boundaries, requirements, use cases and DFDs. Contrast the questions each model answers.

## Learning sequence
1. Objects, classes, identity, attributes and operations; compare use cases and DFDs.
2. Associations, links, roles and multiplicity; read both directions.
3. Construct class diagrams from requirements: attributes, operations, generalization, aggregation and composition.
4. Construct and validate object diagrams against a class model; infer cautiously from examples.
5. Association classes, qualifiers, constraints and ordered collections; mixed quiz problems.

## Notation and terminology
- Class: type describing shared attributes, operations and relationships. Object: distinguishable instance with values; underlined objectName:ClassName.
- Association: class-level relationship; link: connection between particular objects. Multiplicity appears at the end being counted, relative to one object at the opposite end.
- Generalization: hollow triangle points to superclass. Aggregation: hollow diamond at whole. Composition: filled diamond at whole; exclusive ownership and lifecycle dependence, with possible transfer as the lecture discusses.
- Association class: class box connected to association with a dashed line. Qualifier: small box at association end, used with source object to identify/filter targets. Constraints appear in braces.
- Operations belong to the class; object diagrams normally show values and links, not operations.

## Traps and question patterns
- Confusing class with object, association with link, or an attribute name with a specific value.
- Reading multiplicity from the wrong end, or assuming a snapshot establishes universal multiplicity.
- Treating a DFD flow as an object relationship or a process as automatically a class.
- Assuming every whole–part relationship is composition; check ownership and lifecycle.
- Attaching relationship-specific data to the wrong class; repeated interactions may need an ordinary class.
- Assuming missing requirements or inventing constraints without stating assumptions.

Expected practice: extract a class diagram from a scenario or sample objects; interpret multiplicities and inheritance; construct a consistent object snapshot; select and justify relationship types; critique an incorrect diagram. The lecture includes object-to-class, class-to-object, air-transport and filesystem exercises.

## Diagnostic record
- Strong starting intuitions: class as template and object as particular instance; association as a connection between particular objects; identify relevant entities in a scenario.
- Developing: distinguish a class diagram's descriptions of attributes and possible operations from a DFD's movement/transformation of data; distinguish an attribute from its value.
- Review: the driver/reservation answer correctly identifies one driver per reservation; the scenario said a driver *can* make many, so do not assume the minimum is one. Practice expressing both ends with explicit minimum and maximum.
- Next: Unit 1, comparing the structural view with use cases and DFDs using ChargeShare, then verify with a concrete classification question.
