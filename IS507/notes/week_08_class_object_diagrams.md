# Week 8: Class and object diagrams

Source: [revised Week 8 lecture](Week%208%20-%20OO%20Analysis%20and%20Design-Modelling-Class-ObjectDiagrams_revised.pdf), PDF pages 3–60. The remaining pages introduce state diagrams; those are outside the student-reported Quiz 4 scope.

## Purpose and perspective
Object-oriented analysis models the application domain; object-oriented design models a system to implement requirements. Objects have identity, local state and operations; they can request services from other objects. Abstraction selects relevant features, encapsulation groups state and behavior behind an interface, and inheritance shares features through a hierarchy.

A **class diagram** describes classes and possible relationships: a structural view. An **object diagram** shows particular objects, their values and links in a snapshot; it can illustrate or test whether a class model accommodates an example. A use case focuses on an actor's interaction with a system toward a goal; a DFD shows movement and transformation of data. These views complement one another.

## Classes and objects
- A class describes objects sharing attributes, operations, relationships and meaning. An object is an instance with its own identity, even when its attribute values match another object's.
- A class box can contain its name, attributes and operations. An attribute names a property; an object gives it a value. An operation describes what can be done; a method is its implementation for a particular class. Polymorphism permits the same operation to have different implementations.
- An object box is labeled `objectName:ClassName`, with the label underlined; `:ClassName` is an anonymous object. Its attribute compartment can show values. The lecture normally displays operations on classes, not individual objects. UML uses a colon, despite a wording error on lecture PDF page 11.

## Relationships
- An **association** relates classes; a **link** connects specific objects as an instance of an association. Names and role names can clarify meaning; role names are especially useful for relationships between objects of the same class.
- Multiplicity near one end counts how many objects at that end can relate to **one object at the opposite end**. `1` means exactly one, `0..1` optional, `*` or `0..*` zero or more, `1..*` one or more, and `3..5` three to five inclusive. A snapshot illustrates possible counts but cannot by itself prove all permitted minimums or maximums.
- A plain many-valued association end is unordered and unique by default. `{ordered}` preserves order without duplicates; a bag allows duplicates without order; `{sequence}` permits duplicates and preserves order.
- An **association class** attaches a class box by a dashed line to an association when properties describe the relationship itself. The lecture notes that a pair of objects occurs at most once per association; repeated separate occurrences may instead need an ordinary class representing each occurrence.
- A **qualifier** in a small box at the source end filters the target for a given source object and qualifier value; the resulting multiplicity may still be `0..1` or another value dictated by the rules.
- **Generalization** uses a hollow triangle pointing to the superclass; subclasses inherit common features and may add specialized features.
- **Aggregation** is a whole–part association, shown with a hollow diamond at the whole; parts may outlive it. **Composition** uses a filled diamond at the whole and entails exclusive ownership at a time and strong lifecycle responsibility. The lecture also allows responsibility to be transferred; do not infer composition merely from the phrase “has a.”
- A constraint expresses an additional business rule, commonly in braces near the relevant element.

## Approach to a scenario
1. Establish the analysis scope. Identify significant domain concepts and distinguish them from external systems, interfaces, events and simple values.
2. Make candidate classes from recurring meaningful nouns; remove duplicates and irrelevant details. Identify relevant attributes and, where useful, responsibilities/operations.
3. Identify meaningful relationships using the scenario's verbs. Name roles when they clarify who does what.
4. For each association, read both directions and determine minimum and maximum from the requirements. Mark assumptions rather than inventing facts.
5. Consider inheritance or whole–part relationships only when their meaning is supported. Consider a relationship class or ordinary event/transaction class when the relationship has its own data or repeated occurrences.
6. Test the class model against a small object snapshot and against important cases in the requirements. A model is an abstraction, so include what the requested scope requires, not every noun.

## Course exercise patterns
The lecture asks students to derive classes from object diagrams (PDF pages 47–52), complete an air-transport class diagram and construct a round-trip object snapshot (pages 53–56), and model school and file-system domains (pages 57–60). Unknown object values can be marked `?` as the round-trip exercise directs.
