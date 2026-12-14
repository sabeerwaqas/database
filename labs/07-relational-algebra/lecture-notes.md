# Relational algebra - lecture notes

**Related handout topics:** lectures 16-18

Relational algebra describes table operations. Each operation takes one or more relations and returns a new relation; it does not change the input relations.

## Operators in this lab

| Operator | Notation | What it does |
| --- | --- | --- |
| Selection | `sigma_condition(R)` or `σ_condition(R)` | Keeps rows of `R` that satisfy a condition. |
| Projection | `pi_columns(R)` or `π_columns(R)` | Keeps only the named columns. |
| Union | `R ∪ S` | Combines rows from two compatible relations. |

Selection changes which rows appear, not the set of columns. Projection changes the columns and may collapse duplicate rows because relations are sets. Union requires the relations to have the same number of columns with compatible domains in corresponding positions.

## Work expressions carefully

For each operator, write the resulting column headings first, then evaluate the rows. For a union, check compatibility before combining the tuples. Operators can be composed by using one operation's result as another operation's input.

Continue with the [assignment](assignment-07.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
