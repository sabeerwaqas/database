# Joins - lecture notes

**Related lecture:** Lecture 31.
**Handout pages:** pp. 226-237.

A join combines related rows from two relations. Usually a foreign key in one table refers to a primary key in another. The `ON` clause states which values match.

## Lecture 31 - Joining related tables

## Inner join

An `INNER JOIN` returns only row pairs that satisfy the join condition:

```sql
SELECT t.Name, c.CourseCode
FROM Teacher AS t
INNER JOIN Class AS c
    ON c.TeacherID = t.TeacherID;
```

Use aliases to make the source of each column clear. A missing or incorrect join condition can create a Cartesian product: every row from one table paired with every row from the other.

## Outer joins preserve unmatched rows

- **LEFT OUTER JOIN:** keeps every left-table row; unmatched right columns are `NULL`.
- **RIGHT OUTER JOIN:** keeps every right-table row; unmatched left columns are `NULL`.
- **FULL OUTER JOIN:** keeps all rows from both sides; missing-side columns are `NULL`.

Choose the join from the question. If the task asks to show every teacher, including teachers with no class, keep `Teacher` on the left and use a left join. If you only need records with a match, use an inner join.

## Additional patterns

A **self join** uses the same table twice under different aliases, such as pairing an employee with their manager. A **semi-join** conceptually returns rows from one side that have a match on the other, often written in SQL using `EXISTS`. A subquery can also be used when the result of one query is needed as input to another.

## Debug a join

1. Identify the primary-key/foreign-key pair or other intended match.
2. Write the join condition explicitly in `ON`.
3. Decide what should happen to unmatched rows.
4. Select only the columns needed and qualify any ambiguous names.
5. If too many rows appear, check for missing or non-unique match keys.

Continue with the [assignment](assignment-13.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
