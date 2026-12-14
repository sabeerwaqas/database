# Relational algebra - lecture notes

**Read in order:** Lecture 16 (purpose), Lecture 17 (basic operators), then the join section of Lecture 18.
**Handout pages:** Lecture 16, pp. 146-147; Lecture 17, pp. 148-156; Lecture 18, pp. 157-161.

Relational algebra is a formal way to describe retrieval from relations. Each operation returns a new relation and leaves its input relation unchanged. Because the output is still a relation, operations can be nested.

## Lecture 16 - Why relational algebra?

The relational model has both a structure (relations) and ways to manipulate them. Relational algebra describes *how* to obtain a result through a sequence of operations. SQL will provide a practical language for expressing similar requests later.

## Lecture 17 - The basic operations

The five basic operations are selection, projection, union, set difference, and Cartesian product. Selection and projection use one relation; the other three combine two.

### Selection: choose rows

The Greek letter `sigma` (`σ`) filters tuples using a condition. It preserves the input columns.

```text
σ_Salary > 50000(Employee)
```

This means: keep employee rows whose salary is above the threshold.

### Projection: choose columns

The Greek letter `pi` (`π`) returns only named attributes.

```text
π_Name, Department(Employee)
```

Projection may remove duplicate rows because a relation is a set. In contrast, selection does not remove columns.

### Union and set difference

`R ∪ S` returns tuples found in either relation. `R − S` returns tuples in `R` but not `S`. Both require **union compatibility**: the relations must have the same degree, and corresponding columns must have compatible domains. Set results do not contain duplicate tuples.

### Cartesian product and combining operations

`R × S` pairs every row of `R` with every row of `S`. If `R` has `m` rows and `S` has `n`, the product has `m × n` row combinations. It can become very large, so it is usually followed by a condition that keeps meaningful pairs.

Operations can be nested. For example, filter employees to one department, then project just their names. Keep any attribute needed by a later operation until that operation has been applied.

## Lecture 18 - Joins connect related rows

A join combines rows from two relations according to a condition. An equi-join matches equal key values; a natural join also avoids repeating the shared attribute in the result. Outer joins keep unmatched rows from one or both sides and fill missing-side columns with `NULL`. A semi-join returns matching rows from one side only.

These join forms are built from the basic relational operations and prepare you for the SQL join lab.

## Check your understanding

- Which operator filters rows? Which operator selects columns?
- Why can two relations with different column types not be unioned?
- How many row combinations can a product of 3 rows and 4 rows produce?

Continue with the [assignment](assignment-07.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
