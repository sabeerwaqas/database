# Views with conditions - lecture notes

**Read in order:** Lectures 39-40 (views and their behavior). Lecture 41 is optional background on physically stored/materialized results.
**Handout pages:** Lectures 39-40, pp. 280-287; optional Lecture 41, pp. 288-292.

This lab combines a view with a scalar subquery. Review the [views lesson](../15-views/lecture-notes.md) first if the idea of a named query is new.

## Lectures 39-40 - Aggregate conditions in views

## Use an aggregate subquery as a condition

A scalar subquery returns one value. An aggregate such as `AVG` over a table without `GROUP BY` can provide that value for comparison:

```sql
CREATE VIEW AboveAverageProducts AS
SELECT ProductName, Sale_Price, Stock_Qty
FROM Products
WHERE Sale_Price > (
    SELECT AVG(Sale_Price)
    FROM Products
);
```

The inner query calculates one average. The outer query tests each row against it and exposes only the requested columns. The `>` operator means strictly above; use `>=` only if rows equal to the average should also appear.

## Understand when the result changes

A regular view stores the query definition. When queried, SQL Server uses current table data, so changes to prices can change both the average and which rows qualify. If the table is empty, `AVG` returns `NULL`; a comparison with that value is unknown and no row qualifies.

The handout introduces materialized views as a way to store a query result physically. That is a different design from an ordinary view and requires refresh/maintenance behavior. Treat it as optional theory here; SQL Server's indexed views have their own rules and are not needed for this exercise.

## Check the result

1. Run the view definition.
2. Query the view and verify its column list.
3. Independently calculate or inspect the average used by the condition.
4. Check that every included row is strictly above it and every excluded row is not.

Continue with the [assignment](assignment-16.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
