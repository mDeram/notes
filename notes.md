# TAOP

## TOCHECK

join using()
lateral join

## MISC

Extended Query is like using prepare and execute in the application code but at
the protocol level. It goes like:
- PARSE message with the query
- BIND message with matching parameters
- EXECUTE message
The driver need to support it.

SQL support comments:
    single line: --
    multi line: /* \*/

SQL is statically typed, thus the need of cast sometimes.

PostgreSQL is more than a storage layer, it is like a concurrent data access service.
How much of the processing you want to implement in the SQL part of your architecture
depends on many factors, including team size, skill set, and operational constraints.

psql help: \h <sql command>

show server_version;

Can use plain sql files for queries for an app, can contain comments and be added to the version control system.
Variable syntax :var_name
In psql
    \set var_name value  !! do not put semicolon at the end, otherwise this will be part of the variable (like an sql injection)
    \i filename (i -> input)
In command line `psql --variable "var_name=value" -f filename.sql db`

\d -> discribe? (\d tablename -> shows table info)

## Isolation Levels

SHOW transaction_isolation;

Read Uncommited: behave the same as read commited in pg
Read Committed: the default in PostgreSQL -> it means that in a transaction read data may change
Repeatable Read: guarantee that the transaction keep the same "snapshot" of the
    whole db -> transaction read data will not change & useful for online backups
Serializable: Guarantee one transaction at a time ordering

Each transaction in PG can have a different isolation level.
Every query (a select * from table for eg) runs within a single consistent snapshot.

### Read Committed

SELECT query sees a snapshot of the database as of the instant the query begins to run
+ effect of previous update executed within its own transaction.

UPDATE, DELETE, SELECT FOR UPDATE, SELECT FOR SHARE will:
    Only find target rows that are commited as of the command start time.
    Found target row may have been updated, deleted or locked during the search.
    Therefore the WHERE condition is reevaluated (for an update).
    Done.

More complex usage can produce undesirable results in Read Committed mode.
For example, consider a DELETE command operating on data that is being both added
and removed from its restriction criteria by another command, e.g., assume website
is a two-row table with website.hits equaling 9 and 10:

BEGIN;
UPDATE website SET hits = hits + 1;
-- run from another session:  DELETE FROM website WHERE hits = 10;
COMMIT;

The DELETE will have no effect even though there is a website.hits = 10 row before
and after the UPDATE. This occurs because the pre-update row value 9 is skipped,
and when the UPDATE completes and DELETE obtains a lock, the new row value is
no longer 10 but 11, which no longer matches the criteria.

### Repeatable Read

Applications using this level must be prepared to retry transactions due to serialization failures.
"ERROR:  could not serialize access due to concurrent update"

### Serializable

The guarantee that any set of successfully committed concurrent Serializable
transactions will have the same effect as if they were run one at a time means
that if you can demonstrate that a single transaction, as written, will do the
right thing when run by itself, you can have confidence that it will do the right
thing in any mix of Serializable transactions, even without any information about
what those other transactions might do, or it will not successfully commit.
Simply said, if multiple transaction may be affected by ordering of execution one others,
only one will succed. The other will get this message: "ERROR:  could not serialize access due to read/write dependencies among transactions"

Also for this to work perfectly you may have to do a select before inserting a row
to create a "dependency" and therefore only one of the concurrent transaction will
be commited.

Some issue have to be considered for performance, see docs.

## Business Logic

How much of our business logic should be maintained in the database?

Preferable to use join instead of playing with network latency and doing multiple queries.
Write smarted and more effitient SQL instead of investing in an extra layer of caching architecture.

## Stored Procedures

```sql
create or replace function get_whatever
 (
    in a bigint,
    out b type,
 )
return setof record
language sql
as $$
    select ... as b
    from table
    where id = get_whatever.a;
$$;

select * from get_whatever(3);

select * from get_whatever(
    (select ...)

-- or with lateral
);
```

Always write them in sql by default, avoid PLpgSQL.
Send less data over the network since the query text is stored on the db server.

## PSQL

**\e** launches selected editor to edit query, run it when exiting
Get very familiar with it, it is good
When creating long command just use \ for multiple lines command readability
Can use
    -U username -h host -d dbname
    -d connection/string
    -d "user=username host=host dbname=dbname"

**When using it as a command line tool it might be better to use the --no-psqlrc parameter most of the time**

.psqlrc config file
ON_ERROR_ROLLBACK interactive -- This add a savepoint to each command ran in a transaction,
on error, it automatically rollbacks to the last savepoint, letting us commit the other
issued command or issuing more before commiting, its like having savepoints in a transaction

