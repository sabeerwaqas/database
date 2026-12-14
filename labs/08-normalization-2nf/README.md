# Lab 08 - Normalization to 2NF

**Optional handout references:** lectures 18-20 (functional dependencies and normal forms)

Read the [lecture notes](lecture-notes.md) for a short path from functional dependencies to 2NF.

The [assignment](assignment-08.docx) starts with a relation in 1NF and asks you to convert it to 2NF.

Identify the composite key and the functional dependencies first. Then look for non-key attributes that depend on only part of that key, and decompose the relation to remove those partial dependencies while retaining the information. Compare your decomposition with the [solution](solution-08.docx).
