# 3.0.3 - Storage Engines

> [!NOTE]
> A **storage engine** is the part of a database that organizes data on memory and durable storage, records changes, and recovers after a crash. Its design shapes how reads and writes behave under load.

## 1. The basic trade-off: fast memory, durable storage

Memory access is extremely fast, often measured in nanoseconds, but ordinary random-access memory (RAM) loses its contents when power is lost. Persistent storage such as solid-state drives (SSDs) keeps data through restarts, but a write that must be flushed and confirmed as durable can take much longer. The exact latency depends on the device, operating system, file system, and configuration; there is no universal "fsync takes exactly this long."

Databases usually move data in **pages**: fixed-size blocks, often around **8 or 16 kibibytes (KiB)**, though the size depends on the engine and configuration. Pages hold rows, index entries, or both. Frequently used pages are kept in a memory buffer; other pages are read from storage when needed.

The storage engine has to answer this question: **How can a database respond quickly while still keeping acknowledged changes safe?**

## 2. The fast but unsafe design: memory first, disk later

The simplest design changes a page in memory, immediately replies "saved," and writes the changed page to storage later. This is fast, but the acknowledgment is misleading: a power loss can erase changes that had not yet reached persistent storage. A crash during a page write can also leave a **torn page**, where only part of the old or new page made it to storage.

> [!WARNING]
> For a durable transaction, "saved" should mean the database has met its configured durability promise. A database process crash and a sudden power or operating-system failure are different failure cases.

## 3. Write-ahead logging: record the change first

Instead of immediately rewriting a whole data page for a small row change, the database records the change in a sequential **write-ahead log (WAL)**. "Write ahead" means the log record must be made durable before the corresponding changed data page is written.

```mermaid
sequenceDiagram
    participant App as Application
    participant DB as Database
    participant WAL as WAL on durable storage
    participant Page as Data page in memory
    App->>DB: Update row and commit
    DB->>Page: Modify buffered page
    DB->>WAL: Append change and commit record
    DB->>WAL: Flush log (fsync or equivalent)
    WAL-->>App: Acknowledge commit
    DB->>Page: Write page later
```

`fsync()` is an operating-system call that asks for buffered file changes to be synchronized to storage. Whether that really survives power loss depends on the file system, device, and hardware honoring the flush request. With synchronous commit, a database normally waits for the relevant WAL to be flushed before it reports success. The changed data pages can be written later. After a crash, recovery replays WAL records after the latest checkpoint to reconstruct acknowledged changes. Some engines also use full-page images or other mechanisms to protect against torn pages.

> [!TIP]
> Think of the WAL as the durable change history and data pages as the organized working copy. The WAL makes recovery possible without flushing every changed page on each commit.

### Group commit and the durability dial

A synchronous flush can be a major part of a small transaction's latency. With **group commit**, several transactions that are ready around the same time can share one WAL flush. This can increase throughput without weakening their durability guarantees, when enough transactions arrive together.

