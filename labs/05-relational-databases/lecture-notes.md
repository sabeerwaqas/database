# Relational databases - lecture notes

**Related handout topics:** lectures 14-15

The relational model represents data as relations, commonly displayed as tables:

- A **relation** is the logical structure; a **tuple** is one row; an **attribute** is one column.
- An attribute has a **domain**, the set or type of values it may hold.
- A **primary key** identifies each tuple. A primary-key value must be unique and cannot be `NULL`.

## Useful table properties

- Store one value in each cell; represent multiple values with a related table rather than a list inside one cell.
- Use distinct column names and keep values in each column within its domain.
- The order of rows and columns does not define the meaning of the relation.
- Ensure that each row can be distinguished from every other row, usually with a primary key.

SQL systems can permit duplicate rows unless constraints prevent them, so use keys and other constraints to preserve the intended relational design.

## Apply this to the Candidate scheme

Treat each listed property as a column, choose a suitable domain for each, and create four complete tuples. When drawing the table, keep each value under the attribute it describes.

## Check yourself

- Does every column have one clear meaning?
- Are all values in a column from the same domain?
- Can two rows be confused because no key distinguishes them?

Continue with the [assignment](assignment-05.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
