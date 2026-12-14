# Normalization to 3NF - lecture notes

**Read in order:** Lecture 19 (dependencies and 1NF), Lecture 20 (2NF and 3NF), then Lecture 21 (normalization workflow).
**Handout pages:** Lecture 19, pp. 164-168; Lecture 20, pp. 169-175; Lecture 21, pp. 176-182.

Third normal form builds on the earlier steps. A useful design test is: each non-key fact should describe the key, the whole key, and nothing but the key.

## Lecture 19 - Dependencies and normal forms

A functional dependency `X -> Y` means that a value of `X` determines one value of `Y`. Dependencies come from rules in the system, not just from the rows in a small sample. A key determines every attribute in its relation.

**1NF** requires each cell to contain one atomic value. If a column contains a list of values, model those values separately.

## Lecture 20 - From 2NF to 3NF

First make sure the relation is in 2NF: it is in 1NF and every non-key attribute depends on the whole candidate key. With a single-column key, partial dependency cannot occur; with a composite key, check each part.

A relation is in **3NF** when it is already in 2NF and non-key attributes do not depend on other non-key attributes. A dependency from the key to one non-key attribute and then from that attribute to another non-key attribute is a **transitive dependency**.

For example:

```text
PurchaseID -> SupplierID
SupplierID -> SupplierName
```

If `SupplierName` is stored in every purchase row, the same supplier fact repeats. Correcting a supplier name then requires changing many purchase rows.

Separate the facts into `Supplier(SupplierID, SupplierName)` and `Purchase(PurchaseID, SupplierID)`. `SupplierID` remains in `Purchase` as a foreign key. The supplier name is stored once, while each purchase still identifies its supplier.

## Lecture 21 - Normalize systematically

Normalization is guided by functional dependencies that exist in the business rules. It is not a goal to split every table into the smallest possible pieces; the decomposition should preserve the facts and the relationships.

1. List each relation's candidate key or keys.
2. Record the dependencies that the requirements imply.
3. Check 1NF, then 2NF, then 3NF.
4. When a non-key determinant controls another non-key fact, move that fact with its determinant into a new relation.
5. Keep the determinant as a foreign key in the original relation.
6. Check that the design can still represent all required facts and that updates no longer require repeated edits.

The handout introduces BCNF and higher normal forms as extensions. For this lab, concentrate on understanding and applying 3NF.

## Check your understanding

- What is the difference between a partial and a transitive dependency?
- Why should `SupplierName` generally not be repeated in every purchase row?
- What role does the foreign key play after decomposition?

Continue with the [assignment](assignment-09.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
