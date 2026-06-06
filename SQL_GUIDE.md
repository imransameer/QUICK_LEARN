# The Complete SQL Reference Book — PostgreSQL Edition

> **For:** Junior developers and students learning SQL for the first time.
> **Engine:** PostgreSQL. Every command here works on PostgreSQL. No MySQL, no SQL Server, no SQLite.
> **Goal:** Teach you SQL fast. Every line earns its place. No filler.

---

# How to Read This Book

Every chapter follows the same pattern:

1. **Purpose** — What this pillar does, in one paragraph.
2. **Master Syntax Blueprint** — One commented block showing the shape of every command. Not every variation — just the structure so you know what goes where.
3. **Mind Map** — A visual tree showing how commands relate. Read this before the details; it makes everything click.
4. **Command Categories** — Basic (must know), Intermediate (need to know), Advanced (nice to know). Learn in order.
5. **Grammar Rules** — Only the rules that bite you if you break them. Short, direct, with a code demo.
6. **Theory** — How things work under the hood, common mistakes, edge cases. Plain paragraphs.

---

# Chapter 1 — DDL (Data Definition Language)

## Purpose

DDL is the part of SQL that builds and destroys the containers that hold your data — tables, databases, indexes, views, schemas, and sequences. DDL never touches the data inside; it only shapes the structures. Every `CREATE`, `ALTER`, `DROP`, and `TRUNCATE` is DDL.

## Master Syntax Blueprint

```sql
-- DDL BLUEPRINT — every DDL command follows one of these three shapes

-- SHAPE 1: CREATE (build something new)
CREATE [OR REPLACE] [TEMPORARY | UNLOGGED] <OBJECT_TYPE> [IF NOT EXISTS] <name> (
  -- columns, constraints, parameters — depends on object type
);

-- SHAPE 2: ALTER (change something that exists)
ALTER <OBJECT_TYPE> <name>
  <ACTION>;   -- ADD, DROP, RENAME, SET, ALTER, etc.

-- SHAPE 3: DROP / TRUNCATE (destroy or empty something)
DROP <OBJECT_TYPE> [IF EXISTS] <name> [CASCADE | RESTRICT];
TRUNCATE [TABLE] <name> [RESTART IDENTITY | CONTINUE IDENTITY] [CASCADE | RESTRICT];
```

## Mind Map

```
DDL
│
├── DATABASE LEVEL
│   ├── CREATE DATABASE
│   ├── DROP DATABASE
│   └── CREATE SCHEMA
│
├── TABLE LEVEL (most used)
│   ├── CREATE TABLE
│   │   ├── columns + data types
│   │   ├── column constraints (PRIMARY KEY, UNIQUE, NOT NULL, CHECK, DEFAULT, REFERENCES)
│   │   ├── table constraints (PRIMARY KEY, UNIQUE, FOREIGN KEY, CHECK)
│   │   ├── LIKE (copy structure from another table)
│   │   └── AS SELECT (create from query)
│   ├── ALTER TABLE
│   │   ├── ADD COLUMN / DROP COLUMN
│   │   ├── ALTER COLUMN (type change, SET DEFAULT, SET NOT NULL)
│   │   ├── RENAME COLUMN / RENAME TO (table)
│   │   ├── ADD CONSTRAINT / DROP CONSTRAINT
│   │   └── ENABLE / DISABLE TRIGGER
│   ├── DROP TABLE
│   ├── TRUNCATE TABLE
│   └── CREATE TEMPORARY TABLE
│
├── INDEX LEVEL
│   ├── CREATE INDEX (B-Tree, Hash, GiST, GIN, BRIN)
│   │   ├── UNIQUE INDEX
│   │   ├── CONCURRENTLY (no table lock)
│   │   └── partial index (WHERE clause)
│   ├── DROP INDEX
│   └── REINDEX
│
├── VIEW LEVEL
│   ├── CREATE VIEW
│   ├── CREATE MATERIALIZED VIEW
│   ├── ALTER VIEW
│   ├── DROP VIEW
│   └── REFRESH MATERIALIZED VIEW
│
├── SEQUENCE LEVEL
│   ├── CREATE SEQUENCE
│   ├── ALTER SEQUENCE
│   ├── DROP SEQUENCE
│   └── nextval(), currval(), setval()
│
├── PARTITIONING
│   ├── PARTITION BY RANGE
│   ├── PARTITION BY LIST
│   ├── PARTITION BY HASH
│   └── ATTACH / DETACH PARTITION
│
└── GENERATED COLUMNS
    └── GENERATED ALWAYS AS ... STORED
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE TABLE | `CREATE TABLE t (col TYPE constraints...);` | Creates a new table with columns |
| ALTER TABLE ADD COLUMN | `ALTER TABLE t ADD COLUMN col TYPE;` | Adds a new column to a table |
| ALTER TABLE DROP COLUMN | `ALTER TABLE t DROP COLUMN col;` | Removes a column |
| ALTER TABLE RENAME COLUMN | `ALTER TABLE t RENAME COLUMN old TO new;` | Renames a column |
| ALTER TABLE RENAME TO | `ALTER TABLE old RENAME TO new;` | Renames a table |
| DROP TABLE | `DROP TABLE [IF EXISTS] t [CASCADE];` | Deletes a table forever |
| TRUNCATE | `TRUNCATE t [RESTART IDENTITY] [CASCADE];` | Empties a table instantly |
| PRIMARY KEY | `id INT PRIMARY KEY` or `PRIMARY KEY (c1, c2)` | Unique + NOT NULL identifier |
| FOREIGN KEY | `col INT REFERENCES parent(col)` | Enforces referential integrity |
| NOT NULL | `col TYPE NOT NULL` | Disallows NULL values |
| UNIQUE | `col TYPE UNIQUE` | Every value must be different |
| CHECK | `col TYPE CHECK (col > 0)` | Row must satisfy condition |
| DEFAULT | `col TYPE DEFAULT value` | Value used when none supplied |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE INDEX | `CREATE INDEX idx ON t (col);` | Speeds up queries on a column |
| CREATE UNIQUE INDEX | `CREATE UNIQUE INDEX idx ON t (col);` | Index + uniqueness constraint |
| CREATE VIEW | `CREATE VIEW v AS SELECT ...;` | Saved query, no data stored |
| CREATE MATERIALIZED VIEW | `CREATE MATERIALIZED VIEW mv AS SELECT ...;` | Saved query with stored result |
| REFRESH MATERIALIZED VIEW | `REFRESH MATERIALIZED VIEW mv;` | Rebuilds materialized view data |
| CREATE DATABASE | `CREATE DATABASE db;` | Creates a new database |
| CREATE SCHEMA | `CREATE SCHEMA s;` | Namespace for organizing tables |
| ALTER COLUMN TYPE | `ALTER TABLE t ALTER COLUMN c TYPE new_type;` | Changes a column's data type |
| ALTER COLUMN SET DEFAULT | `ALTER TABLE t ALTER COLUMN c SET DEFAULT val;` | Changes or adds a default |
| ALTER COLUMN DROP DEFAULT | `ALTER TABLE t ALTER COLUMN c DROP DEFAULT;` | Removes a default value |
| DROP INDEX | `DROP INDEX [IF EXISTS] idx;` | Removes an index |
| GENERATED COLUMN | `col TYPE GENERATED ALWAYS AS (expr) STORED` | Auto-computed column |
| CREATE TABLE AS SELECT | `CREATE TABLE t AS SELECT ...;` | Creates a table from query results |
| CREATE TABLE LIKE | `CREATE TABLE t (LIKE src INCLUDING ALL);` | Copies table structure |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE INDEX CONCURRENTLY | `CREATE INDEX CONCURRENTLY idx ON t (col);` | Build index without locking writes |
| Partial Index | `CREATE INDEX idx ON t (col) WHERE cond;` | Index only rows matching condition |
| PARTITION BY RANGE | `CREATE TABLE t (...) PARTITION BY RANGE (col);` | Split table into date-range chunks |
| PARTITION BY LIST | `CREATE TABLE t (...) PARTITION BY LIST (col);` | Split table by category values |
| PARTITION BY HASH | `CREATE TABLE t (...) PARTITION BY HASH (col);` | Split table evenly by hash |
| CREATE TEMPORARY TABLE | `CREATE TEMP TABLE t (col TYPE);` | Table that auto-drops at session end |
| CREATE UNLOGGED TABLE | `CREATE UNLOGGED TABLE t (col TYPE);` | Faster writes, no WAL logging |
| CREATE SEQUENCE | `CREATE SEQUENCE seq START 1 INCREMENT 1;` | Standalone auto-incrementing number |
| SERIAL / BIGSERIAL | `id SERIAL PRIMARY KEY` | Auto-increment shorthand |

### Data Types Quick Reference

| Type | Example Value | Use Case |
|---|---|---|
| `INTEGER` / `INT` | `42` | Whole numbers, -2B to +2B |
| `BIGINT` | `9999999999` | Large whole numbers |
| `SMALLINT` | `32767` | Small whole numbers |
| `SERIAL` | auto | Auto-incrementing integer |
| `BIGSERIAL` | auto | Auto-incrementing bigint |
| `DECIMAL(p,s)` / `NUMERIC(p,s)` | `99.99` | Exact decimal (money) |
| `REAL` / `FLOAT4` | `3.14` | Approximate, 4 bytes |
| `DOUBLE PRECISION` / `FLOAT8` | `3.1415926535` | Approximate, 8 bytes |
| `VARCHAR(n)` | `'hello'` | Variable text up to n chars |
| `CHAR(n)` | `'abc   '` | Fixed-width text, padded |
| `TEXT` | `'long text...'` | Unlimited length text |
| `BOOLEAN` | `TRUE` / `FALSE` | True/false flag |
| `DATE` | `'2024-06-01'` | Date only |
| `TIME` | `'14:30:00'` | Time only |
| `TIMESTAMP` | `'2024-06-01 14:30:00'` | Date and time, no zone |
| `TIMESTAMPTZ` | `'2024-06-01 14:30:00+05'` | Date and time, with timezone |
| `INTERVAL` | `'2 days 3 hours'` | Time duration |
| `UUID` | `'a0eebc99-...'` | Universally unique ID |
| `JSON` | `'{"key":"val"}'` | JSON text (stored as-is) |
| `JSONB` | `'{"key":"val"}'` | Binary JSON (indexable) |
| `ARRAY` | `'{1,2,3}'` | Array of any type, e.g. `INTEGER[]` |
| `BYTEA` | `'\xDEADBEEF'` | Binary data |

## Grammar Rules

1. A table must have at least one column. Every column needs a name and a type. Constraints are optional.

```sql
-- Minimum valid CREATE TABLE
CREATE TABLE users (id INT);
```

2. A FOREIGN KEY must point to a PRIMARY KEY or UNIQUE column in the parent table. The data types must match exactly — `INT` cannot reference `BIGINT`.

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY,
  user_id INT REFERENCES users(id)
);
```

3. ALTER TABLE rewrites the entire table when you change a column's data type. On a 10-million-row table, this can take minutes and block all access. Plan accordingly.

```sql
-- This rewrites every row — expensive on large tables
ALTER TABLE events ALTER COLUMN data TYPE JSONB USING data::JSONB;
```

4. TRUNCATE is not transactional DELETE — it deallocates storage pages instantly. It cannot fire row-level triggers (a common gotcha). If you need triggers to fire, use DELETE.

```sql
TRUNCATE logs;                -- instant, no triggers
DELETE FROM logs;             -- slow, triggers fire, can be rolled back
```

5. DROP TABLE CASCADE removes the table AND all dependent objects (views, foreign keys in other tables). Without CASCADE, DROP fails if anything depends on the table.

```sql
DROP TABLE users CASCADE;     -- also drops views referencing users, foreign keys from other tables
DROP TABLE users RESTRICT;    -- fails if anything references users
```

6. IF NOT EXISTS and IF EXISTS make DDL scripts idempotent — safe to run multiple times. Use them in migration scripts.

```sql
CREATE TABLE IF NOT EXISTS audit_log (id SERIAL PRIMARY KEY, msg TEXT);
DROP TABLE IF EXISTS staging_data;
```

## Theory

### What Actually Happens When You CREATE TABLE

PostgreSQL records the table definition in the system catalog (`pg_class`, `pg_attribute`), allocates a new file on disk (one per table), and creates an implicit btree index for the primary key. If you specify `UNIQUE`, it creates an additional btree index. `FOREIGN KEY` creates a trigger internally on both tables to enforce the relationship. `CHECK` creates a constraint entry in `pg_constraint` that is evaluated on every INSERT and UPDATE.

### DROP vs TRUNCATE vs DELETE

