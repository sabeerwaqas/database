# SQL Server setup - lecture notes

**Related handout topics:** lectures 24-25

## What you are setting up

- **SQL Server Database Engine** stores databases and executes SQL statements.
- **SQL Server Management Studio (SSMS)** is a graphical client for connecting to the engine, exploring databases, and running queries. Installing SSMS alone does not install the database engine.
- A **database** groups objects such as tables, views, and indexes. A **table** stores rows using a defined set of columns.

## A simple first run

1. Install SQL Server and SSMS using the supplied [installation guide](installation-guide.docx).
2. Open SSMS and connect to the local database engine.
3. Create a small practice database, then open a query window for it.
4. Run `SELECT 1;` to confirm that the connection can execute a query.
5. Continue to Lab 10 to create tables and work with data.

Use the guide's troubleshooting instructions if the local engine does not start or SSMS cannot connect. The handout's SQL Server setup discussion is older; prefer the included current installation guide for installation steps.

## Check yourself

- Can you distinguish the database engine from SSMS?
- Can you connect to your local instance and execute a query?

Continue with the [assignment](assignment-01.docx) or return to the [lab guide](README.md).

Source: original summary of related topics in the [CS403 handout](../../resources/CS403-handouts.pdf).
