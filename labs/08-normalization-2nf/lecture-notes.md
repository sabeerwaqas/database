# Normalization to 2NF - lecture notes

**Read in order:** Lecture 18 (normalization idea), Lecture 19 (dependencies and 1NF), then the 2NF section of Lecture 20.
**Handout pages:** Lecture 18, pp. 162-163; Lecture 19, pp. 164-168; Lecture 20, pp. 169-171.

Normalization is a design process for organizing facts so they are not unnecessarily repeated. Redundant storage creates anomalies: updating one copy but not another, being unable to add a fact until an unrelated fact exists, or deleting a row and accidentally losing another fact.

## Lecture 18 - The motivation

A relation should store facts that belong together. When one table mixes facts about different things, the same fact may be copied into many rows. Normalization uses dependencies and keys to find where a relation should be split.

## Lecture 19 - Functional dependencies and 1NF

A **functional dependency** `X -> Y` says that whenever two rows have the same value of `X`, they must also have the same value of `Y`. It is a rule about the real data, not merely a pattern that happens to appear in a small sample. `X` is the determinant; `Y` is determined by it.

If `MemberID -> MemberName`, a member identifier determines one member name. If the key is `(MemberID, CourseID)`, then an attribute such as `Result` may depend on the pair, while `MemberName` depends only on `MemberID`.

**First normal form (1NF)** requires one value per cell and no repeating groups. If a row stores several phone numbers in one field, represent each phone value as a separate row or in a related table.

## Lecture 20 - Second normal form

A relation is in **2NF** when it is already in 1NF and each non-key attribute depends on the *whole* candidate key. The important case is a composite key. A dependency on only part of a composite key is a **partial dependency**.

Suppose a registration table is keyed by `(LearnerID, WorkshopID)`. `LearnerName` depends on `LearnerID` alone, not on the full pair. Storing that name on every workshop registration repeats the same learner fact. Separate learner details from registration details; keep `LearnerID` in the registration relation as a foreign key.

### A practical 2NF procedure

1. Confirm every cell is atomic (1NF).
2. Identify candidate keys and list the functional dependencies.
3. For each composite key, find attributes determined by only part of it.
4. Move those attributes with their determinant into a separate relation.
5. Retain the determinant in the original relation as a foreign key.
6. Verify that joining the decomposed relations still reconstructs the facts without inventing combinations.

A single-attribute key cannot have a partial-key dependency, but the relation may still violate 3NF.

## Check your understanding

- What does `X -> Y` mean?
- Why can a partial dependency cause an update anomaly?
- Is 1NF alone enough to guarantee 2NF?

Continue with the [assignment](assignment-08.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
