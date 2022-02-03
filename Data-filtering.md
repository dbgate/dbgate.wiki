DbGate has powerful data filtering engine, allowing both very easy data filtering or complex conditions.

Data filters can used in many places in DbGate, but the most common place is filtering data grid.

[[img/filter.png]]

1. Write filter here. It could be text, which is searched in given column. If it is green, filter is correctly typed.
2. If red, there is error in filter and filter is  ignored.
3. Create filter from menu here, if you don't want to write it directly. It only helps you to create filtering expression, you can then modify it manually.
4. Choose values, which are used in this table.
5. Clear all filters
6. See active filters in one place (useful for wide tables, when you don't see all columns)

## Filter expressions
Expression syntax depends on column data type

### Text filters
- text - searches substring. Could be in 'single quotes' or "double quotes"
