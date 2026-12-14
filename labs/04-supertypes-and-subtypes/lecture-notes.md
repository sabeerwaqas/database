# Supertypes and subtypes - lecture notes

**Related handout topics:** lectures 10-11

Use a **supertype** for attributes and relationships shared by a broad group. Use **subtypes** for specialized kinds of that group. A subtype inherits the supertype's common properties and adds its own specific properties.

For example, `Person` could contain a shared identifier and contact details, while `Customer` and `Courier` contain information specific to those roles. This avoids repeating common attributes and makes the role distinctions explicit.

## Constraints to decide

- **Completeness:** is every supertype instance required to belong to a subtype (total), or may some instances belong to none (partial)?
- **Disjointness:** can an instance belong to only one subtype (disjoint), or may it belong to several at once (overlapping)?

Choose these rules from the real requirements, not from the shape of the diagram. A relationship attached to the supertype is generally relevant to its subtypes as well.

## Apply this to an ERD

Move only genuinely shared attributes to the supertype. Keep role-specific facts on their subtype, then decide whether all people must have one of the modeled roles and whether the roles can overlap.

## Check yourself

- Does each subtype satisfy the definition of its supertype?
- Are shared attributes defined once?
- Have you stated the completeness and overlap rules?

Continue with the [assignment](assignment-04.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
