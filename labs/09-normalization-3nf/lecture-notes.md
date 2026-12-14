# Normalization to 3NF - lecture notes

**Related handout topics:** lectures 19-21

3NF builds on 2NF. In practical terms, non-key attributes should describe the key, the whole key, and not another non-key attribute.

## Find a transitive dependency

Suppose `RecordID -> AdvisorID` and `AdvisorID -> Office`. Then `Office` is determined through another non-key attribute rather than directly by `RecordID`. Repeating the advisor's office for every record can lead to update anomalies.

To remove this pattern, keep the advisor's details in a separate relation keyed by `AdvisorID`, and store `AdvisorID` in the record relation as a foreign key. This example illustrates the pattern; use the dependencies stated in your assignment.

## Decomposition workflow

1. Confirm the relation is already in 2NF.
2. List the functional dependencies.
3. Find a non-key determinant that determines another non-key attribute.
4. Move the determinant and the attributes it determines into a separate relation.
5. Keep the determinant in the original relation as a foreign key and verify the link.

The goal is not to split tables arbitrarily. Preserve the original information while reducing repeated facts and the anomalies they cause.

Continue with the [assignment](assignment-09.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
