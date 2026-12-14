# Views - lecture notes

**Related lectures:** Lectures 39-40.
**Handout pages:** pp. 280-287.

A **view** is a named query that can be used in later queries as a virtual relation. In SQL Server, a regular view stores its query definition; it does not normally store an independent, automatically refreshed copy of the result.

## Lectures 39-40 - Views and their behavior

## Why use a view?

A view can:

- show only the rows and columns relevant to a task;
- provide a clear name for a reusable query;
- hide some details of the underlying tables from a user;
- simplify queries that would otherwise repeat the same logic.

The base tables remain the source of the data. When their values change, a regular view reflects those changes when queried.

## Create and query a view

```sql
CREATE VIEW ABlockClasses AS
SELECT ClassID, CourseCode, Venue
FROM Class
WHERE Venue = 'A Block';
```

Use the view in a query just as you would a table:

```sql
SELECT CourseCode, Venue
FROM ABlockClasses;
```

Test a view by checking both its columns and its rows. Confirm the filter expresses the requirement exactly.

## View limitations

Some simple views can be updated, but updates become restricted or ambiguous when a view combines tables, groups rows, or uses aggregate calculations. Treat the view as a read interface unless the task specifically asks you to update through it. `WITH CHECK OPTION` can restrict changes made through a view so that updated rows continue to satisfy its filter.

The handout also distinguishes views by how results are produced. For this lab, focus on ordinary SQL Server views and their query definitions; physically stored or indexed results have additional DBMS-specific behavior.

Continue with the [assignment](assignment-15.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
