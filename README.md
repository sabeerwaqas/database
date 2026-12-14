# CS403 Database Management System - Practical Learning Path

This repository turns the CS403 practical assignments into a simple, ordered path. Each lab folder contains a guide, original lecture-by-lecture study notes in Markdown, the assignment, and its solution when one was provided.

## How to use this repository

1. Read the folder's `README.md` to understand the lab goal.
2. Read its `lecture-notes.md` from the first lecture heading to the last. The notes explain the relevant handout topics in a learner-first order and include the handout's printed page references.
3. Attempt `assignment-NN.docx` before opening `solution-NN.docx`.
4. For SQL labs, run your queries in SQL Server and keep your own scripts alongside your work.

The lecture numbers in each note are ordered study sections, not a requirement to watch the university videos. Some labs combine relevant topics from multiple handout lectures; the notes arrange those topics in the order needed for the practical work. The original handout remains available under [Course resources](#course-resources) for extra detail.

## Prepare before the SQL labs

Install SQL Server and SSMS any time before starting Lab 10:
[Lab 01 - SQL Server setup](labs/01-sql-server-setup/README.md).

## Practical learning sequence

Follow these labs in order. The progression starts with system modeling and database design, then moves to SQL and database features.

| Lab | Topic |
| --- | --- |
| [02 - Data flow diagrams](labs/02-data-flow-diagrams/README.md) | Context and level 0 DFDs |
| [03 - Entity-relationship diagrams](labs/03-entity-relationship-diagrams/README.md) | Entities, attributes, relationships |
| [04 - Supertypes and subtypes](labs/04-supertypes-and-subtypes/README.md) | ERD specialization and inheritance |
| [05 - Relational databases](labs/05-relational-databases/README.md) | Relations, tuples, and tables |
| [06 - ERD to relational model](labs/06-erd-to-relational-model/README.md) | Map an ERD to relations and keys |
| [07 - Relational algebra](labs/07-relational-algebra/README.md) | Selection, projection, and union |
| [08 - Normalization to 2NF](labs/08-normalization-2nf/README.md) | Functional dependencies and 2NF |
| [09 - Normalization to 3NF](labs/09-normalization-3nf/README.md) | Transitive dependencies and 3NF |
| [10 - Create and insert](labs/10-create-and-insert/README.md) | Define tables and insert records |
| [11 - Select queries](labs/11-select-queries/README.md) | Filter and retrieve records |
| [12 - Aggregation and grouping](labs/12-aggregation-and-grouping/README.md) | Aggregate functions, `GROUP BY`, `HAVING` |
| [13 - Joins](labs/13-joins/README.md) | Combine records from related tables |
| [14 - Indexes](labs/14-indexes/README.md) | Create unique indexes |
| [15 - Views](labs/15-views/README.md) | Create a filtered view |
| [16 - Views with conditions](labs/16-views-with-conditions/README.md) | Create a view using an aggregate condition |

## Course resources

- [CS403 handout](resources/CS403-handouts.pdf) - lecture notes used to identify the relevant topics.
- [CS403P practical lecture video](resources/CS403P-practical-lectures.mp4)
- [SQL Server 2019 tutorial](resources/sql-server-2019-tutorial.docx)
- [Sample practical paper](resources/sample-paper.docx)
- [Spring 2023 practical exam](resources/spring-2023-practical-exam.pdf)
- [Visio installation and usage files](resources/visio/)

SQL Server and SSMS are used in the supplied SQL assignments. The Visio materials are optional; any diagramming tool that supports the required notation can be used for DFDs and ERDs.