Can format results as html, csv, asciidoc... -P format=html,csv,asciidoc,...

### Schema Discovery

Psql commands uses catalog queries which can be shown using \set ECHO_HIDDEN true
TODO try stuff using the doc.

## SQL is Code

Your database engine is part of your application logic.
Code formatting matters, thus indentation.
No all caps needed, so just rely on syntax highlighting.
Have each SQL clause on a new line.
He is also aligning top-level SQL clauses to the right like so, I don't think it is necessary
```sql
  select arstneio
    from arstneio
   where arstneio
order by arstneio
```
Don't use the number parameter of order by.
```sql
  select name, milliseconds
    from album
         left join track using(albumid)
    where albumid = 1
order by trackid;
```
```sql
  select name, milliseconds
    from album
         left join track
           using(albumid) -- good for subqueries
```
Be consistent.
Use explicit aliases.
Can use comments inside the query, between lines to make things more readable.

### Unit Tests

Very useful because you can change your query, for performance for example and
it will have to pass the test, so you're sure the updated query is working. So good.

Regression tests, runs the query, save the output and the query to a file, compare the output
with the expected one that is maintained in the repository with *diff* utility.
They protect against introducing bugs when refactoring code.

TODO page 65 pgTap, create tests.
TODO try regresql (regresql test, regresql update, looks very simple to use, yet very powerful)

To find where an error comes from **application_name** parameter can be set
in the connection string and with the SET command within a sesssion. Can be
reported in the server's logs and is part of activity view of pg_stat_activity.

## Indexing Strategy

In an absence of index, the only option available to your database is a sequential scan of your tables.
With PostgreSQL some SQL modeling constraints can only be handled with the help of a backing index:
    Unique,
    Primary Key,
    Exclude using
Uses the MVCC which minimized locking to allow for reasonable performances.
```sql
t1> insert into test(id) values(1);
t2> insert into test(id) values(1);
```
Running those two transaction at the same time on a unique column, PostgreSQL
It knows what the in-flight non-committed transactions are doing (sheeesh).
To solve this it's relying on its index data structure in a non-MVCC compliant way.
Thus using UNIQUE create an index on that column.

### Indexing for Queries

PostgreSQL automatically creates indexes that are needed for the system to behave (correctly).
Then it is the role of devs to add some to improve performance.

An index duplicates data in a specialized format and data structure, made to optimise
a certain type of searches. This duplicated data set is ACID compliant.
Which causes extra write costs to DML queries: *insert*, *update* and *delete*.
Thus we have to define a global indexing strategy (because we don't have
infinite IO bandwidth and storage capacity, we cannot index everything in our db).
So chose queries to optimize wisely.

### PostgreSQL Index Access Methods

> PostgreSQL provides several index types: B-tree, Hash, GiST, SP-GiST, GIN and BRIN.
  Each index type uses a different algorithm that is best suited to different types
  of queries. By default, the CREATE INDEX command creates B-tree indexes,
  which fit the most common situations.

**B-Tree**: "=,<>,range function" Balanced tree, most used, when querying for a range of data it can be used compared to a hash which cannot.
Can also be used to retrieve data in order.
**Hash**: "=,<>" only handle simple equality comparison.
**GiST**: Generalized search tree, support for 2 dimensional order data like geometry points or ranges.
Capable of optimizing nearest-neighbor searches // TODO test it
**SP-GIST**: spaced partitioned gist - non-balanced disk-based data structures, useful to index 2 dimensional data with very different densities. // TODO test it
**GIN**: generalized inverted index - composite values with a need to search values that appear within the composite value, // TODO test it
like arrays. This is the foundating of PostgreSQL full text search support
**BRIN**: block range indexes - ? // TODO test it
**Bloom Filter**: "="(can be on multiple columns) space efficient data structure used to test if an element is part of a set, // TODO test it
allows fast exclusion of non-matching tuples via signatures whose size is determined at index creation.
This type of index is most useful when a table has many attributes and
queries test arbitrary combinations of them.
A traditional B-tree index is
faster than a Bloom index, but it can require many B-tree indexes to support
all possible queries where one needs only a single Bloom index.

https://www.postgresql.org/docs/10/functions-geometry.html

### Index (from the PostgreSQL documentation)

Without index, the db have to scan the entire table row by row to find an element.
Thus it is very ineficient if there is a lot of rows in the table and that we are only retrieving a few ones.

```sql
CREATE INDEX tablename_columnname_index ON tablename (columnname);
CREATE INDEX tablename_columnname_index ON tablename USING ALGNAME (columnname);
DROP INDEX indexname;
```

