# Relational databases - lecture notes

**Read in order:** Lecture 14 (the relational model), then Lecture 15 (relation properties and integrity).
**Handout pages:** Lecture 14, pp. 124-131; Lecture 15, pp. 132-139.

The ER model is useful for describing a system; the relational model gives a practical logical structure for organizing its data. It represents data with relations, usually displayed as tables.

## Lecture 14 - Relations, tuples, attributes, and domains

A **relation** has a schema (its named attributes and their domains) and a set of tuples (its current data). In a table view:

- each **column** is an attribute;
- each **row** is a tuple or record;
- each **cell** contains one attribute value;
- a **domain** restricts the kind of value valid in a column.

For example, `Book(BookID, Title, PublishedYear)` has three attributes. A row is one book; `PublishedYear` should contain a year-like value, not a title.

The relational model is useful because its table structure is easy to understand and its operations have precise rules. ERD entity types become relations, and relationships are represented through keys and related relations.

### Relation properties to remember

1. One cell contains one value; a list of several phone numbers should not be packed into one cell.
2. Attribute names are distinct within a relation.
3. Values in a column come from that column's domain.
4. Row order and column order do not change the relation's meaning.
5. A relation is a set of distinct tuples.

Pure relational theory treats duplicate tuples as impossible. SQL tables can contain duplicates if no key or other constraint stops them, so declare constraints that match the intended design.

## Lecture 15 - Size, keys, and integrity

The **degree** of a relation is its number of attributes; its **cardinality** is its number of tuples. These words are different from relationship degree/cardinality in ER modeling.

A **foreign key** in one relation refers to a primary key in another. The referenced relation is the foreign key's home relation. The key columns need compatible domains even if their names differ.

Two important rules protect correctness:

- **Entity integrity:** no component of a primary key may be `NULL`.
- **Referential integrity:** a foreign key must match a referenced key or, when optional, be `NULL`.

Also choose domains and nullability from requirements. `NOT NULL` marks required data; a `DEFAULT` can supply a sensible value when one is omitted. A domain or check rule prevents values outside the allowed set.

The conceptual ERD is translated into a logical relational design before implementation in a particular DBMS. This separation lets the design be reviewed independently of a SQL Server-specific implementation.

## Apply to the Candidate relation

Write the scheme first, then make one column for each attribute and one row for each tuple. Select a key that identifies each candidate and use values that obey the declared domains.

## Check your understanding

- What is the degree and cardinality of a table with 4 columns and 10 rows?
- What is the difference between a primary key and a foreign key?
- Why is `NULL` not a valid primary-key value?

Continue with the [assignment](assignment-05.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
