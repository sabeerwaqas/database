# Entity-relationship diagrams - lecture notes

**Related handout topics:** lectures 7-9

An entity-relationship diagram (ERD) captures the important data concepts in a system before choosing a database product or writing SQL.

## Build the model

1. **Entity type:** a category of things the system needs to remember, such as a customer or order. An entity instance is one particular member of that category.
2. **Attribute:** a fact stored about an entity. Give each attribute an appropriate name and domain (the kind of values it may contain).
3. **Key:** one or more attributes that identify an instance uniquely. A composite key uses multiple attributes; a primary key is the candidate key selected to identify rows.
4. **Relationship:** a meaningful association between entity types. Name it with a verb phrase and determine its cardinality, such as one-to-one, one-to-many, or many-to-many.

An entity type is usually drawn as a rectangle and a relationship as a diamond in the notation used by the handout. Show optional or mandatory participation when it matters to the requirements.

## Design reminders

- Model only facts relevant to the system's requirements.
- Use attributes for facts about an entity; use a relationship for an association between entities.
- Identify keys early so similar entities can be distinguished.
- A weak entity depends on another entity for its existence or identification; make that dependency visible.

## Apply this to a scenario

Extract candidate entities and attributes from the scenario, identify a key for each entity, then describe each relationship in both directions. Check that the diagram can represent every stated requirement.

## Check yourself

- Can each entity instance be identified without relying on a possibly repeated name?
- Are relationship names and cardinalities clear?
- Does every attribute belong to an entity or relationship for a reason?

Continue with the [assignment](assignment-03.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
