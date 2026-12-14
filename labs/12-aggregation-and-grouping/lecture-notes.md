# Aggregation and grouping - lecture notes

**Related handout topic:** lecture 30

Aggregate functions summarize a set of rows into a value:

- `COUNT(*)` counts rows.
- `COUNT(column)` counts non-`NULL` values in that column.
- `MIN`, `MAX`, `SUM`, and `AVG` calculate a value from a column.

## One result per group

`GROUP BY` divides rows into groups that share the listed values, then calculates aggregates for each group. Every selected column that is not aggregated should be part of the grouping.

```sql
SELECT Department, AVG(Salary) AS AverageSalary
FROM Teacher
GROUP BY Department;
```

## Filter at the right stage

`WHERE` filters individual input rows before grouping. `HAVING` filters groups after aggregate values have been calculated:

```sql
SELECT Department, COUNT(*) AS TeacherCount
FROM Teacher
WHERE Salary > 50000
GROUP BY Department
HAVING COUNT(*) >= 2;
```

Read a grouped query in this order: choose rows, form groups, calculate aggregates, then keep groups that satisfy `HAVING`.

Continue with the [assignment](assignment-12.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
