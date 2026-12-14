# Data flow diagrams - lecture notes

**Read in order:** Lecture 05, then Lecture 06.
**Handout pages:** Lecture 05, pp. 50-62; Lecture 06, pp. 63-69.

These lectures move from understanding a system to drawing how information moves through it. A DFD is a model of information flow, not a screen mock-up, program flowchart, or list of decisions.

## Lecture 05 - System study and DFD foundations

Before designing a database, learn how the organization works. Identify the users, the activities they perform, the information they need, and how information moves between parts of the system. Requirements gathered from interviews, observation, or existing documents inform the design.

A typical development path is:

1. Study the current environment and requirements.
2. Model the required data and processes.
3. Choose and implement a logical and physical database design.
4. Build and test the applications that use it.
5. Operate, maintain, and improve the system.

The DFD is a communication tool during system study. It keeps attention on the source, transformation, storage, and destination of data. A DFD does not specify detailed program control or decision logic.

### DFD building blocks

- **External entity:** a person, organization, or other system outside the modeled boundary.
- **Process:** transforms data; name it with an action, such as `Record order`.
- **Data flow:** an arrow labeled with the information moving, such as `Order details`.
- **Data store:** information retained for later use, such as `Orders`.

An arrow should represent data, not an unexplained action. A process should have meaningful input and output: if data enters and leaves unchanged, ask what transformation the process represents.

### Context and level 0

A **context diagram** shows the entire system as one process and the external entities that exchange information with it. It deliberately omits internal data stores and internal process detail.

A **level 0 DFD** opens that single process into the system's main activities. It can show multiple processes, data stores, and external entities. Keep the diagram at a useful level: too much detail makes it hard to understand; too little hides major work.

## Lecture 06 - Decomposing a process

A **detailed DFD** expands one level 0 process when its internal work needs explanation. It is optional; create one only where the extra detail helps. Number child processes to show which parent they expand: if process `2.0` is expanded, its steps may be `2.1`, `2.2`, and `2.3`.

The detailed diagram must agree with its parent. The external inputs and outputs of the expanded process should still make sense when the child processes are considered together. Keep each diagram readable and name all processes, stores, entities, and flows clearly.

## Worked example: equipment booking

At context level, model `Equipment Booking System` as one process. A `Student` sends a `Booking request` and receives a `Booking result`; a `Staff member` sends `Equipment availability` and receives a `Booking schedule`.

At level 0, split the system into `Check availability`, `Record booking`, and `Prepare schedule`. Add an `Equipment` store and a `Bookings` store only when the process needs to read or retain those facts.

## Check your understanding

- Why are there no data stores in a context diagram?
- What should stay consistent between a context diagram and level 0?
- When is it useful to expand a level 0 process into a detailed DFD?

Continue with the [assignment](assignment-02.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
