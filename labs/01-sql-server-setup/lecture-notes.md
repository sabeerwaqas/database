# SQL Server setup - lecture notes

**Read in order:** Lecture 24 (SQL Server context), then Lecture 25 (SQL foundations).
**Handout pages:** Lecture 24, pp. 191-195; Lecture 25, pp. 196-200.

This lab prepares the tools for later SQL practice. The handout edition is older, so use its ideas for context and follow the included [installation guide](installation-guide.docx) for the actual SQL Server 2019 and SSMS steps.

## Lecture 24 - SQL Server in the database environment

A database application has three cooperating parts:

1. The **database** is the organized collection of related data.
2. The **DBMS** stores that data, checks rules, and processes database requests.
3. Applications and users send requests to the DBMS and use its results.

In this course, Microsoft SQL Server is the DBMS. The **Database Engine** is the service that stores databases and runs SQL. **SQL Server Management Studio (SSMS)** is a client application: it connects to the engine, shows database objects, and provides a place to write queries. Installing SSMS without an engine gives you a client that has nothing local to connect to.

The handout introduces SQL Server as the practical environment after discussing physical database design. For this setup lab, the useful takeaway is to distinguish the DBMS from the tool used to manage it.

## Lecture 25 - First SQL concepts

SQL is the language used to define structures and ask the DBMS to work with data. A database table has named columns; each column has a data type and each row contains one record.

Two command families used immediately in the labs are:

- **DDL** defines database objects, for example `CREATE TABLE`.
- **DML** reads or changes table rows, for example `SELECT` and `INSERT`.

The data type is part of the column's meaning. Choose a numeric type for a count, a date/time type for a date or time, and a text type for a name. A type restricts which values can be stored and helps the DBMS handle them correctly.

## Set up and verify

1. Install the Database Engine and SSMS using the installation guide.
2. Connect SSMS to the engine you installed.
3. Open a query window and run `SELECT 1;`.
4. Create a practice database and confirm that it appears in the object list.

## Check your understanding

- Which component stores data and executes SQL? Which component provides the graphical query editor?
- Why is a date column better represented as a date type than as arbitrary text?
- What should you test before starting the SQL assignments?

Continue with the [assignment](assignment-01.docx) or return to the [lab guide](README.md).

Source: original study notes based on the [CS403 handout](../../resources/CS403-handouts.pdf).
