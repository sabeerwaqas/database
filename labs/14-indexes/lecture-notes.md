# Indexes - lecture notes

**Read in order:** Lecture 37 (why indexes help), then Lecture 38 (index structures and choices).
**Handout pages:** Lecture 37, pp. 270-274; Lecture 38, pp. 275-279.

An index is an additional data structure that helps the DBMS locate rows without scanning an entire table. It is most useful for columns frequently used in search conditions, joins, or sorting.

## Lecture 37 - Index purpose and trade-offs

Think of an index like a book's index: it points from a searchable value to the place where the full record can be found. A **search key** is the indexed column or column combination; it does not have to be unique.

An index can speed up reads, but it costs storage and must be maintained when data changes. Too many indexes can slow inserts, updates, and deletes. Design an index for a real workload rather than adding one to every column.

## Lecture 38 - Common index choices

- A **unique index** enforces that its key value (or key combination) is unique.
- A **composite index** uses multiple columns. Its uniqueness applies to the whole combination, not automatically to each individual column.
- A **clustered index** determines how table rows are organized by the index key; a table can have only one clustered ordering.
- A **nonclustered index** is a separate lookup structure that points to table rows.
- Dense/sparse and primary/secondary are additional design distinctions discussed in the handout.

For a composite index, column order matters. An index on `(Department, LastName)` is not interchangeable with one on `(LastName, Department)` for every query; choose an order that supports the searches learners actually need.

## Create and evaluate an index

```sql
CREATE INDEX IX_Workshop_Category
ON Workshop (Category ASC);

CREATE UNIQUE INDEX UX_Workshop_Code
ON Workshop (WorkshopCode);
```

Before creating a unique index on existing data, check that duplicates do not already exist. SQL Server will reject an index whose uniqueness rule the current data violates.

## Check your understanding

- Why can adding an index make writes slower?
- Does a unique composite index require each individual column to be unique?
- Why might column order matter in a composite index?

Continue with the [assignment](assignment-14.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
