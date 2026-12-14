# Views with aggregate conditions - lecture notes

**Related handout topics:** lectures 39-41

A view can use a query condition to expose only a useful subset of a base table. If the condition depends on an aggregate over the table, calculate that value in a subquery.

```sql
CREATE VIEW AboveAverageProducts AS
SELECT ProductName, Sale_Price, Stock_Qty
FROM Products
WHERE Sale_Price > (
    SELECT AVG(Sale_Price)
    FROM Products
);
```

The inner query returns one average value. The outer query compares each product's price to that value and includes only qualifying rows. Check that the subquery returns one scalar value and that the outer query selects exactly the columns the view should expose.

Because this is a regular view, the condition is evaluated against current table data when the view is queried. If product prices change, the average and the resulting rows may change too.

Continue with the [assignment](assignment-16.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
