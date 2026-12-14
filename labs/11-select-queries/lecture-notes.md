# Select queries - lecture notes

**Read in order:** Lecture 28 (selecting columns and rows), then Lecture 29 (conditions).
**Handout pages:** Lecture 28, pp. 210-214; Lecture 29, pp. 215-219.

## Lecture 28 - Retrieve the information you need

The basic query shape is:

```sql
SELECT column_list
FROM table_name
WHERE row_condition;
```

`FROM` identifies the source; `WHERE` filters input rows; `SELECT` chooses the output columns. Omit `WHERE` if all rows are wanted. Use a table alias to make longer queries easier to read:

```sql
SELECT c.CourseCode AS Code, c.Title
FROM Course AS c;
```

`DISTINCT` removes duplicate result rows. If selecting one column, it returns each value once. Use it when uniqueness is part of the desired output, not merely to hide an unexpected join or data issue.

## Lecture 29 - Filter with conditions

Comparison operators include `=`, `<>`, `<`, `>`, `<=`, and `>=`. Combine conditions with `AND`, `OR`, and `NOT`; use parentheses when mixed conditions could be ambiguous.

```sql
WHERE Credits >= 3 AND Department = 'Computing'
WHERE StartTime BETWEEN '09:00' AND '12:00'
WHERE Name LIKE 'Dr.%'
WHERE Building IN ('A', 'B')
```

`BETWEEN` includes both endpoints. `IN` checks membership in a list. In SQL Server, `%` in a `LIKE` pattern matches zero or more characters; `_` matches exactly one character.

`NULL` means a value is missing or unknown, not zero or an empty string. Test it with `IS NULL` or `IS NOT NULL`; comparisons such as `Phone = NULL` do not work. Conditions involving `NULL` may be unknown, so a `WHERE` clause does not keep those rows.

Store dates and times using date/time types. Comparing text values that look like dates or times can give misleading results because text ordering is not necessarily chronological.

## A reliable query routine

1. Identify the source table and the exact columns needed.
2. Translate each requirement into a condition.
3. Use parentheses for mixed `AND`/`OR` logic.
4. Check boundary values and missing data.
5. Run the query and compare a few returned rows with the requirement.

Continue with the [assignment](assignment-11.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