Indexes can also benefit update or delete commands with search conditions.
Also can be used in join searches.
Creating an index on a large table can take a long time. In the meantime
PostgreSQL allow reads but not writes, which is often unacceptable in production, // TODO ankiit
so it is possible to allow writes to occur in parallel with the index creation,
but there are several caveats to this.
Indexes add overhead to data manipulation operations.
Most useful when only a few rows need to be fetched.

#### Multi Column Indexes

Only supported for B-tree, GIST, GIN, and BRIN. Up to 32 columns.

Multi column B-tree index can be used with any query condition that involve any subset
of the index's columns, but the index is most efficient when there are contraints on
the leading columns.

In most situations an index on a single column is sufficient and saves space and time.
Indexes with more than three columns are unlikely to be helpful.

#### Sorted Output

Only B-tree can produce sorted output. This greatly improve speed when used with limit n,
because only n rows will be fetched, instead of the entier matching dataset to be sorted then limited to n entries.
By default, ascending order, nulls last, just like the default order by:
ORDER BY X <=> ORDER BY X ASC NULLS LAST.

```sql
CREATE INDEX test2_info_nulls_low ON test2 (info NULLS FIRST);
CREATE INDEX test3_desc_index ON test3 (id DESC NULLS LAST);
CREATE INDEX test3_desc_index ON test3 (x ASC, y DESC);
```

#### Unique Indexes

Indexes can be used to enforce uniqueness of a column's value, or combined values in the case of a multi column index.
```sql
CREATE UNIQUE INDEX name ON table (column [, ...])
```
Only B-tree index. This is the same thing happening when making a primary key or unique constrain.

#### Indexes on Expressions

```sql
SELECT * FROM test1 WHERE lower(col1) = 'value';
CREATE INDEX test1_lower_col1_idx ON test1 (lower(col1));
SELECT * FROM people WHERE (first_name || ' ' || last_name) = 'John Smith';
CREATE INDEX people_names ON people ((first_name || ' ' || last_name));
```

Can be good if retrival speed is more important than insert/update speed.

#### Partial Indexes

// TODO finish the PostgreSQL index doc: https://www.postgresql.org/docs/10/indexes-partial.html

#### Adding Indexes

Not every query needs to be that fast, so indexe should be chosen wisely.
A system-wide analysis can be achieved using the postgresql module pg_stat_statements, // TODO this module legit looks sick so try it
it gives the most used queries, cumulative time it took to execute said query. // TODO try doing this
Begin your indexing needs analysis by listing every query that averages more than 10ms (or other sensible threshold for your app)

## EXPLAIN

**The only way to understand where time is spent in a query is by using the EXPLAIN (ANALYZE)** command and
reviewing the query plan.

See all the fucking good parameters here (some of them are quite insane, like verbose)
https://www.postgresql.org/docs/current/sql-explain.html
to use like explain (analyze, wal true)

When using the ANALYZE option, the query is actually executed, so side effects such as delete happen as usual.
To avoid that, you can use:
```sql
BEGIN;
EXPLAIN ANALYZE ...;
ROLLBACK;
```

Visualized: // TODO visualize some queries
https://explain.depesz.com/
https://tatiyants.com/pev/#/about


actual time=0.022..0.026 -> initializing the step took at 0.022ms
                         -> running that step took 0.026 (it includes the initialization time)

cost=0.00..34.53 -> cost of running that step is estimated at 0.00
                 -> cost of performing the step is estimated at 34.53
                 -> cost does not have a unit, it is not ms, it is an arbitrary value


Check for row count differences between the estimated and the effective numbers.
Good stats are critical to the PostgreSQL query planner, when several order of
magnitude difference in between estimated and effective row counts (>x1000),
check to see if tables are analyzed frequently enough by the **autovacuum daemon**,
then check if you should adjust your statistics target.
**Check the time spent doing sequential scans of data with a filter step -> proper index speed up this**
The vast majority of slow queries are still queries that return way too many rows to the app,
straining the network and the servers memory.
The very best query optimization technique consists of not having to execute the query at all.

## SQL Toolbox

A key aspect of this part is that SQL queries arent’ typically written in
a text editor with hard thinking, instead they are interactively tried out in pieces
and stitched together once the spelling is spot on.
The SQL writing process is mainly about discovery. **In SQL you need to explain
your problem, unlike in most programming languages where you need to focus
on a solution you think is going to solve your problem.** That’s quite different
and requires looking at your problem in another way and understanding it well
enough to be able to express it in details in a single sentence.
