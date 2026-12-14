# Supertypes and subtypes - lecture notes

**Read in order:** Lecture 10 (relationship constraints and specialization), then Lecture 11 (inheritance and subtype rules).
**Handout pages:** Lecture 10, pp. 91-99; Lecture 11, pp. 100-109.

## Lecture 10 - Cardinality and dependency

Maximum cardinality answers “how many at most?” Minimum cardinality answers “how many at least?” Together they express both the shape of a relationship and whether it is optional.

For an `Employee`-`Team` relationship, a rule might say that a team can have many employees, while each employee belongs to at most one team. If an employee can exist before assignment, the employee-to-team participation has a minimum of zero; if assignment is required, the minimum is one. Determine these rules from the real system, not from the drawing layout.

A dependent entity may rely on another entity to exist or to be identified. This distinction matters later: the database must prevent a dependent row from pointing to a parent that does not exist.

## Lecture 11 - Generalization and inheritance

A **supertype** collects the common attributes of a family of entity types. A **subtype** represents a more specific kind and inherits the supertype's identifier and common properties.

Example:

```text
Person(PersonID, Name, Phone)
  Customer(PersonID, LoyaltyLevel)
  Courier(PersonID, VehicleType)
```

`Name` and `Phone` belong to `Person` because both roles share them. `LoyaltyLevel` and `VehicleType` remain on the subtype where each has meaning. A relationship attached to `Person` can apply to the more specific person roles as well.

### Two constraints describe the subtype set

- **Completeness:** *total* means every supertype instance must be in at least one subtype; *partial* means some may be in none of the modeled subtypes.
- **Disjointness:** *disjoint* means an instance can be in only one subtype; *overlapping* means it may belong to more than one.

These are separate decisions. For instance, a set of roles could cover every person (total) while still allowing a person to hold two roles (overlapping).

A **subtype discriminator** is a value or rule used to identify which subtype an instance belongs to, such as a `PersonType` value. It is useful when the system has a clear classification field.

## Model a specialization

1. Find the shared identity and attributes.
2. Place the shared information in the supertype.
3. Add a subtype only for genuinely distinct roles or properties.
4. Decide total/partial and disjoint/overlapping from the requirements.
5. Check whether each relationship belongs to the supertype or only a subtype.

## Check your understanding

- Does a subtype inherit the supertype's identifier?
- Can a specialization be total and overlapping at the same time?
- Why should subtype rules come from requirements rather than diagram convenience?

Continue with the [assignment](assignment-04.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