DROP TABLE removes the table definition from the catalog and deletes the file from disk. The table no longer exists — it cannot be queried, and foreign keys pointing to it become invalid. TRUNCATE deallocates the entire file in one operation — fast, minimal logging, but the table structure remains (empty). DELETE FROM t (without WHERE) scans every row, logs each deletion, fires row triggers, and can be rolled back — slowest but safest. Use DROP when the table is obsolete. Use TRUNCATE when you want a clean slate fast. Use DELETE when you need triggers, WHERE filtering, or a transaction-safe wipe.

### Constraints Under the Hood

PRIMARY KEY creates a unique index plus a NOT NULL constraint on every column in the key. UNIQUE creates a unique index that allows NULLs (PostgreSQL treats NULLs as not equal, so you can have multiple NULL rows in a unique column). FOREIGN KEY creates a trigger on BOTH tables — on the child to check the parent exists during INSERT/UPDATE, and on the parent to check no orphans result during DELETE/UPDATE. CHECK evaluates a boolean expression for each row.

### Partitioning

Partitioning splits one logical table into multiple physical sub-tables. RANGE partitioning is ideal for time-series data (one partition per month). LIST partitioning works for categorical data (one partition per region). HASH partitioning distributes rows evenly by a hash function. The benefit: queries that filter on the partition key only scan relevant partitions. Adding/dropping partitions is instant — no table rewrite.

```sql
CREATE TABLE events (
  id SERIAL,
  created_at TIMESTAMP NOT NULL,
  data JSONB
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2024_q1 PARTITION OF events
  FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE events_2024_q2 PARTITION OF events
  FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');
```

### Generated Columns

A generated column computes its value from other columns in the same row. It is stored on disk (STORED) and cannot be updated directly. Use it when a column's value is always derivable from other columns.

```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  quantity INT NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  total DECIMAL(10,2) GENERATED ALWAYS AS (quantity * unit_price) STORED
);
```

### Temporary and Unlogged Tables

Temporary tables exist only for the current session and auto-drop when the session ends. They are invisible to other connections. Unlogged tables are permanent but write no WAL (write-ahead log), making them much faster for bulk inserts — but they become empty after a crash or unclean shutdown. Use them for staging or cache tables where durability is not critical.

### Sequences

PostgreSQL uses sequences to generate auto-incrementing numbers. SERIAL is syntactic sugar that creates a sequence and sets the column default to `nextval('seq')`. You can create sequences separately for custom ID generation.

```sql
CREATE SEQUENCE order_seq START 1000 INCREMENT 1;
SELECT nextval('order_seq');   -- 1000
SELECT nextval('order_seq');   -- 1001
SELECT currval('order_seq');   -- 1001
```

---

# Chapter 2 — DML (Data Manipulation Language)

## Purpose

DML is the part of SQL that changes data inside tables — inserting rows, updating values, and deleting rows. This is what your application uses to write data. Every `INSERT`, `UPDATE`, `DELETE`, and `MERGE` is DML.

## Master Syntax Blueprint

```sql
-- DML BLUEPRINT — three shapes cover everything

-- SHAPE 1: INSERT (add rows)
INSERT INTO <table> [(col1, col2, ...)]
  VALUES (val1, val2, ...) [, (val1b, val2b, ...) ...]
  [ON CONFLICT (col) DO NOTHING | DO UPDATE SET col = EXCLUDED.col]
  [RETURNING * | col1, col2, ...];

INSERT INTO <table> [(col1, col2, ...)]
  SELECT ... FROM ...;

-- SHAPE 2: UPDATE (change existing rows)
UPDATE <table> [alias]
  SET col1 = val1 [, col2 = val2, ...]
  [FROM other_table ...]
  WHERE <condition>
  [RETURNING * | col1, col2, ...];

-- SHAPE 3: DELETE (remove rows)
DELETE FROM <table> [alias]
  [USING other_table ...]
  WHERE <condition>
  [RETURNING * | col1, col2, ...];
```

## Mind Map

```
DML
│
├── INSERT
│   ├── VALUES (single row, multiple rows)
│   ├── INSERT ... SELECT (from another table)
│   ├── DEFAULT VALUES (all defaults)
│   ├── ON CONFLICT (upsert)
│   │   ├── ON CONFLICT DO NOTHING (skip duplicates)
│   │   └── ON CONFLICT DO UPDATE (merge)
│   ├── RETURNING (get back inserted rows)
│   └── COPY (bulk load from file)
│
├── UPDATE
│   ├── SET single/multiple columns
│   ├── FROM (join-based update)
│   ├── RETURNING (get back updated rows)
│   └── subquery in SET
│
├── DELETE
│   ├── with WHERE
│   ├── USING (join-based delete)
│   ├── RETURNING (get back deleted rows)
│   └── subquery in WHERE
│
└── MERGE (PostgreSQL 15+)
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| INSERT single row | `INSERT INTO t (c1, c2) VALUES (v1, v2);` | Adds one row |
| INSERT multiple rows | `INSERT INTO t (c1) VALUES (v1), (v2), (v3);` | Adds multiple rows in one statement |
| INSERT DEFAULT | `INSERT INTO t DEFAULT VALUES;` | Inserts a row using all defaults |
| UPDATE single column | `UPDATE t SET c = v WHERE cond;` | Changes one column in matching rows |
| UPDATE multiple columns | `UPDATE t SET c1=v1, c2=v2 WHERE cond;` | Changes multiple columns |
| DELETE with WHERE | `DELETE FROM t WHERE cond;` | Removes matching rows |
| DELETE all rows | `DELETE FROM t;` | Removes every row (slow, logged) |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| INSERT ... SELECT | `INSERT INTO t1 (c1,c2) SELECT c1,c2 FROM t2;` | Copies rows from another table |
| ON CONFLICT DO NOTHING | `INSERT INTO t (id,name) VALUES (1,'A') ON CONFLICT (id) DO NOTHING;` | Skips row if key already exists |
| ON CONFLICT DO UPDATE | `INSERT INTO t (id,cnt) VALUES (1,1) ON CONFLICT (id) DO UPDATE SET cnt = t.cnt + 1;` | Updates if key exists, inserts if not |
| RETURNING | `INSERT INTO t (name) VALUES ('A') RETURNING id, name;` | Returns the changed rows immediately |
| UPDATE with FROM | `UPDATE t1 SET c = t2.c FROM t2 WHERE t1.id = t2.id;` | Updates using values from another table |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| COPY | `COPY t (c1, c2) FROM '/path/file.csv' CSV HEADER;` | Bulk loads from CSV (fastest insert) |
| COPY TO | `COPY (SELECT ...) TO '/path/file.csv' CSV HEADER;` | Bulk exports query result to CSV |
| MERGE | `MERGE INTO t USING src ON t.id=src.id WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ...;` | SQL standard upsert (PG 15+) |
| DELETE with USING | `DELETE FROM t1 USING t2 WHERE t1.id = t2.id AND t2.status = 'old';` | Deletes rows using a join |

## Grammar Rules

1. Always think about WHERE first before SET. An UPDATE without WHERE changes every row — no undo, no prompt.

```sql
-- First visualize:
SELECT * FROM accounts WHERE status = 'inactive';
-- Then change:
UPDATE accounts SET balance = 0 WHERE status = 'inactive';
```

2. RETURNING gives you the row you just changed in one roundtrip — including computed defaults, serial IDs, and trigger values.

```sql
INSERT INTO users (name) VALUES ('Alice') RETURNING id, created_at;
```

3. ON CONFLICT needs a unique constraint or primary key. EXCLUDED refers to the row that would have been inserted.

```sql
INSERT INTO page_views (page, count) VALUES ('home', 1)
ON CONFLICT (page)
DO UPDATE SET count = page_views.count + EXCLUDED.count;
```

4. INSERT ... SELECT is atomic — all rows succeed or all fail. Much faster than row-by-row INSERT in a loop.

5. COPY bypasses SQL parsing entirely. Use it for millions of rows, never for a handful.

```sql
COPY products (id, name, price) FROM '/tmp/products.csv' CSV HEADER;
```

## Theory

### UPDATE/DELETE Without WHERE

No confirmation, no undo. The only defense is transactions and SELECT-first verification. Wrap risky operations in BEGIN...ROLLBACK for testing.

### How ON CONFLICT Works

PostgreSQL checks the unique constraint during INSERT. Conflict fires? DO UPDATE runs atomically. No SELECT-then-INSERT race condition — it's a single check-and-act.

### RETURNING

Gives you the row immediately after INSERT/UPDATE/DELETE — no separate SELECT needed. Works inside CTEs too.

```sql
WITH inserted AS (
  INSERT INTO orders (user_id, total) VALUES (5, 99.99) RETURNING id, total
)
SELECT * FROM inserted;
```

### COPY Performance

COPY writes directly to table files. INSERT goes through SQL engine per row. For 1M+ rows, COPY is 10-100x faster.

### NULL in DML

NULL means "unknown." It fails all comparisons: `WHERE col = NULL` matches nothing. Use `IS NULL`.

```sql
DELETE FROM users WHERE phone IS NULL;   -- correct
DELETE FROM users WHERE phone = NULL;    -- wrong, matches nothing
```

---

# Chapter 3 — DQL (Data Query Language)

## Purpose

DQL is the part of SQL that reads data. Every `SELECT` statement — with all its clauses, joins, subqueries, CTEs, window functions, aggregations, and set operations — belongs here. DQL never modifies data. This is the pillar you will use more than any other.

## Master Syntax Blueprint

```sql
-- DQL BLUEPRINT — the full shape of a SELECT statement

WITH [RECURSIVE] cte_name [(col1, ...)] AS (
  SELECT ...
)
SELECT [ALL | DISTINCT] expression [[AS] alias], ...
FROM table_or_subquery [[AS] alias]
  [NATURAL] [INNER | LEFT | RIGHT | FULL | CROSS] JOIN table [[AS] alias]
    ON join_condition | USING (col, ...)
  [, LATERAL subquery]
WHERE row_condition
  [AND | OR | NOT ...]
GROUP BY col1, col2 [, ...]
  [ROLLUP (col1, col2) | CUBE (col1, col2) | GROUPING SETS ((col1), (col2), ())]
