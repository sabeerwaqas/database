# Create tables and insert data - lecture notes

**Related handout topics:** lectures 25-27 and 29

SQL separates defining database structures from working with their data:

- **DDL** defines objects such as databases and tables. `CREATE TABLE` defines columns, data types, and constraints.
- **DML** retrieves or changes rows. `INSERT` adds rows; `SELECT` reads them.

## Choose types and constraints

Use a type that matches the value: integer or decimal for numbers, `date`/`time` for temporal values, and `varchar`/`nvarchar` for text. Use a primary key to identify a row and `NOT NULL` when a value is required. Add foreign keys when a column refers to a key in another table.

```sql
CREATE TABLE Example (
    ExampleID int NOT NULL PRIMARY KEY,
    Label nvarchar(50) NOT NULL
);

INSERT INTO Example (ExampleID, Label)
VALUES (1, N'First row');
```

Listing the target columns in each `INSERT` makes the relationship between values and columns explicit. Insert parent rows before rows that reference them through foreign keys.

## Practice loop

Create the tables, insert the supplied records, then use a small `SELECT` to verify the result. If an insert fails, check column order, type compatibility, required values, and key uniqueness.

Continue with the [assignment](assignment-10.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
