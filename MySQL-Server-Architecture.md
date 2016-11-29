
## A logical view of the MySQL Server Architecture [1]
![MySQL Server Architecture](https://www.safaribooksonline.com/library/view/high-performance-mysql/9781449332471/httpatomoreillycomsourceoreillyimages1062359.png)

> The topmost layer contains the services that aren’t unique to MySQL. They’re services most network-based client/server tools or servers need: connection handling, authen- tication, security, and so forth.

> The second layer is where things get interesting. Much of MySQL’s brains are here, including the code for query parsing, analysis, optimization, caching, and all the built-in functions (e.g., dates, times, math, and encryption). Any functionality provided across storage engines lives at this level: stored procedures, triggers, and views, for example.

> The third layer contains the storage engines. They are responsible for storing and retrieving all data stored “in” MySQL. Like the various filesystems available for GNU/ Linux, each storage engine has its own benefits and drawbacks.

## Optimization and Execution

> MySQL parses queries to create an internal structure (the parse tree), and then applies a variety of optimizations. These can include rewriting the query, determining the order in which it will read tables, choosing which indexes to use, and so on. You can pass hints to the optimizer through special keywords in the query, affecting its decision- making process.

> Before even parsing the query, though, the server consults the query cache, which can store only SELECT statements, along with their result sets. If anyone issues a query that’s identical to one already in the cache, the server doesn’t need to parse, optimize, or execute the query at all.

## Storage Engine Architecture [2]
![MySQL Server Storage Engine] (http://www.oracle.com/technetwork/articles/javase/figure2-large-145676.jpg)

## Example
```sql
SELECT A.개설년도, A.개설학기, B.주관학과명, 
A.교과목코드, C.교과목명, A.분반,
A.학년, A.시간표
FROM SECTION A, DEPARTMENT B, COURSE C
WHERE B.id = A.학과아이디
AND C.교과목코드 = A.교과목코드;
```

![Execution Plan] (https://github.com/edward-leafmill/2016_database/blob/master/lecture/image/ExecutionPlan_Example.png)



## Reference
[1] Baron Schwartz et. al., High Performance MySQL, 3rd Edition, 2012

[2] Rick Palkovic, Sun and MySQL: How It Stacks Up for Developers, 2008