HAVING group_condition
WINDOW window_name AS (PARTITION BY col ORDER BY col [frame_clause])
ORDER BY col [ASC | DESC] [NULLS FIRST | NULLS LAST], ...
OFFSET n ROWS FETCH FIRST m ROWS ONLY;
-- or: LIMIT m OFFSET n;
```

## Mind Map

```
DQL (SELECT)
│
├── CORE CLAUSES (in execution order)
│   ├── FROM + JOINs (source tables)
│   ├── WHERE (filter rows)
│   ├── GROUP BY (form groups)
│   ├── HAVING (filter groups)
│   ├── SELECT + WINDOW (compute columns)
│   ├── DISTINCT (remove duplicates)
│   ├── ORDER BY (sort)
│   └── LIMIT / OFFSET / FETCH (slice)
│
├── JOINS
│   ├── INNER JOIN (matching rows only)
│   ├── LEFT JOIN (all left, NULL where no match)
│   ├── RIGHT JOIN (all right, NULL where no match)
│   ├── FULL OUTER JOIN (all from both)
│   ├── CROSS JOIN (Cartesian product)
│   ├── SELF JOIN (table joined to itself)
│   ├── NATURAL JOIN (auto-match same-named columns)
│   └── LATERAL JOIN (subquery can reference outer columns)
│
├── WHERE OPERATORS
│   ├── Comparison: = != <> < > <= >=
│   ├── BETWEEN ... AND (inclusive range)
│   ├── LIKE / ILIKE (pattern: % any, _ one char)
│   ├── SIMILAR TO / ~ regex
│   ├── IN (list or subquery)
│   ├── ANY / ALL (compare against subquery values)
│   ├── IS NULL / IS NOT NULL
│   ├── EXISTS (subquery returns rows?)
│   └── AND / OR / NOT
│
├── AGGREGATION
│   ├── COUNT(*), COUNT(col), COUNT(DISTINCT col)
│   ├── SUM, AVG, MIN, MAX
│   ├── STRING_AGG (concatenate values)
│   ├── ARRAY_AGG (collect values into array)
│   ├── ROLLUP (subtotals + grand total)
│   ├── CUBE (all combinations of subtotals)
│   └── GROUPING SETS (specific subtotals)
│
├── WINDOW FUNCTIONS
│   ├── Ranking: ROW_NUMBER, RANK, DENSE_RANK, NTILE
│   ├── Offset: LAG, LEAD, FIRST_VALUE, LAST_VALUE, NTH_VALUE
│   ├── Aggregate OVER: SUM, AVG, COUNT, MIN, MAX
│   └── Frame: ROWS BETWEEN ... AND ...
│
├── CTEs AND SUBQUERIES
│   ├── WITH (non-recursive CTE)
│   ├── WITH RECURSIVE (hierarchy / tree)
│   ├── Scalar subquery (in SELECT)
│   ├── Table subquery (in FROM)
│   ├── List subquery (in WHERE IN)
│   └── Correlated subquery (references outer)
│
├── SET OPERATIONS
│   ├── UNION (unique combined results)
│   ├── UNION ALL (all combined, keeps dupes)
│   ├── INTERSECT (rows in both)
│   └── EXCEPT (rows in first, not second)
│
├── CONDITIONAL & NULL
│   ├── CASE WHEN THEN ELSE END
│   ├── COALESCE (first non-NULL)
│   ├── NULLIF (NULL if equal)
│   └── GREATEST / LEAST (max/min of args)
│
├── TYPE CASTING
│   ├── CAST(expr AS type)
│   └── expr::type (PostgreSQL shorthand)
│
├── STRING FUNCTIONS
│   ├── UPPER, LOWER, INITCAP
│   ├── TRIM, LTRIM, RTRIM, BTRIM
│   ├── LENGTH, CHAR_LENGTH
│   ├── CONCAT, CONCAT_WS, || operator
│   ├── SUBSTRING, LEFT, RIGHT
│   ├── REPLACE, REVERSE, REPEAT
│   ├── POSITION, STRPOS
│   ├── LPAD, RPAD
│   └── SPLIT_PART, REGEXP_REPLACE, REGEXP_MATCHES
│
├── DATE / TIME FUNCTIONS
│   ├── NOW(), CURRENT_DATE, CURRENT_TIME, CURRENT_TIMESTAMP
│   ├── date + INTERVAL 'n unit', date - INTERVAL
│   ├── EXTRACT(unit FROM date), DATE_PART('unit', date)
│   ├── DATE_TRUNC('unit', timestamp)
│   ├── AGE(date1, date2)
│   ├── TO_CHAR(date, format), TO_DATE(text, format)
│   └── MAKE_DATE, MAKE_TIME, MAKE_TIMESTAMP
│
├── PERFORMANCE
│   ├── EXPLAIN (show query plan)
│   ├── EXPLAIN ANALYZE (run + show actual times)
│   └── TABLESAMPLE (random sample of rows)
│
└── ADVANCED
    ├── PIVOT via CROSSTAB() or FILTER
    ├── UNPIVOT via UNNEST or LATERAL
    └── FILTER (aggregate only matching rows)
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| SELECT columns | `SELECT c1, c2 FROM t;` | Gets specific columns |
| SELECT * | `SELECT * FROM t;` | Gets all columns |
| SELECT DISTINCT | `SELECT DISTINCT c1 FROM t;` | Removes duplicate rows |
| WHERE = | `SELECT * FROM t WHERE c = v;` | Filters rows by equality |
| WHERE != <> | `SELECT * FROM t WHERE c != v;` | Filters rows not equal |
| WHERE < > <= >= | `SELECT * FROM t WHERE c > v;` | Range comparisons |
| WHERE AND/OR | `WHERE c1=v1 AND c2=v2;` | Combine conditions |
| WHERE BETWEEN | `WHERE c BETWEEN a AND b;` | Inclusive range |
| WHERE IN | `WHERE c IN (v1, v2, v3);` | Match any in list |
| WHERE LIKE | `WHERE c LIKE 'A%';` | Pattern: %=any, _=one |
| WHERE IS NULL | `WHERE c IS NULL;` | Find NULL values |
| WHERE IS NOT NULL | `WHERE c IS NOT NULL;` | Exclude NULLs |
| ORDER BY | `ORDER BY c1 ASC, c2 DESC;` | Sort results |
| LIMIT | `SELECT * FROM t LIMIT 10;` | Return first N rows |
| OFFSET | `SELECT * FROM t LIMIT 10 OFFSET 20;` | Skip N rows |
| AS alias | `SELECT c AS alias FROM t AS alias;` | Rename column or table |
| INNER JOIN | `t1 JOIN t2 ON t1.id = t2.id;` | Matching rows only |
| LEFT JOIN | `t1 LEFT JOIN t2 ON t1.id = t2.id;` | All left, NULLs for no match |
| COUNT | `SELECT COUNT(*) FROM t;` | Count rows |
| SUM / AVG | `SELECT SUM(c), AVG(c) FROM t;` | Sum / average |
| MIN / MAX | `SELECT MIN(c), MAX(c) FROM t;` | Minimum / maximum |
| GROUP BY | `SELECT c, COUNT(*) FROM t GROUP BY c;` | Group rows for aggregation |
| HAVING | `... GROUP BY c HAVING COUNT(*) > 1;` | Filter groups |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CASE WHEN | `CASE WHEN cond THEN val ELSE def END` | Conditional in SELECT |
| COALESCE | `COALESCE(c1, c2, 'default')` | First non-NULL value |
| NULLIF | `NULLIF(c1, c2)` | NULL if equal |
| CAST | `CAST(expr AS type)` or `expr::type` | Type conversion |
| EXISTS | `WHERE EXISTS (SELECT 1 FROM t2 WHERE ...)` | Subquery returns rows? |
| NOT IN | `WHERE c NOT IN (SELECT ...)` | Not in subquery result |
| Subquery in SELECT | `SELECT c, (SELECT ...) FROM t;` | Scalar subquery |
| Subquery in FROM | `SELECT * FROM (SELECT ...) AS s;` | Derived table |
| RIGHT JOIN | `t1 RIGHT JOIN t2 ON ...` | All right, NULLs for no match |
| FULL OUTER JOIN | `t1 FULL JOIN t2 ON ...` | All from both sides |
| CROSS JOIN | `t1 CROSS JOIN t2` | Every combination |
| SELF JOIN | `FROM t e1 JOIN t e2 ON e1.mgr = e2.id` | Table joined to itself |
| UNION | `SELECT ... UNION SELECT ...;` | Combine, remove duplicates |
| UNION ALL | `SELECT ... UNION ALL SELECT ...;` | Combine, keep duplicates |
| INTERSECT | `SELECT ... INTERSECT SELECT ...;` | Rows in both |
| EXCEPT | `SELECT ... EXCEPT SELECT ...;` | Rows in first only |
| WITH (CTE) | `WITH cte AS (SELECT ...) SELECT ...;` | Named reusable subquery |
| WITH RECURSIVE | `WITH RECURSIVE cte AS (...) SELECT ...;` | Hierarchy/tree traversal |
| ROW_NUMBER | `ROW_NUMBER() OVER (ORDER BY c)` | Sequential number per row |
| RANK | `RANK() OVER (ORDER BY c)` | Rank with gaps (1,2,2,4) |
| DENSE_RANK | `DENSE_RANK() OVER (ORDER BY c)` | Rank no gaps (1,2,2,3) |
| LAG | `LAG(c, 1) OVER (ORDER BY c)` | Value from previous row |
| LEAD | `LEAD(c, 1) OVER (ORDER BY c)` | Value from next row |
| SUM OVER | `SUM(c) OVER (PARTITION BY g ORDER BY d)` | Running total |
| WHERE ILIKE | `WHERE c ILIKE 'a%'` | Case-insensitive LIKE |
| UPPER / LOWER | `UPPER(c), LOWER(c)` | Case conversion |
| CONCAT | `CONCAT(c1, c2, c3)` or `c1 || c2` | String join |
| LENGTH | `LENGTH(c)`, `CHAR_LENGTH(c)` | String length |
| SUBSTRING | `SUBSTRING(c FROM 1 FOR 3)` | Extract substring |
| TRIM | `TRIM(c)`, `LTRIM(c)`, `RTRIM(c)` | Strip whitespace |
| REPLACE | `REPLACE(c, 'old', 'new')` | Replace substring |
| NOW | `NOW()`, `CURRENT_TIMESTAMP` | Current timestamp |
| CURRENT_DATE | `CURRENT_DATE` | Current date |
| EXTRACT | `EXTRACT(YEAR FROM t)` | Get part of date |
| DATE_TRUNC | `DATE_TRUNC('month', t)` | Truncate to precision |
| + INTERVAL | `date + INTERVAL '1 day'` | Date arithmetic |
| AGE | `AGE(date1, date2)` | Time difference |
| TO_CHAR | `TO_CHAR(date, 'YYYY-MM-DD')` | Format date as string |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| EXPLAIN | `EXPLAIN SELECT ...;` | Show query execution plan |
| EXPLAIN ANALYZE | `EXPLAIN ANALYZE SELECT ...;` | Run query + show actual plan/timing |
| NTILE | `NTILE(4) OVER (ORDER BY c)` | Divide into N buckets |
| FIRST_VALUE | `FIRST_VALUE(c) OVER (PARTITION BY g ORDER BY d)` | First value in window |
| LAST_VALUE | `LAST_VALUE(c) OVER (... ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)` | Last value in window |
| NTH_VALUE | `NTH_VALUE(c, 3) OVER (...)` | Nth value in window |
| Window frame | `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` | Define window range |
| ROLLUP | `GROUP BY ROLLUP(c1, c2)` | Subtotals + grand total |
| CUBE | `GROUP BY CUBE(c1, c2)` | All combination subtotals |
| GROUPING SETS | `GROUP BY GROUPING SETS ((c1), (c2), ())` | Specific subtotals |
| LATERAL JOIN | `JOIN LATERAL (SELECT ...) ON TRUE` | Subquery references outer columns |
| ANY | `WHERE c > ANY(SELECT ...)` | True if any subquery value matches |
| ALL | `WHERE c > ALL(SELECT ...)` | True if all subquery values match |
| SIMILAR TO | `WHERE c SIMILAR TO 'pattern'` | SQL standard regex |
| ~ regex | `WHERE c ~ '^[A-Z]+'` | PostgreSQL regex match |
| FILTER | `COUNT(*) FILTER (WHERE cond)` | Aggregate only matching rows |
| STRING_AGG | `STRING_AGG(c, ',')` | Concatenate group values |
| ARRAY_AGG | `ARRAY_AGG(c ORDER BY c)` | Collect values into array |
| TABLESAMPLE | `FROM t TABLESAMPLE SYSTEM(10)` | Random sample of rows |
| CROSSTAB | `SELECT * FROM CROSSTAB('...') AS ...` | Pivot rows to columns |
| UNNEST | `UNNEST(ARRAY[1,2,3])` | Expand array to rows |
| GENERATE_SERIES | `GENERATE_SERIES(1, 10)` | Generate number sequence |
| SPLIT_PART | `SPLIT_PART(c, ',', 2)` | Split string by delimiter |
| REGEXP_REPLACE | `REGEXP_REPLACE(c, 'pat', 'rep')` | Regex replace |

## Grammar Rules

1. SQL execution order: FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT. You cannot use a SELECT alias in WHERE or HAVING because they run BEFORE SELECT. You CAN use it in ORDER BY.

```sql
-- Wrong: alias 'total' not available in WHERE
SELECT price * qty AS total FROM orders WHERE total > 100;

-- Right: repeat expression or use subquery
SELECT price * qty AS total FROM orders WHERE price * qty > 100;

-- Right: alias IS available in ORDER BY
SELECT price * qty AS total FROM orders ORDER BY total DESC;
```

2. Every non-aggregated column in SELECT must appear in GROUP BY. PostgreSQL enforces this strictly.

```sql
-- Wrong: 'name' is not in GROUP BY and not aggregated
SELECT dept, name, COUNT(*) FROM employees GROUP BY dept;

-- Right
SELECT dept, COUNT(*) FROM employees GROUP BY dept;
```

3. WHERE filters rows, HAVING filters groups. Aggregates (COUNT, SUM, etc.) don't exist at WHERE time — use HAVING.

```sql
-- Wrong: aggregate in WHERE
SELECT dept, COUNT(*) FROM employees WHERE COUNT(*) > 5 GROUP BY dept;

-- Right: aggregate in HAVING
SELECT dept, COUNT(*) FROM employees GROUP BY dept HAVING COUNT(*) > 5;
```

4. A LEFT JOIN condition on the right table in WHERE kills the LEFT JOIN — it becomes an INNER JOIN because NULLs fail the WHERE test. Put right-table conditions in ON instead.

```sql
-- Wrong: WHERE on right table converts LEFT JOIN to INNER JOIN
SELECT c.name, o.id FROM customers c
LEFT JOIN orders o ON c.id = o.cust_id
WHERE o.status = 'shipped';

-- Right: condition in ON preserves LEFT JOIN
SELECT c.name, o.id FROM customers c
LEFT JOIN orders o ON c.id = o.cust_id AND o.status = 'shipped';
```

