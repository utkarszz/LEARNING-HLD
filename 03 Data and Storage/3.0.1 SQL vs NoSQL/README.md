# 3.0.1 - SQL vs NoSQL

> [!NOTE]
> The choice is not "SQL or NoSQL for the whole system." Ask what each kind of data needs: relationships and transactions, flexible records, or fast lookups for known access patterns.

## 1. Relational data: tables, keys, and joins

Many applications start with a relational database such as PostgreSQL or MySQL. Data lives in tables with defined columns and constraints. Keys connect related rows, and a **join** combines them in a query, such as returning an order with its customer's name.

Relational databases are a safe default when the data is related and correctness across multiple records matters. They have mature transaction support, constraints, and tooling. PostgreSQL also supports JSON data in `json` and `jsonb` columns, so relational does not mean every field must always be a simple column. [PostgreSQL JSON types](https://www.postgresql.org/docs/current/datatype-json.html)

### ACID transactions

Imagine transferring $50 from Anna to Ben. The debit and credit must not become separate, partial outcomes if the application crashes. A transaction groups the changes so they commit together or roll back together.

| Property | Beginner-friendly meaning |
|---|---|
| **Atomicity** | All transaction steps happen, or none do. |
| **Consistency** | A committed transaction preserves the database rules and constraints the application defines. |
| **Isolation** | Concurrent transactions are kept from seeing each other's partial work; exact guarantees depend on the isolation level. |
| **Durability** | Once committed, the result survives failures according to the database's durability guarantees. |

Mainstream relational databases support ACID transactions, which is why they are commonly used for orders, payments, and inventory. Exact behavior still depends on configuration and how the application uses transactions.

## 2. Where relational schemas can hurt

Suppose shoes have sizes, laptops have processor details, and books have authors. A single table with hundreds of mostly empty columns can become awkward. Schema changes usually need migrations; some changes on a very large table can take time or block work, depending on the database and migration strategy. Online migration techniques can reduce that impact.

Traditional relational databases often have a primary writer. Scaling writes across machines can take careful design, even though read replicas, sharding, and distributed SQL are available options. These are common operational challenges, not limits that apply to every SQL database.

## 3. NoSQL describes several data models

**NoSQL** is a broad family, not one database design. Common models include document, key-value, wide-column, and graph stores. The examples below focus on document and key-value stores.

### Document stores

A document store such as MongoDB keeps related fields together in a document. A shoe and a laptop can have different fields without adding columns to one shared table. This can work well when the application reads or writes a whole product record at once.

Flexible schema does not mean “no schema.” The application still needs to validate documents and handle versions it has already written. Embedding related data may avoid joins, but it can duplicate data and make some updates harder. MongoDB supports multi-document ACID transactions and `$lookup` joins, though its documentation recommends modeling data well and using distributed transactions when they are actually needed. [MongoDB transactions](https://www.mongodb.com/docs/manual/core/transactions/) · [`$lookup`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/)

### Key-value stores

A key-value store retrieves a value by a known key, such as `session:abc123`. This is a good fit for sessions, feature flags, counters, or other values the application can look up directly. Redis is a common key-value store. DynamoDB supports both key-value and document data models; its partition-key and access-pattern design determines how data is distributed and queried. [DynamoDB data modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling.html)

Point lookups can be fast, but latency depends on the product, network, and workload. A key-value store is not a general replacement for relational joins or ad-hoc queries.

## 4. Compare the usual trade-offs

These are common tendencies, not strict rules. Capabilities vary by database and configuration.

| Dimension | Relational SQL | NoSQL (varies by model) |
|---|---|---|
| **Data shape** | Tables with defined columns and constraints | Often flexible documents, key-value items, or other models |
| **Relationships** | Joins are a core feature | Often model around access patterns; some systems also provide join-like queries |
| **Transactions** | Multi-row and multi-table transactions are a common strength | Often strongest within one item/document; some systems support multi-record transactions |
| **Scaling writes** | A single primary is common; horizontal writes can require more design | Many systems are built to partition data, but schema and partition-key choices matter |
| **Query flexibility** | Often supports flexible queries across related data | Often optimized for a known set of query patterns |

NoSQL does **not** automatically mean “no transactions,” “no consistency,” or “infinitely scalable.” MongoDB supports multi-document transactions, and distributed SQL databases such as Spanner and CockroachDB combine SQL interfaces and transactions with horizontal distribution. Distributed transactions can add coordination, latency, and design complexity. [Spanner transactions](https://cloud.google.com/spanner/docs/transactions) · [CockroachDB overview](https://www.cockroachlabs.com/product/overview/)

> [!WARNING]
> Choosing NoSQL only because you expect scale can mean rebuilding joins, constraints, and transaction logic in application code. Choose for the data model and access patterns you actually need.

## 5. Use the right store for each workload

A system may use more than one database model. This is called **polyglot persistence**. For example, orders and payments may use a relational database; a varied catalog could use relational tables or a document store; sessions may use a key-value store. Start with the simplest store that fits, then add another when a measured need justifies the operational cost.

Search is another specialized workload. A query such as `WHERE name LIKE '%red%'` may be slow with a normal B-tree index and does not provide typo tolerance or relevance ranking. A search engine such as Elasticsearch or OpenSearch builds an **inverted index** that maps terms to matching documents. [Elasticsearch full-text search](https://www.elastic.co/guide/en/elasticsearch/reference/current/full-text-search.html)

Treat the search index as a derived copy, not the source of truth. Feed it from the main database using a change stream or change data capture (CDC). The index may lag behind the database, and it should be rebuildable from authoritative data.

Other specialist stores include graph databases for relationship traversal, time-series databases for timestamped events, and columnar systems for large analytical scans. Each adds work to run, secure, back up, monitor, and keep in sync, so introduce them for a clear workload need.

```mermaid
flowchart LR
    DB[Source-of-truth database] -->|Change stream / CDC| IDX[Search index]
    APP[Search request] --> IDX
```

## Quick recap

- SQL tables, joins, constraints, and transactions are a strong starting point for related data.
- Document stores fit flexible records often read or written as whole objects; key-value stores fit direct lookups by key.
- NoSQL capabilities differ. Transactions, joins, and consistency depend on the specific database.
- Scaling depends on the database, workload, and data model; partitioning is not free.
- Use specialized stores such as search engines as derived systems, with a clear source of truth.
- Mix database types only when each one solves a real need.
