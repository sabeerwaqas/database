# Aggregation and grouping - lecture notes

**Related lecture:** Lecture 30.
**Handout pages:** pp. 220-225.

Aggregate functions summarize a set of rows into a value. They are useful for questions such as “How many records are there?” or “What is the average for each department?”

## Lecture 30 - Aggregate functions and grouping

## Common aggregate functions

- `COUNT(*)` counts rows, including rows with `NULL` in some columns.
- `COUNT(column)` counts non-`NULL` values in that column.
- `COUNT(DISTINCT column)` counts distinct non-`NULL` values.
- `MIN` and `MAX` return the smallest and largest values.
- `SUM` adds numeric values; `AVG` calculates their average.

Most aggregate functions ignore `NULL` values. Consider whether missing values should affect the interpretation of the result.

## One summary for the whole table

Without `GROUP BY`, an aggregate summarizes all qualifying rows:

```sql
SELECT COUNT(*) AS WorkshopCount,
       AVG(Fee) AS AverageFee
FROM Workshop;
```

## One summary per group

`GROUP BY` divides rows that share the grouping values into groups, then computes an aggregate for each group:

```sql
SELECT Category, AVG(Fee) AS AverageFee
FROM Workshop
GROUP BY Category;
```

Each selected expression must either be aggregated or be included in `GROUP BY`. Otherwise SQL Server cannot decide which value to show for a group.

## Filter before or after grouping?

`WHERE` filters individual rows **before** the groups are formed. `HAVING` filters completed groups, so it can test an aggregate:

```sql
SELECT Category, COUNT(*) AS WorkshopCount
FROM Workshop
WHERE Fee > 0
GROUP BY Category
HAVING COUNT(*) >= 2;
```

Think of the steps in this order: filter rows with `WHERE`, form groups, calculate aggregates, then filter groups with `HAVING`. Do not use `HAVING` as a substitute for a row-level `WHERE` condition.

## Check your query

- Should the result be one summary or one summary per category?
- Do you mean to count rows or only non-missing values in a column?
- Are non-aggregate selected columns included in the grouping?
- Does each condition belong in `WHERE` or `HAVING`?

Continue with the [assignment](assignment-12.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
