# 2.0.4 - Caching

> [!NOTE]
> Caches keep reusable answers in a faster place, reducing repeated work for the database. They are especially useful for data that is read often and changes relatively rarely.

## 1. The problem: repeated reads overload the database

Imagine product pages repeatedly ask the database for the same names, prices, and photos. The database reaches **92% utilization**, queues grow, and page latency approaches half a second.

**P95 (95th percentile)** is the time within which 95% of requests finish; the slowest 5% take longer. A rising P95 can reveal queues and slow requests that an average hides.

Databases can be difficult to scale because they own important data. A useful first step is to avoid asking them for the same answer over and over.

## 2. Cache-aside: check, fetch, fill

Popular products often account for a large share of reads. In the **cache-aside** pattern, the application checks a cache first:

1. **Hit:** return the cached answer.
2. **Miss:** read the database, return the answer, and save a copy in the cache.
3. **Next read:** reuse that cached copy until it expires or is invalidated.

A memory lookup is often much faster than a database query, but actual latency depends on the cache, network, and query. The **hit rate** is the fraction of reads served by the cache; misses still go to the database.

For example, if a cache read takes 1 ms and a database read takes 100 ms, the average read is about 20.8 ms at an 80% hit rate and 5.95 ms at a 95% hit rate. That is over a 70% lower average in this simplified example. Database reads also fall from 20% of requests to 5%: a 75% reduction.

> [!TIP]
> Improve hit rate by giving the cache enough memory and keeping entries long enough to be reused. Cache the popular, reusable answers first.

## 3. Keep cached data reasonably fresh

The database is usually the source of truth. If an admin changes a price from $20 to $25, a cached copy may still say $20. A cache is a second copy of data, so freshness needs a plan.

**Invalidate on write:** after a successful database update, delete the cached entry. The next read misses and loads the current value. Also set a **time to live (TTL)** as a backstop, so an entry eventually expires even if invalidation is missed.

Deleting is often safer than writing a new value into the cache, because concurrent writes can arrive out of order. However, a read that started before an update can still refill the cache with an old value after invalidation. TTL limits how long such an entry remains; systems that require stricter freshness need additional coordination, such as versioning.

Choose TTL based on how much staleness is acceptable: a short TTL for frequently changing prices or inventory, and a longer TTL for descriptions that rarely change.

> [!IMPORTANT]
> A famous computer-science quip says there are two hard things: cache invalidation and naming things. The joke lands because keeping copies fresh really is one of caching's hardest parts.

## 4. When memory fills: evict entries

A cache does not need to hold the entire database; it needs to hold enough of the **hot set** to serve a useful share of reads. When memory is full, it evicts entries to make room:

| Policy | Evicts | Useful when |
|---|---|---|
| **Least recently used (LRU)** | The entry that has not been used for the longest time | Recently popular items are likely to be requested again |
| **Least frequently used (LFU)** | The entry with the fewest accesses over time | Long-term favorites should stay despite one-off traffic bursts |

## 5. Prevent a cache stampede

Suppose a homepage key receives 2,000 reads per second and expires. Many requests may miss at once and all query the database for the same answer. This **cache stampede** (or **thundering herd**) can overload the database.

- **Request coalescing:** let one request refill a missing key; others wait briefly for its result, or serve a still-usable stale value if the system allows it. Libraries such as `singleflight` coalesce duplicate work within a process; distributed setups need coordination across instances.
- **Refresh hot keys early:** refresh popular entries shortly before expiry.
- **Add TTL jitter:** vary expiration times so many different keys do not expire together. Jitter alone does not stop a stampede on one exceptionally hot key.

## 6. Cache misses for data that does not exist

A crawler may request many nonexistent product IDs. Each miss reaches the database, returns “not found,” and leaves nothing cached. Repeated requests for the same missing ID can be **negative-cached**: store the not-found result for a short TTL.

For many unique IDs, a **Bloom filter** can help screen requests. It is a compact bit set that answers “definitely absent” or “possibly present.” A definitely absent ID can skip the database; a possible match still needs a lookup. Bloom filters can have false positives, but not false negatives when correctly built and updated. At a 1% false-positive rate, a standard Bloom filter uses roughly **10 bits (about 1.2 bytes) per key**, excluding implementation overhead.

## 7. Caches at several layers

| Layer | Example | Tradeoff |
|---|---|---|
| Browser | Cacheable page assets | Very close to the user; updates depend on cache rules and expiry |
| Content delivery network (CDN) | Images and public content at edge locations | Reduces distance and origin load; invalidation can be harder across many edges |
| Application process | Small in-memory cache on one server | Very fast; each instance has its own copy |
| Shared cache | Redis or Memcached | Shared by app servers; adds a network hop and another dependency |
| Database memory | Buffer or page cache | Speeds database reads without an application-level cache |

The closer a cache is to the user or application, the faster a hit can be, but keeping copies fresh becomes harder. Cache only data that is safe to reuse under the chosen rules.

## Quick recap

- Cache frequently read answers to reduce database work; cache-aside checks, falls back to the database, then fills the cache.
- Hit rate affects both read latency and database load. P95 shows how long the slower 5% of requests take.
- Invalidate after writes and use TTLs; account for races if freshness must be strict.
- Use LRU or LFU eviction, coalesce hot-key refills, refresh early, and jitter expirations.
- Cache “not found” results too; Bloom filters can screen definitely absent IDs.
- Browser, CDN, process, shared, and database caches trade speed against freshness and complexity.