5. Window functions run after WHERE/HAVING/GROUP BY but before ORDER BY. You cannot use them in WHERE. Wrap in a CTE.

```sql
-- Wrong: window function in WHERE
SELECT name, ROW_NUMBER() OVER (ORDER BY score DESC) AS rn
FROM students WHERE rn <= 3;

-- Right: wrap in CTE
WITH ranked AS (
  SELECT name, ROW_NUMBER() OVER (ORDER BY score DESC) AS rn FROM students
)
SELECT * FROM ranked WHERE rn <= 3;
```

6. LAST_VALUE with default frame only sees up to current row. Use ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING.

```sql
-- Right: full partition frame
LAST_VALUE(salary) OVER (ORDER BY salary
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

7. OFFSET pagination is slow for large offsets — the DB scans and discards all skipped rows. Use keyset pagination.

```sql
-- Slow for large OFFSET
SELECT * FROM articles ORDER BY id LIMIT 10 OFFSET 10000;

-- Fast keyset pagination
SELECT * FROM articles WHERE id > 10000 ORDER BY id LIMIT 10;
```

## Theory

### SQL Execution Order — Why It Matters

`FROM` identifies tables and builds the join result. `WHERE` filters individual rows — this is the first place you can cut down data. `GROUP BY` collapses rows into groups. `HAVING` filters groups. `SELECT` computes expressions and aliases. `DISTINCT` removes duplicates. `ORDER BY` sorts. `LIMIT/OFFSET` slices. Understanding this order prevents the most common SQL errors.

### WHERE vs HAVING

WHERE runs on raw rows before grouping. HAVING runs on grouped rows after aggregation. A filter on `salary > 50000` belongs in WHERE (it's about individual employees). A filter on `COUNT(*) > 10` belongs in HAVING (it's about groups). Putting a row-level filter in HAVING is functionally correct but slower because you group more rows than needed.

### CTE vs Subquery

CTEs (`WITH`) define a named result set before the main query. They are more readable for complex queries and can be referenced multiple times. Subqueries are inline. PostgreSQL treats CTEs as optimization fences by default (they are materialized), which can be good (guaranteed single execution) or bad (prevents pushdown). Use `WITH ... AS NOT MATERIALIZED` to inline a CTE for better optimization in PostgreSQL 12+.

### Window Functions vs GROUP BY

GROUP BY collapses groups into one output row per group — you lose detail. Window functions keep every row and attach the aggregate value. Use GROUP BY for reports with one row per group. Use window functions for rankings, running totals, and comparisons where you need both detail and aggregate.

### Recursive CTEs

A recursive CTE has two parts connected by UNION ALL: an anchor (base case, non-recursive) and a recursive member (references the CTE itself). The recursion stops when the recursive member returns zero rows. Use this for tree structures (org charts, category hierarchies, bill of materials).

```sql
WITH RECURSIVE org_chart AS (
  SELECT id, name, manager_id, 1 AS level
  FROM employees
  WHERE manager_id IS NULL                 -- anchor: top-level
  UNION ALL
  SELECT e.id, e.name, e.manager_id, oc.level + 1
  FROM employees e
  JOIN org_chart oc ON e.manager_id = oc.id  -- recursive
)
SELECT * FROM org_chart ORDER BY level, name;
```

### JOIN Types Visualized

INNER JOIN returns only rows where the join condition matches in both tables. LEFT JOIN returns all rows from the left table — right columns are NULL where no match. RIGHT JOIN is the mirror. FULL OUTER JOIN returns all rows from both sides — unmatched columns are NULL. CROSS JOIN pairs every left row with every right row (n * m rows). SELF JOIN is a normal join where both sides are the same table with different aliases.

### LATERAL Joins

A LATERAL subquery can reference columns from preceding FROM items. Without LATERAL, subqueries in FROM cannot see outer columns. This is powerful for "for each row, get the top N related rows" patterns.

```sql
SELECT u.name, o.id, o.total
FROM users u
CROSS JOIN LATERAL (
  SELECT id, total FROM orders WHERE user_id = u.id ORDER BY total DESC LIMIT 3
) o;
```

### ROLLUP, CUBE, GROUPING SETS

ROLLUP generates subtotals from right to left: `ROLLUP(a,b)` gives `(a,b)`, `(a)`, `()`. CUBE generates all combinations: `CUBE(a,b)` gives `(a,b)`, `(a)`, `(b)`, `()`. GROUPING SETS specifies exactly which combinations you want. The GROUPING() function tells you whether a column is aggregated in the current row.

```sql
SELECT COALESCE(dept, 'ALL') AS dept,
       COALESCE(city, 'ALL') AS city,
       SUM(salary)
FROM employees
GROUP BY ROLLUP(dept, city);
```

### EXPLAIN and EXPLAIN ANALYZE

EXPLAIN shows the query plan PostgreSQL will use — which indexes, join algorithms, and estimated costs. EXPLAIN ANALYZE runs the query and shows actual times and row counts alongside the plan. Look for "Seq Scan" (full table scan — slow on large tables), high "cost" numbers, and large discrepancies between estimated and actual rows (bad statistics).

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 5 AND status = 'pending';
```

### Common Mistakes

Using `SELECT *` in production — adding a column breaks dependent code. Not qualifying column names with table aliases in multi-table queries — causes ambiguity errors. Using `LIKE '%term'` with a leading wildcard — forces a full table scan, can't use indexes. Thinking BETWEEN excludes the endpoints — it includes both. Using `COUNT(col)` when you want row count — it skips NULLs. Forgetting that NULL = anything is always UNKNOWN/FALSE.

### FILTER Clause

The FILTER clause applies a WHERE-like condition to a single aggregate without affecting other aggregates in the same query. It's cleaner than CASE inside aggregates.

```sql
SELECT
  COUNT(*) AS total,
  COUNT(*) FILTER (WHERE status = 'active') AS active_count,
  AVG(salary) FILTER (WHERE dept = 'Engineering') AS eng_avg_salary
FROM employees;
```

### TABLESAMPLE

TABLESAMPLE returns a random subset of rows without scanning the entire table. SYSTEM uses block-level sampling (fast, approximate). BERNOULLI uses row-level sampling (more random, slower).

```sql
SELECT * FROM large_table TABLESAMPLE SYSTEM(1);  -- ~1% of rows
```

---

# Chapter 4 — TCL (Transaction Control Language)

## Purpose

TCL manages transactions — groups of SQL statements that must succeed or fail as a single unit. You use TCL to start a transaction, commit changes permanently, roll back mistakes, and set savepoints for partial undo. Every production application relies on transactions for data integrity.

## Master Syntax Blueprint

```sql
-- TCL BLUEPRINT — transaction lifecycle

BEGIN [WORK | TRANSACTION] [ISOLATION LEVEL level] [READ WRITE | READ ONLY];

  -- ... any DML operations ...
  SAVEPOINT <name>;
  -- ... more operations ...
  ROLLBACK TO [SAVEPOINT] <name>;
  RELEASE [SAVEPOINT] <name>;

COMMIT [WORK | TRANSACTION];    -- make permanent
-- or
ROLLBACK [WORK | TRANSACTION];  -- undo everything

-- Isolation level
SET TRANSACTION ISOLATION LEVEL { READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE };

-- Lock rows for update
SELECT * FROM t WHERE cond FOR UPDATE [NOWAIT | SKIP LOCKED];
```

## Mind Map

```
TCL
│
├── TRANSACTION CONTROL
│   ├── BEGIN / START TRANSACTION
│   ├── COMMIT (make changes permanent)
│   └── ROLLBACK (undo all changes)
│
├── SAVEPOINTS (inside transaction)
│   ├── SAVEPOINT name
│   ├── ROLLBACK TO SAVEPOINT name (partial undo)
│   └── RELEASE SAVEPOINT name (discard savepoint)
│
├── ISOLATION LEVELS
│   ├── READ UNCOMMITTED (dirty reads ok)
│   ├── READ COMMITTED (default in PG)
│   ├── REPEATABLE READ
│   └── SERIALIZABLE (strictest)
│
├── ROW LOCKING
│   ├── SELECT ... FOR UPDATE (lock rows)
│   ├── FOR NO KEY UPDATE
│   ├── FOR SHARE
│   └── NOWAIT / SKIP LOCKED
│
├── DEADLOCKS
│   ├── What they are (two transactions waiting on each other)
│   ├── How PostgreSQL handles them (auto-detect, kill one)
│   └── How to avoid (consistent lock order, short transactions)
│
└── AUTOCOMMIT
    └── psql default: ON (each statement auto-commits)
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| BEGIN | `BEGIN;` | Starts a new transaction |
| COMMIT | `COMMIT;` | Saves all changes permanently |
| ROLLBACK | `ROLLBACK;` | Undoes all changes in the transaction |
| SAVEPOINT | `SAVEPOINT sp1;` | Creates a named rollback point |
| ROLLBACK TO SAVEPOINT | `ROLLBACK TO sp1;` | Undoes changes back to savepoint |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| RELEASE SAVEPOINT | `RELEASE sp1;` | Destroys a savepoint |
| BEGIN ISOLATION LEVEL | `BEGIN ISOLATION LEVEL SERIALIZABLE;` | Set isolation at start |
| SET TRANSACTION | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;` | Set isolation for next transaction |
| SELECT FOR UPDATE | `SELECT * FROM t WHERE id=1 FOR UPDATE;` | Locks selected rows for update |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| FOR NO KEY UPDATE | `SELECT * FROM t WHERE id=1 FOR NO KEY UPDATE;` | Weaker lock (allows concurrent FK inserts) |
| FOR SHARE | `SELECT * FROM t WHERE id=1 FOR SHARE;` | Shared lock (others can read, not write) |
| SKIP LOCKED | `SELECT * FROM t WHERE cond FOR UPDATE SKIP LOCKED;` | Skip already-locked rows |
| NOWAIT | `SELECT * FROM t WHERE id=1 FOR UPDATE NOWAIT;` | Error immediately if row is locked |
| READ ONLY transaction | `BEGIN READ ONLY;` | Transaction cannot modify data |

## Grammar Rules

1. A transaction must be started before any SAVEPOINT, COMMIT, or ROLLBACK. Without an active transaction, these are no-ops or errors.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
COMMIT;
```

2. ROLLBACK TO SAVEPOINT does not end the transaction — it only rewinds to the savepoint. Only a full ROLLBACK (or COMMIT) ends the transaction.

```sql
BEGIN;
SAVEPOINT a;
INSERT INTO logs VALUES ('step 1');
SAVEPOINT b;
INSERT INTO logs VALUES ('step 2');
ROLLBACK TO a;  -- undoes both inserts, transaction still active
INSERT INTO logs VALUES ('retry');
COMMIT;  -- only 'retry' is committed
```

3. Lock rows you intend to update by selecting them with FOR UPDATE inside a transaction. This prevents other transactions from modifying them until you COMMIT or ROLLBACK.

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
-- Check balance in application
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
```

## Theory

### ACID Properties

**Atomicity** — All statements in the transaction succeed, or all fail. No partial updates. **Consistency** — The database moves from one valid state to another. All constraints are satisfied before and after. **Isolation** — Concurrent transactions don't interfere. Each transaction sees a consistent snapshot. **Durability** — Once COMMIT returns, the change survives crashes. PostgreSQL writes to WAL (Write-Ahead Log) to guarantee this.

### Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Serialization Anomaly |
|---|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible | Possible |
| READ COMMITTED | No | Possible | Possible | Possible |
| REPEATABLE READ | No | No | No (PG) | Possible |
| SERIALIZABLE | No | No | No | No |

PostgreSQL's default is READ COMMITTED. In READ COMMITTED, each statement sees a snapshot of committed data as of the statement's start — not the transaction's start. REPEATABLE READ uses a snapshot from the transaction start, so the same query always returns the same rows. SERIALIZABLE guarantees transactions behave as if they ran one at a time.

### Deadlocks

A deadlock happens when Transaction A locks row 1 and waits for row 2, while Transaction B locks row 2 and waits for row 1. Neither can proceed. PostgreSQL detects deadlocks automatically and cancels one of the transactions with an error. To avoid deadlocks: always lock resources in the same order, keep transactions short, and use NOWAIT or SKIP LOCKED when appropriate.

### Lock Types (Quick Reference)

- **FOR UPDATE** — exclusive lock. No other transaction can FOR UPDATE/FOR SHARE these rows.
- **FOR NO KEY UPDATE** — weaker than FOR UPDATE. Allows concurrent FOR SHARE.
- **FOR SHARE** — shared lock. Others can also FOR SHARE, but no one can FOR UPDATE.

### DDL Auto-Commit

