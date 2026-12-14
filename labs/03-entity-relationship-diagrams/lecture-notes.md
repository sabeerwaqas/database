# Entity-relationship diagrams - lecture notes

**Read in order:** Lecture 07 (entities and attributes), Lecture 08 (keys), Lecture 09 (relationships).
**Handout pages:** Lecture 07, pp. 70-79; Lecture 08, pp. 80-84; Lecture 09, pp. 85-90.

An ERD records what information a system must remember and how those facts are connected. It is a conceptual model: describe the requirements first, before committing to a particular DBMS or SQL schema.

## Lecture 07 - Entities and attributes

An **entity type** is a category of things with properties that matter to the system, for example `Order`. An **entity instance** is one particular order; the **entity set** is all orders currently represented. Decide what counts as an entity from the system's point of view: a property matters only if a requirement needs it.

A strong entity can be identified independently. A weak/dependent entity relies on another entity for existence or identification. In the handout's ER notation, an entity type is a rectangle; attributes are connected to it.

An **attribute** describes an entity or relationship. Common attribute choices:

- **Simple:** treated as one value, such as `OrderDate`.
- **Composite:** can be broken into meaningful parts, such as an address split into street and city.
- **Single-valued:** one value for an instance, such as a date of birth.
- **Multi-valued:** possibly several values, such as a person's phone numbers.
- **Stored or derived:** stored directly, or calculated from other data when needed.

Make the choice from the requirements. If an address must be searched by city, separate its useful parts instead of storing an opaque string. If a value changes naturally with time, consider whether storing it creates stale data.

## Lecture 08 - Keys identify instances

A **key** is an attribute or combination of attributes whose value identifies one instance.

- A **superkey** uniquely identifies an instance, but may contain unnecessary attributes.
- A **candidate key** is a minimal superkey.
- A **primary key** is the candidate key chosen as the main identifier.
- Other candidate keys are alternate keys.
- A **foreign key** refers to a key in another relation; it becomes important when the ERD is mapped to tables.

For example, `LibraryCardNumber` may uniquely identify a member while `Name` does not. A primary-key value must be present and unique. A composite key uses more than one attribute when no single attribute is sufficient.

## Lecture 09 - Relationships

A **relationship** is a meaningful association between entity types, such as `Member borrows Copy`. Give it a clear name and identify the participating entities. A role label clarifies an entity's part in a relationship, particularly in a recursive relationship such as an employee managing another employee.

Relationship **degree** counts participating entity types: unary (one type), binary (two), or ternary (three). **Cardinality** describes how many instances can be associated: one-to-one, one-to-many, or many-to-many. Minimum participation adds whether the association is optional (`0`) or required (`1`).

## Build an ERD

1. Extract candidate entities and attributes from the requirements.
2. Choose a key for each entity.
3. Connect entities with named relationships.
4. Add maximum cardinality and optional/mandatory participation at both ends.
5. Check every statement in the scenario against the diagram.

## Check your understanding

- Why is a person's name usually a poor primary key?
- How is a multi-valued attribute different from a relationship?
- What does `0..many` say that `1..many` does not?

Continue with the [assignment](assignment-03.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
