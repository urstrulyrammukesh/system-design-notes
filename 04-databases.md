# 4. Databases: replication and sharding

Before scaling a database, check the basics: is there an **index** on the columns in your `WHERE` and `JOIN`? A missing index turns a 1 ms lookup into a full table scan. `EXPLAIN` tells you. Most "the database is slow" problems end here.

## SQL or NoSQL

| | Relational (PostgreSQL, MySQL) | NoSQL (MongoDB, DynamoDB, Cassandra) |
|---|---|---|
| data | tables, fixed schema, joins | documents / key-value / wide rows |
| transactions | strong, multi-row (ACID) | usually per item; some offer more |
| scaling writes | harder (sharding is manual) | built in, often automatic |
| pick it when | data is related and must be correct (bookings, payments) | huge scale, simple access patterns, flexible shape |

Default to PostgreSQL unless you have a concrete reason not to.

## Replication: copies of the same data

```text
writes ──▶ primary ──(replication log)──▶ replica 1 ◀── reads
                                     └──▶ replica 2 ◀── reads
```

- **Why:** more read capacity, and a standby if the primary dies.
- **Asynchronous** replication is fast, but replicas lag behind by milliseconds to seconds. If the primary crashes, the last writes may be lost.
- **Synchronous** replication waits for a replica to confirm each write. Nothing is lost, but writes get slower.
- **Read-your-own-writes problem:** a user updates their profile, the next page reads from a replica that hasn't caught up, and their change seems to vanish. Fix: read that user's own data from the primary for a few seconds after they write.

## Sharding: splitting the data

When one machine can't hold the data or absorb the writes, split rows across several databases by a **shard key**.

| Strategy | How | Watch out for |
|---|---|---|
| range | users A-M on shard 1, N-Z on shard 2 | hot spots (everyone signs up today → newest range) |
| hash | `hash(user_id) % N` | adding a shard moves almost every row; use consistent hashing |
| directory | a lookup table says where each key lives | the table itself must be fast and reliable |

Choosing the shard key is the real decision. A good key spreads load evenly and keeps the data one request needs on one shard (for chat: shard by `conversation_id`, so a conversation's messages are together).

What gets harder after sharding: joins across shards, transactions across shards, unique constraints across shards, and re-sharding later. That is why it is the last step, not the first.

## The usual order of scaling

1. Indexes and better queries.
2. A cache in front ([note 3](03-caching.md)).
3. Read replicas.
4. Bigger machine (vertical scaling goes surprisingly far).
5. Split by feature (users DB, messages DB).
6. Shard.
