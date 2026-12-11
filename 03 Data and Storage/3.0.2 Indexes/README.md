# 3.0.2 - Database Indexes

> [!NOTE]
> An **index** is an extra data structure that helps a database find rows without reading the whole table. It can make reads much faster, but it takes space and adds work to writes.

## 1. The problem: finding a user in a huge table

Imagine a login query that looks up a user by email in a table with **50 million users** and takes around **two seconds**. Without a useful index, the database may choose a **sequential scan**: read table pages one by one and check each row until it finds a match. A scan over 1,000 rows may feel instant; one over 50 million can be slow and consume a lot of disk and memory bandwidth. The two-second figure is an example, not a universal benchmark.

The exact time is not fixed. It depends on row size, storage, memory, caching, concurrent work, and the query plan. The important point is that a full scan's work grows with the amount of table data it must inspect.

> [!WARNING]
> A sequential scan is not always bad. For a small table, or a query that needs a large share of rows, scanning the table can be cheaper than looking up many rows one at a time. The query plan tells you what the database chose and why.

## 2. The phone-book analogy

Imagine finding a name in a phone book sorted by last name. You do not read every page. You open near the middle, decide which half could contain the name, and repeat. With 50 million sorted entries, binary search takes about **26 comparisons** because `log2(50,000,000)` is roughly 26.

A database index is similar: it keeps indexed values in an organized structure and links them to table rows. For a PostgreSQL **B-tree** index, each page contains many keys and links to the next level. The tree stays balanced, so a lookup typically follows a small number of page levels rather than inspecting every row.

```mermaid
flowchart LR
    Q[Find email] --> R[Root page]
    R --> B[Branch page]
    B --> L[Leaf entry: email + row location]
    L --> H[Table row: user details]
```

The index is usually separate from the table; it is not the full row copied into a sorted list. A normal index lookup first finds a row location, then may fetch the row from the table. PostgreSQL's documentation describes B-tree and other index types in its [index overview](https://www.postgresql.org/docs/current/indexes.html).

## 3. Create an index for the lookup

For a login query such as:

```sql
SELECT id, name
FROM users
WHERE email = 'alice@example.com';
```

You could create a B-tree index like this:

```sql
CREATE INDEX users_email_idx ON users (email);
```

The database can search the ordered email keys and use the matching index entry to locate Alice's row. A primary key or unique constraint typically creates a supporting unique index automatically. Do not create a duplicate index without checking what the database already made.

### Why B-trees are shallow

An index page can hold many keys and child-page references. Each level therefore points to many more entries than the level above it. A balanced B-tree can cover a very large number of rows in only a few levels. The upper pages are visited frequently and are often served from memory.

This explains why lookup work grows much more slowly than a full scan as the table grows. It does **not** guarantee the same latency at one million and one billion rows: more levels, disk reads, row fetches, and workload can still matter. A result such as “2 ms” is an example, not a promise.

## 4. Indexes speed reads and add write cost

When a row is inserted, the database must add it to the table and maintain each relevant index. Updating an indexed value can require index changes too. Indexes also use disk, memory, and background maintenance. Six indexes do not necessarily mean exactly seven physical disk writes, but every extra index adds work.

| More indexes can help with... | More indexes cost... |
|---|---|
| Filtering and finding rows | Extra work on inserts and relevant updates |
| Joining tables by keys | Disk space and memory for index pages |
| Sorting or satisfying some ordering | Maintenance, backups, and sometimes slower bulk loads |

> [!TIP]
> Index columns used by real, frequent queries. Start with slow-query evidence and query plans rather than indexing every column “just in case.”

## 5. Composite indexes: column order matters

An index can contain multiple columns. For example:

```sql
CREATE INDEX users_country_city_idx ON users (country, city);
```

This index is ordered by `country` first and then by `city` within each country, like a phone book sorted by last name and then first name.

| Query filter | How well `(country, city)` fits |
|---|---|
| `WHERE country = 'US'` | Good leading-column match |
| `WHERE country = 'US' AND city = 'Boston'` | Good match on both columns |
| `WHERE city = 'Boston'` | Usually cannot efficiently seek to one city because country is the leading column |

The rule of thumb is to put commonly constrained columns at the left of the index, in an order that matches important query patterns. Some database versions may use skip-scan-like plans for a non-leading column in special cases, but do not assume that an index on `(country, city)` replaces one on `city` alone. Check the plan. See PostgreSQL's [multicolumn index guidance](https://www.postgresql.org/docs/current/indexes-multicolumn.html).

## 6. Query shapes a plain index may not support

