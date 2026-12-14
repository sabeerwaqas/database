# Joins - lecture notes

**Related handout topic:** lecture 31

A join combines related rows from two tables. In most database designs, a foreign key in one table refers to a primary key in another.

```sql
SELECT t.Name, c.CourseCode
FROM Teacher AS t
INNER JOIN Class AS c
    ON c.TeacherID = t.TeacherID;
```

Use aliases to keep table references clear, and state the matching rule in `ON`. Omitting or writing an incorrect join condition can produce unintended combinations of rows.

## Which rows remain?

- **INNER JOIN:** only rows with a match on both sides.
- **LEFT OUTER JOIN:** every left-side row; unmatched right-side columns are `NULL`.
- **RIGHT OUTER JOIN:** every right-side row; unmatched left-side columns are `NULL`.
- **FULL OUTER JOIN:** every row from both sides; unmatched columns on the other side are `NULL`.

Before running a query, predict whether unmatched rows should appear. Then compare that expectation with the actual results.

Continue with the [assignment](assignment-13.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
