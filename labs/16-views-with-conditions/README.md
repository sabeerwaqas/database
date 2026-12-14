# Lab 16 - Views with conditions

**Handout references:** lectures 39-40 (views and their characteristics). Lecture 41's materialized-view discussion is optional background and is not required for this lab.

Read the [lecture notes](lecture-notes.md) for views that use aggregate conditions.

Use the Products table in the [assignment](assignment-16.docx) to create a view containing `ProductName`, `Sale_Price`, and `Stock_Qty` for products whose sale price is above the table's average sale price.

Use a subquery to calculate the average and compare each product's price to it. Query the view to verify the selected rows, then review the [solution](solution-16.docx).
