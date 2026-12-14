# Normalization to 2NF - lecture notes

**Related handout topics:** lectures 18-20

Normalization organizes relations to reduce repeated facts and avoid inconsistent inserts, updates, or deletes.

## Start with dependencies

A functional dependency `X -> Y` means that a value of attribute set `X` determines one value of `Y`. A candidate key is a minimal set of attributes that determines all the attributes in a relation.

Before checking 2NF, ensure the relation is in **1NF**: each cell contains one value, with no repeating groups. A relation is in **2NF** when it is in 1NF and every non-key attribute depends on the whole candidate key, not just part of a composite key. If every candidate key is a single attribute, there can be no partial-key dependency.

## Decompose a partial dependency

1. Identify the candidate key, especially if it is composite.
2. Find non-key attributes determined by only part of that key.
3. Move those attributes into a new relation with the determinant as its key.
4. Keep the determinant in the original relation as a foreign key.
5. Confirm that the decomposition retains the original facts and relationships.

## Check yourself

- Is the starting relation in 1NF?
- Does every non-key attribute require the complete key?
- Would a fact still need to be repeated across many rows?

Continue with the [assignment](assignment-08.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
