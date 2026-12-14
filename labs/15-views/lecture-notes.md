# Views - lecture notes

**Related handout topics:** lectures 39-40

A view is a named query that can be used like a table in later queries. A regular SQL Server view stores its definition rather than a separate, automatically refreshed copy of the result.

```sql
CREATE VIEW ABlockClasses AS
SELECT ClassID, CourseCode, Venue
FROM Class
WHERE Venue = 'A Block';
```

Query it with `SELECT` to check the rows and columns it exposes. A view can:

- present only the columns and rows a task or user needs;
- hide complexity by giving a query a useful name;
- limit which base-table data is exposed to a user.

Views do not replace the base tables. Changes to base data are reflected when a regular view is queried. SQL Server has additional rules for updating views, especially when they join or aggregate data; this lab only requires reading from a filtered view.

Continue with the [assignment](assignment-15.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