In PostgreSQL, DDL statements (CREATE, ALTER, DROP) can run inside a transaction and can be rolled back. This is different from MySQL where DDL auto-commits. You can wrap DDL in BEGIN...ROLLBACK in PostgreSQL.

---

# Chapter 5 — DCL (Data Control Language)

## Purpose

DCL controls who can access what. You use DCL to create users (roles), grant permissions, and revoke them. Every production database uses DCL to enforce the principle of least privilege — give each user only the permissions they need.

## Master Syntax Blueprint

```sql
-- DCL BLUEPRINT

-- Roles (users are roles with LOGIN)
CREATE ROLE <name> [LOGIN | NOLOGIN] [SUPERUSER | NOSUPERUSER]
  [CREATEDB | NOCREATEDB] [CREATEROLE | NOCREATEROLE]
  [INHERIT | NOINHERIT] [REPLICATION | NOREPLICATION]
  [PASSWORD 'string'] [VALID UNTIL 'timestamp']
  [CONNECTION LIMIT n];

ALTER ROLE <name> [RENAME TO new_name] [SET option = value];
DROP ROLE [IF EXISTS] <name>;

-- Grant permissions
GRANT <privilege> [, ...] ON <object> TO <role> [, ...]
  [WITH GRANT OPTION];

-- Revoke permissions
REVOKE [GRANT OPTION FOR] <privilege> [, ...] ON <object>
  FROM <role> [, ...] [CASCADE | RESTRICT];

-- Group membership
GRANT <role> TO <role> [WITH ADMIN OPTION];
REVOKE <role> FROM <role> [CASCADE | RESTRICT];
```

## Mind Map

```
DCL
│
├── ROLES (Users)
│   ├── CREATE ROLE / CREATE USER
│   ├── ALTER ROLE
│   ├── DROP ROLE
│   ├── Role attributes (LOGIN, SUPERUSER, CREATEDB, CREATEROLE, REPLICATION)
│   ├── Password management (PASSWORD, VALID UNTIL)
│   └── CONNECTION LIMIT
│
├── PRIVILEGES ON DATABASE
│   ├── CREATE, CONNECT, TEMP, TEMPORARY
│   └── GRANT / REVOKE ON DATABASE
│
├── PRIVILEGES ON SCHEMA
│   ├── CREATE, USAGE
│   └── GRANT / REVOKE ON SCHEMA
│
├── PRIVILEGES ON TABLES
│   ├── SELECT, INSERT, UPDATE, DELETE
│   ├── TRUNCATE, REFERENCES, TRIGGER
│   └── GRANT / REVOKE ON TABLE (or ALL TABLES IN SCHEMA)
│
├── PRIVILEGES ON SEQUENCES
│   ├── USAGE, SELECT, UPDATE
│   └── GRANT / REVOKE ON SEQUENCE
│
├── PRIVILEGES ON FUNCTIONS
│   ├── EXECUTE
│   └── GRANT / REVOKE ON FUNCTION
│
├── COLUMN-LEVEL PRIVILEGES
│   └── GRANT SELECT (col1, col2) ON t TO role;
│
├── DEFAULT PRIVILEGES
│   └── ALTER DEFAULT PRIVILEGES ... GRANT ...;
│
├── GROUP MEMBERSHIP
│   ├── GRANT role TO user
│   └── REVOKE role FROM user
│
├── GRANT OPTION / ADMIN OPTION
│   ├── WITH GRANT OPTION (user can grant privilege to others)
│   └── WITH ADMIN OPTION (user can grant role to others)
│
└── INSPECTION
    ├── \du (list roles in psql)
    ├── \dp (list table privileges)
    └── SELECT * FROM information_schema.table_privileges;
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE USER | `CREATE USER name WITH PASSWORD 'secret';` | Creates a login user |
| GRANT SELECT | `GRANT SELECT ON t TO user;` | Allows reading a table |
| GRANT INSERT | `GRANT INSERT ON t TO user;` | Allows inserting into a table |
| GRANT UPDATE | `GRANT UPDATE ON t TO user;` | Allows updating a table |
| GRANT DELETE | `GRANT DELETE ON t TO user;` | Allows deleting from a table |
| GRANT ALL | `GRANT ALL PRIVILEGES ON t TO user;` | Gives all table permissions |
| REVOKE | `REVOKE SELECT ON t FROM user;` | Removes a permission |
| DROP USER | `DROP USER [IF EXISTS] name;` | Removes a user |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| GRANT ON ALL TABLES | `GRANT SELECT ON ALL TABLES IN SCHEMA public TO user;` | Permission on all existing tables |
| ALTER DEFAULT PRIVILEGES | `ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO user;` | Auto-grant on future tables |
| GRANT role | `GRANT readonly TO alice;` | Adds user to a role group |
| WITH GRANT OPTION | `GRANT SELECT ON t TO user WITH GRANT OPTION;` | User can grant this to others |
| GRANT ON SCHEMA | `GRANT USAGE ON SCHEMA public TO user;` | Allows accessing objects in schema |
| GRANT ON DATABASE | `GRANT CONNECT ON DATABASE mydb TO user;` | Allows connecting to database |
| GRANT EXECUTE | `GRANT EXECUTE ON FUNCTION func() TO user;` | Allows running a function |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| Column privileges | `GRANT SELECT (id, name) ON t TO user;` | Permission on specific columns |
| Row-level security | `CREATE POLICY ... ON t FOR SELECT USING (col = current_user);` | Fine-grained row filtering |
| REVOKE GRANT OPTION | `REVOKE GRANT OPTION FOR SELECT ON t FROM user;` | Remove grant ability |
| VALID UNTIL | `CREATE USER name PASSWORD 'x' VALID UNTIL '2025-01-01';` | Auto-expiring user |
| CONNECTION LIMIT | `CREATE USER name CONNECTION LIMIT 5;` | Limit concurrent connections |

## Grammar Rules

1. In PostgreSQL, users ARE roles with the LOGIN attribute. CREATE USER is just CREATE ROLE ... LOGIN. A role without LOGIN is a group you can grant to other users.

```sql
CREATE ROLE app_readonly;
GRANT app_readonly TO alice;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;
```

2. ALTER DEFAULT PRIVILEGES affects only FUTURE objects — not existing ones. To set up permissions for both, combine with GRANT ON ALL TABLES.

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;
```

3. REVOKE removes exactly what was granted. If user got SELECT via both a direct GRANT and a role membership, revoking the direct grant still leaves the role-based permission.

## Theory

### The PostgreSQL Privilege Model

Privileges are granted at different levels: database (CONNECT, CREATE), schema (USAGE, CREATE), table (SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER), sequence (USAGE, SELECT, UPDATE), function (EXECUTE). A user must have USAGE on the schema AND SELECT on the table to read data. The `public` role means "everyone" — be careful with GRANT TO public.

### Role Inheritance

By default, roles inherit privileges from roles they are members of (INHERIT is ON). If alice is a member of app_readonly, she automatically gets all privileges granted to app_readonly. NOINHERIT means the user must explicitly SET ROLE to use those privileges.

### Row-Level Security (RLS)

RLS allows restricting which rows a user can see within a table, beyond table-level GRANTs. You create policies that act as automatic WHERE clauses. Enable with `ALTER TABLE t ENABLE ROW LEVEL SECURITY`.

```sql
CREATE POLICY user_own_data ON orders
  FOR SELECT
  USING (user_id = current_user);
```

---

# Chapter 6 — Stored Procedures & Functions

## Purpose

Stored procedures and functions let you save reusable SQL logic directly in the database. Instead of sending multiple queries from your application, you call one procedure. Functions return values and can be used inside SELECT. Procedures run multi-step operations with transaction control. Both reduce network roundtrips and centralize business logic.

## Master Syntax Blueprint

```sql
-- FUNCTION BLUEPRINT
CREATE [OR REPLACE] FUNCTION <name>(
  [param_name param_type [DEFAULT value] [, ...]]
)
RETURNS <return_type>
LANGUAGE { sql | plpgsql | python | ... }
[IMMUTABLE | STABLE | VOLATILE]
[STRICT | CALLED ON NULL INPUT]
[SECURITY DEFINER | SECURITY INVOKER]
[PARALLEL { SAFE | RESTRICTED | UNSAFE }]
AS $$
  -- function body
$$;

-- PROCEDURE BLUEPRINT
CREATE [OR REPLACE] PROCEDURE <name>(
  [IN | OUT | INOUT] param_name param_type, ...
)
LANGUAGE { sql | plpgsql }
AS $$
  -- procedure body (can COMMIT/ROLLBACK)
$$;

-- Execution
SELECT func_name(args);          -- call a function
CALL proc_name(args);            -- call a procedure

-- Removal
DROP FUNCTION [IF EXISTS] func_name(param_types);
DROP PROCEDURE [IF EXISTS] proc_name(param_types);
```

## Mind Map

```
STORED ROUTINES
│
├── FUNCTIONS (return a value)
│   ├── Can be used in SELECT / WHERE / FROM
│   ├── Cannot COMMIT/ROLLBACK
│   ├── Return types: scalar, SETOF (multiple rows), TABLE, TRIGGER
│   ├── Languages: SQL, PL/pgSQL, PL/Python, PL/Perl, C
│   ├── Volatility categories:
│   │   ├── IMMUTABLE (same args = same result, no DB reads)
│   │   ├── STABLE (same args = same result within a statement)
│   │   └── VOLATILE (can return different results, default)
│   └── Security: SECURITY INVOKER (default) vs SECURITY DEFINER
│
├── PROCEDURES (perform actions)
│   ├── Called with CALL
│   ├── CAN use COMMIT/ROLLBACK
│   ├── IN, OUT, INOUT parameters
│   └── PostgreSQL 11+
│
└── PL/PGSQL BASICS
    ├── DECLARE (variable declarations)
    ├── BEGIN ... END blocks
    ├── IF / ELSIF / ELSE
    ├── LOOP / WHILE / FOR
    ├── RETURN / RETURN NEXT / RETURN QUERY
    └── RAISE NOTICE (debug output)
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE FUNCTION | `CREATE FUNCTION add(a INT, b INT) RETURNS INT AS $$ SELECT a + b; $$ LANGUAGE sql;` | Creates a reusable function |
| SELECT function | `SELECT add(2, 3);` | Calls a function in a query |
| CREATE PROCEDURE | `CREATE PROCEDURE log(msg TEXT) LANGUAGE sql AS $$ INSERT INTO logs VALUES (msg); $$;` | Creates a procedure |
| CALL procedure | `CALL log('hello');` | Executes a procedure |
| DROP FUNCTION | `DROP FUNCTION add(INT, INT);` | Removes a function |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| OR REPLACE | `CREATE OR REPLACE FUNCTION ...;` | Replaces function without DROP |
| IMMUTABLE | `... IMMUTABLE ...` | Marks function as pure (enables optimizer) |
| RETURNS TABLE | `RETURNS TABLE(col TYPE, ...)` | Returns multiple rows/columns |
| RETURNS SETOF | `RETURNS SETOF table_name` | Returns rows matching table structure |
| SECURITY DEFINER | `... SECURITY DEFINER ...` | Runs with privileges of the owner |
| STRICT | `... STRICT ...` | Returns NULL if any argument is NULL |
| IN/OUT params | `CREATE PROCEDURE p(IN id INT, OUT name TEXT)` | Output parameters |
| INOUT params | `INOUT param TYPE` | Input and output in one parameter |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| PL/pgSQL variables | `DECLARE v INT := 0;` | Local variables in function body |
| RETURN QUERY | `RETURN QUERY SELECT ...;` | Returns query results directly |
| EXCEPTION block | `BEGIN ... EXCEPTION WHEN ... THEN ... END;` | Error handling in PL/pgSQL |
| LANGUAGE C | `LANGUAGE C` | C-language function (max performance) |
| PARALLEL SAFE | `... PARALLEL SAFE;` | Function can run in parallel workers |
| OVERLOADING | Multiple functions same name, different params | Polymorphic functions |

## Grammar Rules

1. Functions cannot COMMIT or ROLLBACK. If you need transaction control inside your routine, use a PROCEDURE.

2. A function's parameter types are part of its signature. `DROP FUNCTION add(INT, INT)` requires the types to identify which overload to drop.

```sql
DROP FUNCTION add(INT, INT);
```

3. IMMUTABLE functions with the same arguments always return the same result. The optimizer can constant-fold them (compute once, reuse). Mark a function as IMMUTABLE only if it truly is.

```sql
CREATE FUNCTION tax(amount DECIMAL) RETURNS DECIMAL
IMMUTABLE LANGUAGE sql AS $$ SELECT amount * 0.10; $$;
```

## Theory

### When to Use a Function vs a Procedure

Use a function when you need to return a value and use it in a query — calculations, formatting, aggregations. Use a procedure when you need to perform actions (inserts, updates, deletes) and possibly control transactions. Functions are composable (`SELECT func(col) FROM t`); procedures are not.

### PL/pgSQL Quick Start

```sql
CREATE OR REPLACE FUNCTION get_high_earners(min_salary DECIMAL)
RETURNS TABLE(name TEXT, salary DECIMAL)
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
    SELECT e.name, e.salary
    FROM employees e
    WHERE e.salary > min_salary
    ORDER BY e.salary DESC;
