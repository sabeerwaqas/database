# Data flow diagrams - lecture notes

**Related handout topics:** lectures 5-6

A data flow diagram (DFD) describes how information moves through a system. It focuses on inputs, transformations, storage, and outputs rather than program logic or screen layouts.

## Main elements

- **External entity:** a person or system outside the boundary that sends data to the system or receives data from it.
- **Process:** transforms incoming data into outgoing data. Give processes clear action names.
- **Data flow:** a labeled arrow showing what information moves and in which direction.
- **Data store:** information the system retains for later use.

## Two useful levels

- **Context diagram:** represent the whole system as one process. Show the external entities and the information exchanged with them. Keep internal processes and data stores out of this view.
- **Level 0 diagram:** break the system into its main processes and show the important data flows and stores. Keep the detail balanced: include the main work without turning the diagram into tiny implementation steps.

The inputs and outputs visible at the system boundary should remain consistent when moving from the context view to level 0. Decompose a level 0 process further only when more detail is useful.

## Apply this to a scenario

Underline the nouns that may be external entities or data stores, then identify the actions that transform information. Trace each flow from its source to its destination and label it with the information being passed.

## Check yourself

- Is the system represented by a single process in the context diagram?
- Does every arrow describe information rather than control or timing?
- Can each level 0 process be explained by its inputs and outputs?

Continue with the [assignment](assignment-02.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