### Leading wildcards

An index on `email` is ordered from the start of the email string. A query like this asks for a suffix match:

```sql
SELECT id FROM users WHERE email LIKE '%@gmail.com';
```

Because the pattern begins with `%`, a normal B-tree cannot usually seek to the matching range by its starting characters. Depending on the database and workload, alternatives include storing and indexing a normalized `email_domain`, using a reverse-string index, or using a specialized text index.

### Functions on a column

This query transforms every email to lowercase:

```sql
SELECT id FROM users WHERE lower(email) = 'alice@example.com';
```

A plain index on `email` is ordered by the original values, not by `lower(email)`. In PostgreSQL, an **expression index** can index the transformed value:

```sql
CREATE INDEX users_lower_email_idx ON users (lower(email));
```

The query expression needs to match the indexed expression in a way the planner recognizes. PostgreSQL documents [indexes on expressions](https://www.postgresql.org/docs/current/indexes-expressional.html).

## 7. Selectivity: why the planner may ignore an index

Suppose 40% of users have `country = 'US'`. An index can identify those users, but the database may then have to jump around the table to fetch millions of rows. Reading the table sequentially can be cheaper. The planner compares estimated costs and may correctly choose a sequential scan.

An index is **selective** when a condition narrows the result to a relatively small part of the table. There is no universal percentage at which an index stops being useful; row width, cached pages, table layout, and what the query returns all affect the decision.

### Partial indexes for a small, common subset

If an application frequently asks for pending orders, a partial index can include only those rows:

```sql
CREATE INDEX orders_pending_user_idx
ON orders (user_id)
WHERE status = 'pending';
```

This index is smaller than one covering every order. The query must include a condition the planner can match to the partial-index predicate. PostgreSQL's [partial index documentation](https://www.postgresql.org/docs/current/indexes-partial.html) explains the rules.

## 8. Ask the database: `EXPLAIN`

Use `EXPLAIN` to see the plan PostgreSQL estimates for a query:

```sql
EXPLAIN
SELECT id, name
FROM users
WHERE email = 'alice@example.com';
```

Look for plan nodes such as `Seq Scan`, `Index Scan`, `Bitmap Index Scan`, or `Index Only Scan`. A sequential scan on a large table for a selective lookup is worth investigating, but it is not automatically a bug. The planner may be using out-of-date statistics or may have good reason to scan.

`EXPLAIN ANALYZE` runs the statement and reports actual row counts and timings as well as estimates:

```sql
EXPLAIN ANALYZE
SELECT id, name
FROM users
WHERE email = 'alice@example.com';
```

Compare estimated rows with actual rows. Large differences can point to stale statistics or skewed data. **Caution:** `EXPLAIN ANALYZE` executes the statement. For `UPDATE`, `DELETE`, or other writes, its side effects happen; use a safe environment or a transaction you roll back. It also adds measurement overhead and does not include normal client network transfer. [PostgreSQL `EXPLAIN` guide](https://www.postgresql.org/docs/current/using-explain.html)

Slow-query logs and query statistics are useful places to find which statements are actually costing time. Tune measured hot queries, not imaginary ones.

## 9. Covering indexes: answer from the index when possible

The login query above needs only `email`, `id`, and `name`. PostgreSQL can store `id` and `name` as non-key payload columns in the index:

```sql
CREATE INDEX users_email_cover_idx
ON users (email) INCLUDE (id, name);
```

If the query needs only columns available in the index, PostgreSQL may choose an **index-only scan**, avoiding a table-row fetch when visibility information allows it. This can help a hot read query, but included columns make the index larger and add write cost. Use it selectively; it is not automatically faster. See [index-only scans and covering indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html).

## A practical index workflow

1. Find a slow query from logs or query statistics.
2. Read the `EXPLAIN` plan and check estimated versus actual rows where safe.
3. Identify the filter, join, and ordering pattern.
4. Add the smallest index that supports that workload.
5. Measure read improvement and write/storage cost.
6. Remove indexes that provide no useful benefit, following your database's safe operational process.

## Quick recap

- A full scan checks table rows; an index narrows where the database looks.
- B-tree indexes support many equality, range, and ordering patterns, but other index types serve other workloads.
- Every index consumes storage and adds maintenance work to writes.
- Composite indexes are ordered from the leftmost column; design them around actual queries.
- Leading wildcards, transformed columns, and low-selectivity filters can make a normal index less useful.
- Partial and covering indexes can help specific measured queries.
- Use `EXPLAIN` to inspect plans and `EXPLAIN ANALYZE` carefully to compare estimates with real execution.
