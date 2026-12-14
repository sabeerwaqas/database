# Lab 16 - Views with conditions

**Optional handout references:** lectures 39-41 (views, view characteristics, and materialized views)

Read the [lecture notes](lecture-notes.md) for views that use aggregate conditions.

Use the Products table in the [assignment](assignment-16.docx) to create a view containing `ProductName`, `Sale_Price`, and `Stock_Qty` for products whose sale price is above the table's average sale price.

Use a subquery to calculate the average and compare each product's price to it. Query the view to verify the selected rows, then review the [solution](solution-16.docx).