Some databases also offer asynchronous commit settings that acknowledge a transaction before its WAL is durably flushed. This can improve throughput, but a crash may lose recently acknowledged transactions. For PostgreSQL, `synchronous_commit = off` allows that trade-off; it is different from turning off `fsync`, which has much more serious corruption risks. Choose settings according to the data-loss promise the application can accept. [PostgreSQL asynchronous commit](https://www.postgresql.org/docs/current/wal-async-commit.html)

## 4. Checkpoints: keep recovery bounded

WAL cannot grow forever, and replaying a huge log would make recovery slow. A **checkpoint** writes dirty (changed) pages to the data files and records a point in the WAL from which recovery can safely begin. WAL before that point can usually be recycled once it is no longer needed for archiving or replication.

Checkpoint writes can create substantial storage traffic. Databases spread or throttle this work where possible, but checkpoints that cannot keep up can contribute to latency spikes. Checkpoints are not necessarily "every few minutes"; timing and thresholds are configurable and workload-dependent. [PostgreSQL WAL configuration and checkpoints](https://www.postgresql.org/docs/current/wal-configuration.html)

## 5. B-tree engines: keep keys in an ordered page structure

A **B-tree** is a balanced, ordered tree. Its root page points to branch pages; branch pages point to leaf pages containing keys and row locations (or, in some designs, the row data). Each page holds many entries, so the tree can cover a large dataset in a small number of levels. Reads often use a few index-page lookups, then may fetch the matching row page.

The ordered keys make B-trees useful for equality lookups, ranges, and ordered scans. Neighboring keys are kept near each other in the index. Updates may change pages in different places, which can create random write work; WAL still protects those updates.

**Important:** databases do not all store table rows in the same B-tree layout. PostgreSQL stores table rows in a heap and keeps indexes separately; InnoDB organizes a table around its clustered primary-key index. Both use B-tree structures, but their layouts and write paths differ. [PostgreSQL index overview](https://www.postgresql.org/docs/current/indexes.html) · [InnoDB B-tree structure](https://dev.mysql.com/doc/refman/8.0/en/innodb-physical-structure.html)

## 6. Random writes and write amplification

Now imagine a stream of small updates to unrelated keys, such as sensor readings or click events. A workload targeting **200,000 writes per second** is one example of a very write-heavy system, not a general performance promise. In a page-oriented B-tree design, each update may dirty a different page. The WAL is written sequentially, but eventually the changed data pages must also be written back to their locations.

**Write amplification** compares the bytes the storage system writes with the bytes the application logically changed. A 100-byte update may contribute a WAL record and eventually a much larger page write. Databases buffer and combine changes, so it is inaccurate to assume every 100-byte update always causes a separate 8 KiB device write. The amount of amplification depends on the engine, workload, and device.

If dirty pages arrive faster than storage can flush them, checkpoints can fall behind and write latency or throughput can suffer. Random-write performance is one reason some systems use an LSM-tree design.

## 7. LSM trees: turn many writes into sorted files

A **log-structured merge tree (LSM tree)** buffers changes in memory and writes them to storage in sorted batches:

1. Append the change to a WAL or commit log when the durability policy requires it.
2. Add the key and value to an in-memory sorted structure called a **memtable**.
3. When a memtable fills, flush it as an immutable sorted file, commonly called an **SSTable** (Sorted String Table).
4. Start a fresh memtable and continue accepting writes.

An update usually writes a newer version of a key. A delete writes a **tombstone** that marks the key as deleted. Existing SSTable files are immutable; the engine does not edit them in place. This turns many random updates into sequential log appends and file writes, but it does not remove the need for WAL, replication, or a durability policy.

```mermaid
flowchart LR
    W[Write] --> WAL[WAL / commit log]
    W --> M[Sorted memtable]
    M -->|Flush when full| S[SSTable files]
    S -->|Background merge| C[Compacted SSTables]
    R[Read] --> M
    R --> S
```

LSM-based storage engines are used by systems such as Cassandra, HBase, ScyllaDB, and RocksDB. SQL interfaces can also sit above an LSM-based storage layer: TiDB uses TiKV with RocksDB, and CockroachDB uses Pebble. This shows that a query language and a storage-engine layout are separate choices. [Cassandra storage engine](https://cassandra.apache.org/doc/stable/cassandra/architecture/storage-engine.html) · [RocksDB in TiDB](https://docs.pingcap.com/tidb/stable/rocksdb-overview/) · [CockroachDB's Pebble engine](https://www.cockroachlabs.com/blog/value-separation-pebble-optimization/)

## 8. LSM reads: check recent data first

The newest value may still be in a memtable, or it may be in one of several SSTables. A read checks the in-memory data and relevant files, looking for the newest version. Without help, a key that is old or absent could require checks across many files.

Two structures reduce that work:

- **Bloom filter:** a compact, probabilistic structure that answers "definitely not in this file" or "possibly in this file." A correctly built Bloom filter does not have false negatives, but it can have false positives. A false positive means the engine checks a file that does not actually contain the key.
- **SSTable index:** maps key ranges to file blocks, helping the engine jump to the right section rather than scanning the whole file.

Together they often avoid checking most files, but a read can still touch multiple SSTables. Bloom filters do not find the value by themselves; they help rule out files. [Cassandra Bloom filters](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/bloom_filters.html)

## 9. Compaction: merge files in the background

Over time, SSTables accumulate old versions and tombstones. **Compaction** reads selected sorted files, merges them into new files, keeps the newest valid data, and reclaims obsolete versions when it is safe to do so. It reduces the number of files a read must consider and can reclaim space.

Compaction is also an ongoing cost: it reads and rewrites data, using disk bandwidth and CPU while foreground requests are running. If incoming writes consistently outrun compaction, files and obsolete data accumulate, reads may touch more files, and storage can fill. Monitor compaction backlog and disk space on LSM-based systems. [Cassandra compaction](https://cassandra.apache.org/doc/stable/cassandra/managing/operating/compaction/overview.html)

## 10. B-tree and LSM compared

| Dimension | B-tree page-oriented engine | LSM-tree engine |
|---|---|---|
| **Write path** | Update pages in place, protected by a log; pages can be scattered | Append to log and memtable, then flush sorted files sequentially |
| **Read path** | Ordered tree lookup; often predictable page traversal | Check memory and relevant SSTables; filters and indexes help |
| **Range queries** | Natural fit because keys are ordered | Supported, but may merge results across files or levels |
| **Background work** | Checkpoints flush dirty pages | Compaction merges SSTables and removes obsolete versions |
| **Write amplification** | WAL plus data and index page writes | WAL plus repeated rewrites during compaction |
| **Common fit** | General-purpose transactional workloads, point lookups, and ranges | High write rates and workloads that fit the engine's key and query model |

Transaction support is a property of the database and its architecture, not a guarantee of "B-tree" or "LSM" by itself. Both approaches can be used in systems with transactions. The better fit depends on read patterns, write patterns, range queries, durability needs, and operational costs.

## 11. Row stores and column stores: another design axis

B-tree versus LSM describes how an engine organizes and updates data. **Row-oriented versus column-oriented storage** describes how values are grouped on storage. These are related design choices, but they are not the same axis.

A row store keeps the fields of a record together, which suits applications that read or update individual users, orders, or products. An analytical query such as `SELECT SUM(price) FROM orders` across billions of rows may need only the `price` column. A column store keeps values from the same column together, so it can scan the needed column without reading every other field. Similar values often compress well too.

The "one column out of forty" example is an intuition, not an exact I/O guarantee: compression, indexes, partitions, and query plans change how much data is actually read. Column stores are commonly used for analytics and data warehouses; row stores are common for transactional application workloads. BigQuery, Snowflake, Amazon Redshift, and ClickHouse are examples of analytical systems that use columnar layouts. [BigQuery storage overview](https://cloud.google.com/bigquery/docs/storage_overview) · [Snowflake table storage](https://docs.snowflake.com/en/user-guide/tables-micro-partitions) · [Redshift columnar storage](https://docs.aws.amazon.com/redshift/latest/dg/c_columnar_storage_disk_mem_mgmnt.html) · [ClickHouse columnar storage](https://clickhouse.com/resources/engineering/what-is-columnar-storage)

This is why organizations often copy operational data into a warehouse for analytics rather than running every large report on the transactional database.

## 12. What to watch in production

| Signal | What it can tell you |
|---|---|
| WAL flush latency and volume | Whether durable commit logging is a bottleneck |
| Checkpoint duration and dirty-page backlog | Whether data-page writes are keeping up |
| Read I/O and cache hit rate | Whether hot pages fit in memory or reads are reaching storage |
| Compaction backlog and pending bytes | Whether an LSM engine is falling behind on background merges |
| Disk usage and free space | Whether logs, old versions, or compaction output are consuming capacity |

> [!IMPORTANT]
> Do not compare storage engines using a single "writes per second" number. Use a representative workload, durability settings, data size, replication level, and read/write mix.

## Quick recap

- Memory is fast but volatile; durable storage is slower and has device-dependent latency.
- WAL lets a database acknowledge a durable commit before every changed data page is flushed.
- Checkpoints bound recovery work by flushing pages and recording a recovery position.
- B-trees keep ordered pages for predictable lookups and range scans, but random writes can dirty many pages.
- LSM trees buffer writes, flush immutable sorted files, and use Bloom filters and indexes to help reads; compaction is essential background work.
- Row versus column layout is separate from B-tree versus LSM. Row stores suit transactional access; column stores suit large analytical scans.

## Further reading

- [PostgreSQL WAL introduction](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL WAL configuration and checkpoints](https://www.postgresql.org/docs/current/wal-configuration.html)
- [MySQL InnoDB B-tree page structure](https://dev.mysql.com/doc/refman/8.0/en/innodb-physical-structure.html)
- [Cassandra storage engine and LSM design](https://cassandra.apache.org/doc/stable/cassandra/architecture/storage-engine.html)
- [Cassandra compaction](https://cassandra.apache.org/doc/stable/cassandra/managing/operating/compaction/overview.html)
- [BigQuery columnar storage](https://cloud.google.com/bigquery/docs/storage_overview)
