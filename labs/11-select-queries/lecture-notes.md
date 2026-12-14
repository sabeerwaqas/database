# Select queries - lecture notes

**Related handout topics:** lectures 28-29

The basic query shape is:

```sql
SELECT column_list
FROM table_name
WHERE row_condition;
```

- `SELECT` chooses which columns to return.
- `FROM` identifies the source table or tables.
- `WHERE` filters rows before they are returned; omit it when all rows are wanted.
- `DISTINCT` removes duplicate result rows (or duplicate values when selecting one column).

## Common filters

```sql
WHERE Age >= 18
WHERE StartTime BETWEEN '09:00' AND '12:00'
WHERE Name LIKE 'Dr.%'
WHERE Phone IS NULL
```

`BETWEEN` includes both endpoints. In SQL Server, `%` in a `LIKE` pattern matches any number of characters and `_` matches one character. `NULL` needs `IS NULL` or `IS NOT NULL`; ordinary equality comparisons with `NULL` do not work as expected.

Choose only the columns needed, and test the filter condition against a few sample rows to make sure it describes the requirement.

Continue with the [assignment](assignment-11.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
