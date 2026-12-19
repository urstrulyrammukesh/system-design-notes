# Case study: URL shortener

## Requirements

- Turn a long URL into a short one (`sho.rt/aZ3k9Q`); visiting it redirects to the long URL.
- Optional custom alias and expiry date; basic click counts.
- 100M new links a month, read 100× more than written. Redirects must be fast (< 50 ms) and always up.

## Estimates (from [note 1](../01-estimation.md))

~35 writes/s, ~3,500 reads/s (peaks ~10k), ~3 TB over 5 years.

## API

```text
POST /api/links   {"url": "...", "alias": "optional", "expires": "optional"}  →  {"short": "aZ3k9Q"}
GET  /{code}      →  301/302 redirect to the long URL
```

## Data model

```sql
CREATE TABLE links (
  code        VARCHAR(10) PRIMARY KEY,
  long_url    TEXT NOT NULL,
  owner_id    BIGINT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at  TIMESTAMPTZ
);
```

## Making the short code

7 characters of base62 (`0-9a-zA-Z`) give 62⁷ ≈ 3.5 trillion codes, far more than needed.

| Approach | How | Trade-off |
|---|---|---|
| hash the URL | first 7 chars of base62(SHA-256(url)) | same URL → same code (nice); collisions must be checked and retried |
| counter + base62 | a global counter 1, 2, 3 ... encoded in base62 | no collisions; codes are guessable and one counter is a bottleneck |
| pre-generated ranges | each app server reserves a block of 1,000 IDs at a time | no collisions, no per-request coordination; **my pick** |
| random | 7 random base62 chars, insert, retry on conflict | simple, unguessable; one extra check per write |

Base62 encoding:

```python
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"


def base62(n: int) -> str:
    s = ""
    while n:
        n, r = divmod(n, 62)
        s = ALPHABET[r] + s
    return s or "0"
```

If guessable codes are a privacy problem (private document links), shuffle the ID with a reversible permutation before encoding, or use the random approach.

## Read path

```text
browser ─▶ CDN/edge ─▶ load balancer ─▶ app ─▶ Redis (code → URL) ─▶ PostgreSQL on miss
```

A few links get most clicks, so a cache of the hot ones absorbs nearly all reads. Even a single Redis node handles 3,500 reads/s easily.

## 301 or 302?

- **301 (permanent)**: browsers cache it and go straight to the target next time. Less load, but you stop seeing those clicks.
- **302 (temporary)**: every click comes through you. Needed for click counts, expiry and editing the target.

Count clicks asynchronously: push an event to a queue ([note 6](../06-queues.md)) instead of updating a counter row on every redirect.

## Abuse

Short links hide where they lead, so they attract phishing. Check new URLs against a malware/phishing list, rate-limit creation per user and IP ([note 7](../07-rate-limiting.md)), and give a way to report and disable a link.
