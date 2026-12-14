# Mapping an ERD to relations - lecture notes

**Related lecture:** Lecture 16.
**Handout pages:** pp. 140-147. Read this after the relational model and integrity constraints in Lecture 15.

Mapping turns a conceptual ERD into a relational schema. The key question is how each entity and relationship can be represented while preserving identity, cardinality, and optionality.

## Lecture 16 - Mapping relationships

## Map entities and attributes

Start with one relation per regular entity. Put its identifier in the primary-key position and add its simple attributes as columns. A weak/dependent entity needs the identifier of its owner as part of the way it is identified.

Relational columns hold atomic values:

- Break a composite attribute into its useful simple parts (for example, an address into street and city).
- Move a multi-valued attribute into a separate relation. Include the owner's key and the value; their combination can identify each value row.
- A derived value may be computed from stored facts instead of being stored redundantly.

## Map relationships by cardinality

### One-to-many

Put the primary key from the **one** side into the relation on the **many** side as a foreign key.

```text
Team(TeamID, TeamName)
Member(MemberID, Name, TeamID)
```

`Member.TeamID` refers to `Team.TeamID`. If every member must belong to a team, make the foreign key required; if assignment is optional, allow `NULL`.

### Many-to-many

Create a linking relation containing keys from both participating relations. These foreign keys usually form a composite primary key. Add attributes that describe the association to the linking relation, not arbitrarily to either parent.

### One-to-one

Use one relation's key as a foreign key in the other, typically on the side where participation is required. Add a uniqueness rule on that foreign key so that one parent cannot be linked to many rows.

### Unary and supertype relationships

A unary one-to-one or one-to-many relationship can use a foreign key that refers back to the same relation. A unary many-to-many relationship needs a separate link table. For a supertype/subtype design, the subtype relation carries the supertype key so the subtype instance has the same identity and a link to its common record.

## Validate the mapping

For every relation, mark its primary key and foreign keys. Check that a one-to-many key landed on the many side, every many-to-many association has a link relation, and required relationships use non-null foreign keys.

Continue with the [assignment](assignment-06.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