END;
$$;

SELECT * FROM get_high_earners(80000);
```

### SECURITY DEFINER

By default, functions run with the privileges of the caller (SECURITY INVOKER). SECURITY DEFINER runs the function with the privileges of the user who created it. This is powerful for giving limited users access to specific operations without granting them direct table access.

```sql
CREATE FUNCTION delete_old_logs() RETURNS VOID
SECURITY DEFINER
LANGUAGE sql AS $$ DELETE FROM logs WHERE created_at < NOW() - INTERVAL '90 days'; $$;
```

---

# Chapter 7 — Triggers

## Purpose

Triggers are functions that fire automatically when a DML event (INSERT, UPDATE, DELETE) happens on a table. Use them for audit logging, enforcing complex business rules, auto-updating timestamps, and maintaining derived data. They run inside the transaction that fired them.

## Master Syntax Blueprint

```sql
-- TRIGGER BLUEPRINT — two steps

-- Step 1: Create the trigger function (must return TRIGGER)
CREATE [OR REPLACE] FUNCTION trigger_function_name()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
  -- OLD = row before change (for UPDATE/DELETE)
  -- NEW = row after change (for INSERT/UPDATE)
  -- TG_OP = 'INSERT', 'UPDATE', 'DELETE', or 'TRUNCATE'
  RETURN NEW;  -- or OLD for DELETE, NULL to skip the row
END;
$$;

-- Step 2: Attach trigger to a table
CREATE [OR REPLACE] TRIGGER trigger_name
  { BEFORE | AFTER | INSTEAD OF }
  { INSERT | UPDATE | DELETE | TRUNCATE }
  [OR INSERT OR UPDATE OR DELETE ...]
  ON table_name
  [FOR EACH ROW | FOR EACH STATEMENT]
  [WHEN (condition)]
  EXECUTE FUNCTION trigger_function_name();

-- Removal
DROP TRIGGER [IF EXISTS] trigger_name ON table_name;

-- Management
ALTER TABLE table_name DISABLE TRIGGER trigger_name;
ALTER TABLE table_name ENABLE TRIGGER trigger_name;
```

## Mind Map

```
TRIGGERS
│
├── TIMING
│   ├── BEFORE (fires before the row/statement executes)
│   ├── AFTER (fires after the row/statement executes)
│   └── INSTEAD OF (replaces the action, for views)
│
├── EVENTS
│   ├── INSERT
│   ├── UPDATE [OF column]
│   ├── DELETE
│   └── TRUNCATE
│
├── GRANULARITY
│   ├── FOR EACH ROW (fires once per row — has OLD/NEW)
│   └── FOR EACH STATEMENT (fires once per statement)
│
├── CONDITIONAL
│   └── WHEN (condition) — only fire when condition is true
│
├── SPECIAL VARIABLES (in FOR EACH ROW)
│   ├── NEW — the new row (INSERT, UPDATE)
│   ├── OLD — the old row (UPDATE, DELETE)
│   └── TG_OP — 'INSERT', 'UPDATE', 'DELETE', 'TRUNCATE'
│
├── COMMON USES
│   ├── Audit logging (AFTER INSERT/UPDATE/DELETE)
│   ├── Auto-set timestamps (BEFORE INSERT/UPDATE)
│   ├── Validate complex rules (BEFORE INSERT/UPDATE)
│   ├── Maintain counters/summary tables
│   └── Notify external systems (LISTEN/NOTIFY)
│
└── MANAGEMENT
    ├── DISABLE / ENABLE TRIGGER
    └── ALTER TABLE ... ENABLE REPLICA TRIGGER
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE TRIGGER | `CREATE TRIGGER t BEFORE INSERT ON tbl FOR EACH ROW EXECUTE FUNCTION f();` | Creates a trigger |
| DROP TRIGGER | `DROP TRIGGER t ON tbl;` | Removes a trigger |
| Trigger function | Returns TRIGGER, uses NEW/OLD | Function that a trigger calls |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| AFTER trigger | `CREATE TRIGGER t AFTER UPDATE ON tbl ...` | Fires after row is written |
| INSTEAD OF | `CREATE TRIGGER t INSTEAD OF INSERT ON view ...` | Redirects DML on views |
| FOR EACH STATEMENT | `CREATE TRIGGER t AFTER INSERT ON tbl FOR EACH STATEMENT ...` | Fires once per SQL statement |
| WHEN condition | `CREATE TRIGGER t BEFORE UPDATE ON tbl FOR EACH ROW WHEN (NEW.price <> OLD.price) ...` | Conditional trigger |
| UPDATE OF | `CREATE TRIGGER t BEFORE UPDATE OF price ON tbl ...` | Only fire when specific columns change |
| RETURN NULL | Returning NULL in BEFORE trigger skips the row | Silently cancel row operation |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| Multiple events | `CREATE TRIGGER t AFTER INSERT OR UPDATE OR DELETE ON tbl ...` | One trigger for multiple events |
| DISABLE TRIGGER | `ALTER TABLE tbl DISABLE TRIGGER t;` | Temporarily disables trigger |
| ENABLE TRIGGER | `ALTER TABLE tbl ENABLE TRIGGER t;` | Re-enables trigger |
| EVENT TRIGGER | `CREATE EVENT TRIGGER ... ON ddl_command_start ...` | Fires on DDL events (PG 9.3+) |
| Transition tables | `REFERENCING OLD TABLE AS ... NEW TABLE AS ...` | Access all changed rows in statement trigger |

## Grammar Rules

1. A trigger function MUST return TRIGGER and be defined BEFORE the trigger that uses it. The trigger only references the function — they are separate objects.

2. In a BEFORE trigger, returning NULL cancels the operation for that row (INSERT/UPDATE is skipped). For DELETE, returning OLD allows it; returning NULL cancels it.

3. AFTER triggers cannot modify NEW — the row is already written. Use BEFORE triggers to change data before it is stored.

## Theory

### Trigger Execution Order

For the same event and timing (e.g., BEFORE UPDATE), triggers fire in alphabetical order by trigger name. Within a single table: all BEFORE STATEMENT triggers, then all BEFORE EACH ROW triggers, then the actual operation, then all AFTER EACH ROW triggers, then all AFTER STATEMENT triggers.

### Classic Audit Trigger Example

```sql
CREATE TABLE audit_log (
  id SERIAL PRIMARY KEY,
  table_name TEXT,
  operation TEXT,
  old_data JSONB,
  new_data JSONB,
  changed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
  INSERT INTO audit_log (table_name, operation, old_data, new_data)
  VALUES (
    TG_TABLE_NAME,
    TG_OP,
    CASE WHEN TG_OP IN ('UPDATE','DELETE') THEN to_jsonb(OLD) ELSE NULL END,
    CASE WHEN TG_OP IN ('INSERT','UPDATE') THEN to_jsonb(NEW) ELSE NULL END
  );
  RETURN NEW;
END;
$$;

CREATE TRIGGER audit_users
  AFTER INSERT OR UPDATE OR DELETE ON users
  FOR EACH ROW EXECUTE FUNCTION audit_trigger();
```

### Triggers vs Application Logic

Triggers run inside the database transaction — they are guaranteed to fire and cannot be bypassed by application bugs. The downside: they are invisible to application code, making debugging harder. Use triggers for cross-cutting concerns (audit, timestamps) that must fire regardless of which application touches the table.

---

# Chapter 8 — Indexes

## Purpose

Indexes are the single most important performance tool in SQL. They are separate data structures that let the database find rows without scanning the entire table — the same way a book index lets you find a topic without reading every page. Without indexes, every query does a full table scan. With the right indexes, queries that used to take minutes take milliseconds.

## Master Syntax Blueprint

```sql
-- INDEX BLUEPRINT

CREATE [UNIQUE] INDEX [CONCURRENTLY] [IF NOT EXISTS] <index_name>
  ON <table_name> [USING <method>]
  (col1 [ASC | DESC] [NULLS FIRST | NULLS LAST], col2, ...)
  [INCLUDE (col3, col4)]                    -- covering index (PG 11+)
  [WITH (fillfactor = 70)]                  -- storage parameters
  [TABLESPACE <tablespace_name>]
  [WHERE <condition>];                       -- partial index

-- Index methods:
-- btree (default, for =, <, >, BETWEEN, LIKE 'abc%', ORDER BY)
-- hash (for = only)
-- gist (for geometry, full-text search)
-- gin (for full-text search, arrays, JSONB)
-- brin (for very large tables with natural ordering)

-- Removal
DROP INDEX [CONCURRENTLY] [IF EXISTS] <index_name> [CASCADE | RESTRICT];

-- Rebuild
REINDEX [CONCURRENTLY] INDEX <index_name>;
REINDEX TABLE <table_name>;

-- Analysis
EXPLAIN ANALYZE SELECT ...;
-- Look for: Seq Scan (bad) vs Index Scan / Index Only Scan (good)
```

## Mind Map

```
INDEXES
│
├── B-TREE (default, covers 95% of needs)
│   ├── =, <, >, <=, >=, BETWEEN
│   ├── LIKE 'prefix%' (not '%middle%')
│   ├── ORDER BY
│   └── Composite (multi-column) — left-to-right usable
│
├── SPECIAL INDEX TYPES
│   ├── HASH — only = operator, smaller than btree
│   ├── GIST — geometry (PostGIS), full-text, ranges
│   ├── GIN — full-text (tsvector), arrays, JSONB
│   └── BRIN — block-range, for huge tables with natural ordering
│
├── INDEX VARIATIONS
│   ├── UNIQUE INDEX — enforces uniqueness + indexes
│   ├── Partial index (WHERE clause) — index subset of rows
│   ├── Covering index (INCLUDE) — avoid table lookup
│   ├── Expression index — index on computed expression
│   ├── CONCURRENTLY — build without blocking writes
│   └── Multicolumn — order of columns matters
│
├── QUERY PLANS (EXPLAIN)
│   ├── Seq Scan — reading every row (bad on large tables)
│   ├── Index Scan — using index + reading table rows
│   ├── Index Only Scan — using index only (no table access)
│   ├── Bitmap Index Scan — combining multiple index results
│   └── cost, actual time, rows — how to read the plan
│
├── WHEN INDEXES HURT
│   ├── Slows INSERT / UPDATE / DELETE (index must be maintained)
│   ├── Too many indexes confuse the planner
│   └── Unused indexes waste disk space and write performance
│
└── FINDING INDEX ISSUES
    ├── pg_stat_user_indexes (index usage stats)
    ├── pg_stat_user_tables (sequential scan counts)
    └── idx_scan vs idx_tup_fetch
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE INDEX | `CREATE INDEX idx ON t (col);` | Speeds up WHERE col = value queries |
| CREATE UNIQUE INDEX | `CREATE UNIQUE INDEX idx ON t (col);` | Enforces uniqueness and creates index |
| DROP INDEX | `DROP INDEX idx;` | Removes an index |
| Composite index | `CREATE INDEX idx ON t (a, b);` | Index on multiple columns (used left-to-right) |
| EXPLAIN ANALYZE | `EXPLAIN ANALYZE SELECT ...;` | Shows actual execution plan and timing |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| CREATE INDEX CONCURRENTLY | `CREATE INDEX CONCURRENTLY idx ON t (col);` | Build index without locking writes |
| Partial index | `CREATE INDEX idx ON t (col) WHERE active = TRUE;` | Only index matching rows |
| Expression index | `CREATE INDEX idx ON t (LOWER(col));` | Index on function result |
| Covering index | `CREATE INDEX idx ON t (a) INCLUDE (b, c);` | Index-only scan without returning to table |
| REINDEX | `REINDEX INDEX idx;` | Rebuilds an index (fixes bloat) |
| Read query plan | Identify Seq Scan, cost, actual time, row estimates vs actual | Understand why a query is slow |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| GIN index | `CREATE INDEX idx ON t USING GIN (json_col);` | For JSONB, full-text search |
| GIST index | `CREATE INDEX idx ON t USING GIST (geom_col);` | For geometry/range types |
| BRIN index | `CREATE INDEX idx ON t USING BRIN (created_at);` | For very large time-series tables |
| DROP INDEX CONCURRENTLY | `DROP INDEX CONCURRENTLY idx;` | Drop without locking |
| REINDEX CONCURRENTLY | `REINDEX INDEX CONCURRENTLY idx;` | Rebuild without locking |
| Index stats | `SELECT * FROM pg_stat_user_indexes WHERE relname = 't';` | See index usage |

## Grammar Rules

1. Composite index column order is critical. An index on (a, b) supports queries filtering on a alone, but NOT queries filtering on b alone. The leftmost column must appear in the WHERE clause.

```sql
CREATE INDEX idx ON orders (user_id, created_at);
-- Fast: WHERE user_id = 5
-- Fast: WHERE user_id = 5 AND created_at > '2024-01-01'
-- Slow: WHERE created_at > '2024-01-01' (user_id not in query)
```

2. LIKE with a leading wildcard (`'%term'`) cannot use a btree index. Consider full-text search (GIN + tsvector) for free-text queries.

```sql
-- Can use index
WHERE name LIKE 'Alice%';

