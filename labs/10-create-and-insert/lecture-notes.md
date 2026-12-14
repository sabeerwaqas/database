# Create tables and insert data - lecture notes

**Read in order:** Lecture 25 (SQL and data types), Lecture 26 (`CREATE TABLE`), then Lecture 29 (`INSERT`).
**Handout pages:** Lecture 25, pp. 196-200; Lecture 26, pp. 201-205; Lecture 29, pp. 215-219.

This lab moves from a logical table design to a working SQL Server database. The lectures below provide the SQL you need for defining tables and loading their first rows.

## Lecture 25 - SQL and data types

SQL statements can define structures or work with stored data:

- **DDL** (data definition language) defines objects such as databases and tables.
- **DML** (data manipulation language) reads and changes rows, for example with `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.

Choose a SQL Server type to fit each value. Common choices include `int` for whole numbers, `decimal(p,s)` for exact numeric values, `date` or `time` for temporal values, and `varchar(n)` or `nvarchar(n)` for text. `nvarchar` supports Unicode text. Avoid storing dates, times, or numbers as text when they need to be compared or calculated.

## Lecture 26 - Define a table

`CREATE TABLE` gives a table its columns, types, and integrity rules. Constraints make incorrect data harder to insert:

- `PRIMARY KEY` uniquely identifies a row and cannot be `NULL`.
- `NOT NULL` requires a value.
- `FOREIGN KEY` restricts references to rows that exist in a related table.
- `UNIQUE` prohibits duplicate values (or duplicate combinations for a multi-column constraint).
- `CHECK` enforces a condition; `DEFAULT` supplies a value when an insert omits that column.

```sql
CREATE TABLE Workshop (
    WorkshopID int NOT NULL PRIMARY KEY,
    Title nvarchar(80) NOT NULL,
    Fee decimal(8, 2) NOT NULL CHECK (Fee >= 0),
    StartsAt time NOT NULL
);
```

Design keys and relationships before inserting data. If one table references another, create and populate the referenced (parent) table first.

## Lecture 29 - Insert rows

Use an explicit column list so each value's destination is clear:

```sql
INSERT INTO Workshop (WorkshopID, Title, Fee, StartsAt)
VALUES (1, N'Query Basics', 25.00, '09:30');
```

Text literals use quotes; the `N` prefix marks a Unicode string literal. Each value must be compatible with its column type and satisfy all constraints. An omitted column must allow `NULL`, have a default, or otherwise SQL Server will reject the insert.

## Practice and debug

Create the tables in dependency order, insert the supplied records, then run a small `SELECT` to verify them. When a statement fails, check the exact error, column order, type compatibility, required values, duplicate keys, and foreign-key references.

Continue with the [assignment](assignment-10.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
