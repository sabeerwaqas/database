# Mapping an ERD to relations - lecture notes

**Related handout topic:** lecture 16

The ERD is a conceptual model. Mapping turns its entities and relationships into tables, columns, and key constraints that a relational database can implement.

## Mapping checklist

1. Create a relation for each entity type. Its attributes become columns and its identifier becomes the primary key.
2. For a **one-to-many** relationship, put the primary key from the one-side into the many-side as a foreign key.
3. For a **many-to-many** relationship, create a linking relation. Include the participating primary keys as foreign keys; together they often form its primary key. Put relationship-specific attributes in this relation.
4. For a **one-to-one** relationship, use a foreign key on the side where it best expresses required/optional participation. Add a uniqueness constraint if needed to enforce one-to-one.
5. For a supertype/subtype design, give each type a relation; use the supertype key in each subtype relation to identify and link the matching instance.

A foreign key must refer to an existing key in the parent relation (or be `NULL` when optional). Use `NOT NULL` when the relationship is mandatory.

## Validate the result

Every entity should have a relation, and every ERD relationship should have a corresponding foreign key or linking relation. Check that key placement matches the relationship's cardinality and optionality.

Continue with the [assignment](assignment-06.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
