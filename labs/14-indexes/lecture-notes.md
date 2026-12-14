# Indexes - lecture notes

**Related handout topics:** lectures 37-38

An index is an additional structure the database can use to find rows without scanning every row in a table. It is most useful on columns frequently used to search, join, or sort.

```sql
CREATE INDEX IX_Example_Code
ON Example (Code ASC);
```

Add `UNIQUE` when duplicate indexed values must be rejected:

```sql
CREATE UNIQUE INDEX UX_Example_Code
ON Example (Code DESC);
```

A composite index stores a key made from multiple columns. Uniqueness applies to the **combination** of those values, not necessarily to each column by itself. Column order matters for how the index can be used.

Indexes trade storage and write-time maintenance for faster reads. Inserts, updates, and deletes may take longer because the index must also be maintained. Create indexes to support a real query need, not on every column by default.

Before creating a unique index on existing data, check whether any duplicate key values already exist; SQL Server will reject the index if they do.

Continue with the [assignment](assignment-14.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
