# 1. Back-of-the-envelope maths

Interviewers don't want exact numbers. They want to see that you can tell whether something needs 1 server or 1,000.

## Numbers worth remembering

Rough orders of magnitude; real hardware varies.

| Operation | Time |
|---|---|
| read from CPU cache | ~1 ns |
| read from RAM | ~100 ns |
| read 1 MB sequentially from RAM | ~10 µs |
| random read from an SSD | ~100 µs |
| round trip inside one data centre | ~0.5 ms |
| read 1 MB sequentially from an SSD | ~1 ms |
| round trip India ↔ US | ~150-250 ms |

**What this means in practice:** memory is about 1,000× faster than an SSD for random reads, and a network hop costs more than most of the work done on a server. This is why caches exist and why "chatty" designs that make 20 calls per request are slow.

| Handy conversions | |
|---|---|
| 1 day | ≈ 86,400 s ≈ **10⁵ s** |
| 1 million requests/day | ≈ **12 per second** |
| 1 billion requests/day | ≈ **12,000 per second** |
| peak traffic | usually **2-3× the average** |

## The method

1. **Users → requests per second.** Daily active users × actions per user ÷ 10⁵.
2. **Read/write ratio.** Most consumer apps read far more than they write (10:1 to 100:1). That decides whether you scale with caches and replicas or with sharding.
3. **Storage.** Writes per day × size of one record × days to keep it.
4. **Bandwidth.** Requests per second × response size.

## Worked example: a URL shortener

- 100M new short links a month, read 100× more than written.
- Writes: 100M ÷ (30 × 10⁵) ≈ **35 per second**. Reads: ≈ **3,500 per second**, peaks around 10,000.
- One record (short code, long URL, owner, date) ≈ 500 bytes. 5 years: 100M × 12 × 5 × 500 B = **3 TB**.
- Conclusion: writes are easy for one database; reads need a cache in front; 3 TB is fine for one big database, but sharding becomes reasonable if the numbers grow 10×.

The full design is in [case-studies/url-shortener.md](case-studies/url-shortener.md).

## Interview tips

- Say your assumptions out loud ("I'll assume 10M daily users"), and round aggressively.
- Write the conclusion, not just the number: "3,500 reads per second means one cache node handles it easily."
