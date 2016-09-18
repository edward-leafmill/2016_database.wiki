# ONYL_FULL_GROUP_BY

The ONLY_FULL_GROUP_BY modes were added (by default) in MySQL 5.7.5.

> ONLY_FULL_GROUP_BY: Reject queries for which the select list, HAVING condition, or ORDER BY list refer to nonaggregated columns that are neither named in the GROUP BY clause nor are functionally dependent on (uniquely determined by) GROUP BY columns.

# History

Let's start with example!

```sql
SELECT OrderNumber, SKU, Count(*)
FROM ORDER_ITEM
GROUP BY OrderNumber
```

> It must collapse (“aggregate”) all rows of the same group to form one row; this row should have, according to the columns listed in the SELECT, a value for “OrderNumber” and a value for “SKU”. For the “1000” group, the value for “OrderNumber” is obviously “1000”; but what is the value for “SKU”: “201000” or “202000” or something else? That’s non-deterministic, and that means the query is likely nonsensical.

## SQL-92 Standard
> The SQL-92 Standard solved this non-determinism by requiring that all selected columns be part of the GROUP BY clause. So it would then reject the example query above.

## MySQL Convention
> Historically, MySQL took a different route: it allowed the query above, and picked one value of “SKU” among the group. So you may obtain
(1000, 201000), (2000, 101100)
or
(1000, 202000), (2000, 101200)
depending on MySQL’s implementation details, the access paths chosen to read the table, and subject to change in future versions; so in practice it was simply unpredictable.

## SQL-99 Standard
> Starting from SQL-99, the concept of “functional dependency” was introduced; a column B is functionally dependent on columns {A1, A2} in a result set if all rows which share the same value of A1 and the same value of A2 necessarily share the same value of B. Then SQL-99 accordingly modifies the constraints on GROUP BY: by default it keeps the same rules as in SQL-92, but it allows a DBMS to optionally use a relaxed rule, specifically that all columns in the SELECT list merely need to be functionally dependent on the GROUP BY columns. That is known as “SQL optional feature T301” and it guarantees that inside a group of rows, all selected columns have identical values, thus making the query’s result deterministic.

# Functional Dependency
```
{X} -> {Y}
```
> Understand this as “X uniquely determines Y,” which also means that Y is functionally dependent on X.


## Examples
```sql
SELECT SKU, Department, COUNT(*)
FROM SKU_DATA
GROUP BY SKU;
```

> SKU is a primary key of SKU_DATA, so all columns of SKU_DATA are functionally dependent on it, as expressed using this notation:

```
{SKU_DATA.SKU} -> {SKU_DATA.*}
```

> Thus, SKU is functionally dependent on GROUP BY columns and the query is valid.
> A UNIQUE index over a NOT NULL column could be used instead of a primary key and the same functional dependence would apply.

# Related Commands
```sql
SHOW VARIABLES LIKE "%version%";

SELECT @@sql_mode;
```
# Reference
[[1] Server SQL Modes, MySQL 5.7 Reference Manual](http://dev.mysql.com/doc/refman/5.7/en/sql-mode.html)

[[2] Detection of Functional Dependence, MySQL 5.7 Reference Manual] (https://dev.mysql.com/doc/refman/5.7/en/group-by-functional-dependence.html)

[[3] MySQL Handling of GROUP BY, MySQL 5.7 Reference Manual] (http://dev.mysql.com/doc/refman/5.7/en/group-by-handling.html)

[[4] MySQL 5.7: only_full_group_by Improved, Recognizing Functional Dependencies, Enabled by Default!, MySQL Server Blog] (http://mysqlserverteam.com/mysql-5-7-only_full_group_by-improved-recognizing-functional-dependencies-enabled-by-default/)