-- Cannot use btree index — consider GIN/tsvector
WHERE name LIKE '%Alice%';
```

3. Partial indexes are ideal for filtering common conditions. An index on active orders only is smaller, faster to scan, and faster to maintain.

```sql
CREATE INDEX idx_active_orders ON orders (user_id) WHERE status = 'active';
```

## Theory

### How B-Tree Indexes Work

A B-Tree is a balanced tree where every leaf is at the same depth. Each node contains keys and pointers. Finding a value requires O(log n) page reads — for a billion-row table, about 3-4 reads. The leaf nodes are doubly-linked, supporting both equality and range scans efficiently. The index stores key values and a pointer (TID) to the actual table row.

### Index Scan vs Index Only Scan

An Index Scan reads the index, finds matching keys, then reads the corresponding table rows to get columns not in the index. An Index Only Scan reads just the index because all needed columns are in the index (either in the key or via INCLUDE). Index Only Scans are faster because they skip the table access entirely — but they require visibility checks against the visibility map.

### When Indexes Hurt Performance

Every INSERT creates a new index entry in every index on the table. Every UPDATE that changes an indexed column must remove the old entry and insert a new one. Every DELETE must remove entries from all indexes. On write-heavy tables, too many indexes can kill performance. Monitor with `pg_stat_user_indexes` — if `idx_scan` is 0 after weeks, drop the index.

### EXPLAIN Output

Key things to read: "Seq Scan" = full table scan (bad on large tables). "Index Scan" = index used, table accessed. "Index Only Scan" = index used, table not accessed (best). cost numbers: first is startup, second is total. actual time: how long it really took. rows: estimated vs actual — large discrepancies mean outdated statistics (run ANALYZE).

---

# Chapter 9 — Constraints

## Purpose

Constraints are rules enforced by the database engine — not your application code. They guarantee data correctness at the deepest level. No buggy query, no rogue script, no different client library can bypass a constraint. Understanding constraints deeply means you can push data integrity into the database layer where it belongs, instead of hoping every application gets it right.

## Master Syntax Blueprint

```sql
-- CONSTRAINT BLUEPRINT — five types

-- 1. PRIMARY KEY (unique + not null, one per table)
[CONSTRAINT name] PRIMARY KEY (col1 [, col2, ...])

-- 2. FOREIGN KEY (value must exist in referenced table)
[CONSTRAINT name] FOREIGN KEY (col1 [, col2, ...])
  REFERENCES parent_table (parent_col [, ...])
  [ON DELETE { CASCADE | SET NULL | SET DEFAULT | RESTRICT | NO ACTION }]
  [ON UPDATE { CASCADE | SET NULL | SET DEFAULT | RESTRICT | NO ACTION }]
  [DEFERRABLE [INITIALLY DEFERRED | INITIALLY IMMEDIATE]]

-- 3. UNIQUE (all values distinct, allows NULLs)
[CONSTRAINT name] UNIQUE (col1 [, col2, ...])
  [DEFERRABLE]

-- 4. CHECK (boolean condition on each row)
[CONSTRAINT name] CHECK (condition)
  [NO INHERIT]

-- 5. NOT NULL (column cannot be NULL)
col TYPE NOT NULL

-- Constraint management
ALTER TABLE t ADD CONSTRAINT name ...;
ALTER TABLE t DROP CONSTRAINT name [CASCADE | RESTRICT];
ALTER TABLE t ALTER CONSTRAINT name DEFERRABLE;
ALTER TABLE t VALIDATE CONSTRAINT name;

-- Set constraint mode for current transaction
SET CONSTRAINTS { ALL | name [, ...] } { DEFERRED | IMMEDIATE };
```

## Mind Map

```
CONSTRAINTS
│
├── PRIMARY KEY
│   ├── Unique + NOT NULL automatically
│   ├── One per table
│   ├── Creates a unique btree index
│   └── Composite: spans multiple columns
│
├── FOREIGN KEY
│   ├── Enforces referential integrity
│   ├── Must reference PRIMARY KEY or UNIQUE
│   ├── Referential actions:
│   │   ├── CASCADE (propagate delete/update to child)
│   │   ├── SET NULL (set child FK to NULL)
│   │   ├── SET DEFAULT (set child FK to default)
│   │   ├── RESTRICT (prevent if children exist)
│   │   └── NO ACTION (check at end of statement)
│   └── DEFERRABLE (check at commit time vs statement time)
│
├── UNIQUE
│   ├── All non-NULL values must differ
│   ├── NULLs are not considered equal (multiple NULLs allowed)
│   ├── Composite: combination of columns must be unique
│   └── Creates a unique btree index
│
├── CHECK
│   ├── Row-level boolean expression
│   ├── Can reference multiple columns in same row
│   ├── Cannot reference other tables (use triggers or FK)
│   └── NO INHERIT (does not apply to child tables)
│
├── NOT NULL
│   ├── Simplest constraint
│   ├── Column-level only
│   └── Actually stored as CHECK (col IS NOT NULL)
│
├── DEFERRABLE CONSTRAINTS
│   ├── IMMEDIATE (checked after each statement — default)
│   ├── DEFERRED (checked at COMMIT time)
│   └── Use case: circular references during bulk load
│
├── CONSTRAINT MANAGEMENT
│   ├── ADD / DROP CONSTRAINT
│   ├── VALIDATE CONSTRAINT (validate without locking)
│   ├── NOT VALID (add constraint without checking existing data)
│   └── SET CONSTRAINTS (change mode for transaction)
│
└── EXCLUSION CONSTRAINTS (PostgreSQL extension)
    ├── Like UNIQUE but with arbitrary operators
    └── Example: no two reservations can overlap in time
```

## Command Categories

### Basic — Learn These First

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| PRIMARY KEY | `id INT PRIMARY KEY` | Unique identifier for every row |
| FOREIGN KEY | `user_id INT REFERENCES users(id)` | Must exist in parent table |
| UNIQUE | `email TEXT UNIQUE` | No duplicate values |
| NOT NULL | `name TEXT NOT NULL` | Column must have a value |
| CHECK | `age INT CHECK (age >= 0)` | Value must satisfy condition |
| ADD CONSTRAINT | `ALTER TABLE t ADD CONSTRAINT ...;` | Adds constraint to existing table |
| DROP CONSTRAINT | `ALTER TABLE t DROP CONSTRAINT name;` | Removes a constraint |

### Intermediate — Need to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| ON DELETE CASCADE | `FOREIGN KEY ... REFERENCES p ON DELETE CASCADE` | Delete children when parent deleted |
| ON DELETE SET NULL | `FOREIGN KEY ... REFERENCES p ON DELETE SET NULL` | Set FK to NULL when parent deleted |
| Composite PK | `PRIMARY KEY (a, b)` | Unique on combination of columns |
| Composite FK | `FOREIGN KEY (a, b) REFERENCES p(a, b)` | References composite key |
| DEFERRABLE | `... DEFERRABLE INITIALLY IMMEDIATE` | Check at COMMIT not per-statement |
| SET CONSTRAINTS | `SET CONSTRAINTS ALL DEFERRED;` | Make all deferred constraints check at COMMIT |
| NOT VALID | `ALTER TABLE t ADD CONSTRAINT c CHECK (x) NOT VALID;` | Add constraint without checking existing data |
| VALIDATE | `ALTER TABLE t VALIDATE CONSTRAINT c;` | Validate constraint after NOT VALID add |

### Advanced — Nice to Know

| Command | Syntax Blueprint | What It Does |
|---|---|---|
| Exclusion constraint | `EXCLUDE USING GIST (room WITH =, during WITH &&)` | Prevent overlapping ranges |
| NO INHERIT | `CHECK (x > 0) NO INHERIT` | Constraint not inherited by child tables |
| ALTER CONSTRAINT | `ALTER TABLE t ALTER CONSTRAINT c DEFERRABLE;` | Change deferrability |
| Domain constraints | `CREATE DOMAIN positive_int AS INT CHECK (VALUE > 0);` | Reusable constraint across tables |
| Information schema | `SELECT * FROM information_schema.table_constraints;` | Query all constraints |

## Grammar Rules

1. A foreign key must reference a column with a PRIMARY KEY or UNIQUE constraint. The data types must match exactly.

2. CHECK constraints cannot contain subqueries or reference other tables. For cross-table validation, use triggers.

```sql
-- OK: within same row
CHECK (end_date > start_date)

-- Not allowed: subquery
CHECK (user_id IN (SELECT id FROM valid_users))
```

3. DEFERRED constraints are checked at COMMIT, not after each statement. This allows temporary violations during a transaction — useful for circular references.

```sql
BEGIN;
SET CONSTRAINTS ALL DEFERRED;
INSERT INTO departments VALUES (1, 'Engineering', 10);  -- references employee 10
INSERT INTO employees VALUES (10, 'Alice', 1);           -- references department 1
COMMIT;  -- both foreign keys checked here, both valid
```

## Theory

### Why Constraints at the Database Level

Application-level validation can be bypassed by another application, a migration script, a data import, or a bug. Database constraints are the last line of defense — they fire on every write from any source. If your data must be correct, put the rule in the database.

### ON DELETE CASCADE vs RESTRICT

CASCADE means "if the parent goes, the children go too." Use it for composition relationships (order_items belong to orders). RESTRICT means "you cannot delete the parent if children exist." Use it for association relationships (you cannot delete a product if it's referenced by any order). NO ACTION is similar to RESTRICT but checked at the end of the statement, allowing temporary violations within a statement.

### DEFERRABLE Constraints

By default, constraints are checked after each statement (IMMEDIATE). DEFERRABLE allows delaying the check until COMMIT. This is essential for bulk loading interdependent data or handling circular references (employee manages department, department contains employee).

```sql
CREATE TABLE departments (
  id INT PRIMARY KEY,
  name TEXT,
  manager_id INT
);

CREATE TABLE employees (
  id INT PRIMARY KEY,
  name TEXT,
  dept_id INT REFERENCES departments(id)
);

ALTER TABLE departments
  ADD CONSTRAINT dept_mgr_fk
  FOREIGN KEY (manager_id) REFERENCES employees(id)
  DEFERRABLE INITIALLY DEFERRED;
```

### Exclusion Constraints (PostgreSQL Extension)

Beyond simple uniqueness, exclusion constraints use arbitrary operators. The classic example: no two room bookings can overlap in time.

```sql
CREATE TABLE reservations (
  room_id INT,
  during TSRANGE,
  EXCLUDE USING GIST (room_id WITH =, during WITH &&)
);
-- && means "overlaps" — prevents double-booking
```

### NOT VALID — Safe Constraint Addition

Adding a CHECK constraint with NOT VALID does not scan existing rows — it only applies to new writes. You can then VALIDATE CONSTRAINT later (which does scan, but holds a weaker lock). This allows adding constraints to large production tables without downtime.

```sql
ALTER TABLE orders ADD CONSTRAINT chk_total CHECK (total >= 0) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT chk_total;
```

---

# Final Chapter — Complete SQL Master Reference

## SQL Pillar Summary

| Pillar | Full Name | Role | Key Commands |
|---|---|---|---|
| DDL | Data Definition Language | Build and destroy structures | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| DML | Data Manipulation Language | Write data | INSERT, UPDATE, DELETE, MERGE, COPY |
| DQL | Data Query Language | Read data | SELECT, JOIN, WHERE, GROUP BY, WINDOW, CTE, UNION |
| TCL | Transaction Control Language | Manage transactions | BEGIN, COMMIT, ROLLBACK, SAVEPOINT |
| DCL | Data Control Language | Control access | GRANT, REVOKE, CREATE ROLE, ALTER ROLE |

## SQL Execution Order (Full)

1. **FROM** — Identify tables, process joins (including LATERAL). Build virtual table.
2. **WHERE** — Filter individual rows. Aggregates not allowed here.
3. **GROUP BY** — Form groups. Non-aggregated SELECT columns must be here.
4. **HAVING** — Filter groups. Aggregates allowed.
5. **WINDOW** — Compute window functions (can use aggregates from GROUP BY).
6. **SELECT** — Compute expressions, aliases. DISTINCT removes duplicates here.
7. **ORDER BY** — Sort. Aliases from SELECT are visible.
8. **LIMIT / OFFSET** — Slice the sorted result.

## Complete Combined Example — Online Store

```sql
-- =============================
-- DDL: Build the schema
-- =============================

CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  price DECIMAL(10,2) NOT NULL CHECK (price >= 0),
  stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(id) ON DELETE RESTRICT,
  order_date TIMESTAMP DEFAULT NOW(),
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending','shipped','cancelled')),
  total DECIMAL(12,2) DEFAULT 0
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price DECIMAL(10,2) NOT NULL
);

CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_order_items_order ON order_items(order_id);

-- =============================
-- DML + TCL: Populate with data
-- =============================

BEGIN;

INSERT INTO customers (name, email) VALUES
  ('Alice', 'alice@example.com'),
  ('Bob', 'bob@example.com');

INSERT INTO products (name, price, stock) VALUES
  ('Laptop', 999.99, 10),
  ('Mouse', 29.99, 50);

-- Place an order atomically
INSERT INTO orders (customer_id, status) VALUES (1, 'pending') RETURNING id;
-- Assume returned id = 1

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
  (1, 1, 1, 999.99),
  (1, 2, 2, 29.99);

UPDATE orders SET total = (
  SELECT SUM(quantity * unit_price) FROM order_items WHERE order_id = 1
) WHERE id = 1;

UPDATE products SET stock = stock - 1 WHERE id = 1;
UPDATE products SET stock = stock - 2 WHERE id = 2;

COMMIT;

-- =============================
-- DQL: Query the data
-- =============================

-- Order summary with customer and total
SELECT c.name AS customer, o.id AS order_id, o.total, o.status
FROM customers c
JOIN orders o ON c.id = o.customer_id;

-- Top-selling products with window rank
WITH product_sales AS (
  SELECT
    p.name,
    SUM(oi.quantity * oi.unit_price) AS revenue
  FROM products p
  JOIN order_items oi ON p.id = oi.product_id
  GROUP BY p.id, p.name
)
SELECT name, revenue,
  RANK() OVER (ORDER BY revenue DESC) AS rank
FROM product_sales;

-- Customers who have not ordered (LEFT JOIN + IS NULL)
SELECT c.name FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;

-- =============================
-- DCL: Set up permissions
-- =============================

CREATE ROLE store_readonly WITH LOGIN PASSWORD 'secret';
GRANT CONNECT ON DATABASE store TO store_readonly;
GRANT USAGE ON SCHEMA public TO store_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO store_readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO store_readonly;
```

## Master Grammar Rules (Consolidated)

1. DDL builds the container, DML fills it, DQL reads it, TCL wraps operations, DCL guards it.
2. SQL execution order: FROM, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT.
3. NULL is not equal to anything — not even itself. Use IS NULL.
4. UPDATE and DELETE without WHERE affect every row. Write WHERE first.
5. Every non-aggregated SELECT column must be in GROUP BY.
6. LEFT JOIN conditions on the right table go in ON, not WHERE.
7. Window functions cannot appear in WHERE — wrap in a CTE.
8. Foreign key data types must match the referenced column exactly.
9. DEFERRABLE constraints are checked at COMMIT, not after each statement.
10. Indexes speed reads but slow writes. Monitory index usage.
11. TRUNCATE is fast but skips triggers. DELETE is slow but fires triggers.
12. DDL can be rolled back in PostgreSQL. Each engine is different.

## Dangerous Commands

| Command | Risk | Precaution |
|---|---|---|
| DROP TABLE | Deletes table and all data forever | Use IF EXISTS, backup first |
| DROP DATABASE | Deletes entire database | Triple-check name, never in production without backup |
| TRUNCATE | Empties table instantly, no triggers | Verify table name, use in transaction |
| UPDATE without WHERE | Changes every row | Always write WHERE first, verify with SELECT |
| DELETE without WHERE | Removes every row | Always write WHERE first, verify with SELECT |
| ALTER TABLE DROP COLUMN | Destroys column data permanently | Backup, check for dependencies |
| DROP SCHEMA CASCADE | Deletes schema and all objects inside | Check what depends on it |
| REVOKE ALL | Removes all permissions from a user | Grant back minimum needed immediately |

## Quick Lookup Index

| Keyword | Chapter |
|---|---|
| ADD CONSTRAINT | 1 (DDL), 9 (Constraints) |
| AGE() | 3 (DQL) |
| ALTER DEFAULT PRIVILEGES | 5 (DCL) |
| ALTER ROLE | 5 (DCL) |
| ALTER TABLE | 1 (DDL), 9 (Constraints) |
| AND | 3 (DQL) |
| ANY | 3 (DQL) |
| ARRAY_AGG | 3 (DQL) |
| AS | 3 (DQL) |
| AVG | 3 (DQL) |
| BEGIN | 4 (TCL) |
| BETWEEN | 3 (DQL) |
| BIGINT | 1 (DDL) |
| BIGSERIAL | 1 (DDL) |
| BOOLEAN | 1 (DDL) |
| BRIN | 8 (Indexes) |
| B-TREE | 8 (Indexes) |
| CALL | 6 (Procedures) |
| CASCADE (ON DELETE) | 9 (Constraints) |
| CASE WHEN | 3 (DQL) |
| CAST | 3 (DQL) |
| CHAR | 1 (DDL) |
| CHECK | 1 (DDL), 9 (Constraints) |
| COALESCE | 3 (DQL) |
| COMMIT | 4 (TCL) |
| CONCAT / ||  | 3 (DQL) |
| COPY | 2 (DML) |
| COUNT | 3 (DQL) |
| CREATE DATABASE | 1 (DDL) |
| CREATE FUNCTION | 6 (Procedures) |
| CREATE INDEX | 1 (DDL), 8 (Indexes) |
| CREATE PROCEDURE | 6 (Procedures) |
| CREATE ROLE | 5 (DCL) |
| CREATE SCHEMA | 1 (DDL) |
| CREATE SEQUENCE | 1 (DDL) |
| CREATE TABLE | 1 (DDL) |
| CREATE TRIGGER | 7 (Triggers) |
| CREATE USER | 5 (DCL) |
| CREATE VIEW | 1 (DDL) |
| CROSS JOIN | 3 (DQL) |
| CUBE | 3 (DQL) |
| CURRENT_DATE | 3 (DQL) |
| DATE | 1 (DDL) |
| DATE_TRUNC | 3 (DQL) |
| DECIMAL | 1 (DDL) |
| DEFAULT | 1 (DDL) |
| DEFERRABLE | 9 (Constraints) |
| DELETE | 2 (DML) |
| DENSE_RANK | 3 (DQL) |
| DISTINCT | 3 (DQL) |
| DROP COLUMN | 1 (DDL) |
| DROP CONSTRAINT | 1 (DDL), 9 (Constraints) |
| DROP DATABASE | 1 (DDL) |
| DROP FUNCTION | 6 (Procedures) |
| DROP INDEX | 1 (DDL), 8 (Indexes) |
| DROP ROLE | 5 (DCL) |
| DROP TABLE | 1 (DDL) |
| DROP TRIGGER | 7 (Triggers) |
| DROP VIEW | 1 (DDL) |
| EXCEPT | 3 (DQL) |
| EXCLUDE | 9 (Constraints) |
| EXISTS | 3 (DQL) |
| EXPLAIN | 3 (DQL), 8 (Indexes) |
| EXPLAIN ANALYZE | 3 (DQL), 8 (Indexes) |
| EXTRACT | 3 (DQL) |
| FETCH FIRST | 3 (DQL) |
| FILTER | 3 (DQL) |
| FIRST_VALUE | 3 (DQL) |
| FLOAT | 1 (DDL) |
| FOR UPDATE | 4 (TCL) |
| FOREIGN KEY | 1 (DDL), 9 (Constraints) |
| FROM | 3 (DQL) |
| FULL OUTER JOIN | 3 (DQL) |
| GENERATE_SERIES | 3 (DQL) |
| GENERATED COLUMN | 1 (DDL) |
| GIN | 8 (Indexes) |
| GIST | 8 (Indexes) |
| GRANT | 5 (DCL) |
| GREATEST | 3 (DQL) |
| GROUP BY | 3 (DQL) |
| GROUPING SETS | 3 (DQL) |
| HAVING | 3 (DQL) |
| IF EXISTS / IF NOT EXISTS | 1 (DDL) |
| ILIKE | 3 (DQL) |
| IMMUTABLE | 6 (Procedures) |
| IN | 3 (DQL) |
| INHERIT | 5 (DCL) |
| INNER JOIN | 3 (DQL) |
| INSERT | 2 (DML) |
| INSTEAD OF | 7 (Triggers) |
| INT / INTEGER | 1 (DDL) |
| INTERSECT | 3 (DQL) |
| INTERVAL | 3 (DQL) |
| IS NULL | 3 (DQL) |
| JOIN | 3 (DQL) |
| JSON / JSONB | 1 (DDL) |
| LAG | 3 (DQL) |
| LATERAL | 3 (DQL) |
| LAST_VALUE | 3 (DQL) |
| LEAD | 3 (DQL) |
| LEAST | 3 (DQL) |
| LEFT JOIN | 3 (DQL) |
| LENGTH | 3 (DQL) |
| LIKE | 3 (DQL) |
| LIMIT | 3 (DQL) |
| LOWER | 3 (DQL) |
| MATERIALIZED VIEW | 1 (DDL) |
| MAX | 3 (DQL) |
| MERGE | 2 (DML) |
| MIN | 3 (DQL) |
| NOT IN | 3 (DQL) |
| NOT NULL | 1 (DDL), 9 (Constraints) |
| NOW() | 3 (DQL) |
| NTILE | 3 (DQL) |
| NULLIF | 3 (DQL) |
| OFFSET | 3 (DQL) |
| ON CONFLICT | 2 (DML) |
| ON DELETE/UPDATE | 9 (Constraints) |
| OR | 3 (DQL) |
| ORDER BY | 3 (DQL) |
| PARTITION BY | 1 (DDL) |
| POLICY (RLS) | 5 (DCL) |
| PRIMARY KEY | 1 (DDL), 9 (Constraints) |
| RANK | 3 (DQL) |
| REFERENCES | 1 (DDL), 9 (Constraints) |
| REFRESH MATERIALIZED VIEW | 1 (DDL) |
| REINDEX | 8 (Indexes) |
| REPLACE | 3 (DQL) |
| RETURNING | 2 (DML) |
| REVOKE | 5 (DCL) |
| RIGHT JOIN | 3 (DQL) |
| ROLLBACK | 4 (TCL) |
| ROLLUP | 3 (DQL) |
| ROW_NUMBER | 3 (DQL) |
| SAVEPOINT | 4 (TCL) |
| SECURITY DEFINER | 6 (Procedures) |
| SELECT | 3 (DQL) |
| SELECT FOR UPDATE | 4 (TCL) |
| SELF JOIN | 3 (DQL) |
| SEQUENCE | 1 (DDL) |
| SERIAL | 1 (DDL) |
| SET CONSTRAINTS | 9 (Constraints) |
| SET TRANSACTION | 4 (TCL) |
| STRICT | 6 (Procedures) |
| STRING_AGG | 3 (DQL) |
| SUBSTRING | 3 (DQL) |
| SUM | 3 (DQL) |
| TABLESAMPLE | 3 (DQL) |
| TEMP TABLE | 1 (DDL) |
| TEXT | 1 (DDL) |
| TIMESTAMP / TIMESTAMPTZ | 1 (DDL) |
| TO_CHAR | 3 (DQL) |
| TRIGGER | 7 (Triggers) |
| TRIM | 3 (DQL) |
| TRUNCATE | 1 (DDL) |
| UNION / UNION ALL | 3 (DQL) |
| UNIQUE | 1 (DDL), 9 (Constraints) |
| UNLOGGED TABLE | 1 (DDL) |
| UPDATE | 2 (DML) |
| UPPER | 3 (DQL) |
| UUID | 1 (DDL) |
| VALIDATE CONSTRAINT | 9 (Constraints) |
| VARCHAR | 1 (DDL) |
| VIEW | 1 (DDL) |
| WHERE | 3 (DQL) |
| WINDOW | 3 (DQL) |
| WITH (CTE) | 3 (DQL) |
| WITH RECURSIVE | 3 (DQL) |
