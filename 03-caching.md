# 3. Caching

A cache keeps a copy of data somewhere faster than where it really lives. Reading from Redis in RAM takes well under a millisecond; a database query that touches disk can take 10-100 ms. If 90% of reads hit the cache, the database sees a tenth of the traffic.

## Where caches live

| Layer | Example | Good for |
|---|---|---|
| browser | `Cache-Control: max-age=3600` | images, CSS, JS |
| CDN | Cloudflare, CloudFront | static files and public pages, close to the user |
| application | Redis, Memcached | query results, sessions, computed values |
| database | buffer pool | hot rows and indexes, automatic |

## Patterns

**Cache-aside** (the common one): the app checks the cache; on a miss it reads the database and fills the cache.

```python
def get_user(user_id):
    user = cache.get(f"user:{user_id}")
    if user is None:
        user = db.query("SELECT * FROM users WHERE id = %s", user_id)
        cache.set(f"user:{user_id}", user, ttl=300)
    return user
```

**Write-through**: every write goes to the cache and the database together. Reads are always warm, writes are slower.

**Write-behind**: write to the cache, flush to the database later. Very fast, but data is lost if the cache dies first. Rarely worth the risk.

## The hard part: stale data

When the data changes, the cached copy is wrong until it is fixed. Options:

- **TTL**: every entry expires after N seconds. Simple; the data may be up to N seconds old.
- **Delete on write**: after updating the database, delete the cache key so the next read refills it. Delete rather than overwrite: two concurrent writers that overwrite can leave the older value in the cache.
- **Versioned keys**: put a version in the key (`user:42:v7`), so old entries are simply never read again.

## Failure modes to mention in interviews

- **Thundering herd / cache stampede**: a popular key expires and thousands of requests hit the database at once. Fix: let one request rebuild the value (a lock) while the others wait or get the old value; add random jitter to TTLs.
- **Cache penetration**: requests for keys that don't exist (often an attack) always miss. Fix: cache the "not found" result briefly, or use a Bloom filter.
- **Cold start**: a new or restarted cache is empty and the database takes the full load. Warm it up first, or bring traffic in gradually.

## Eviction

When memory is full, something must go. **LRU** (least recently used) is the usual default; **LFU** (least frequently used) is better when some items are popular for a long time.

## What not to cache

Data that must be exactly right at every moment (an account balance during a payment, whether a time slot is still free while booking) should be read from the database, inside a transaction. See the [doctor booking case study](case-studies/doctor-booking.md).
