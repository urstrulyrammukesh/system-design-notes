# 7. Rate limiting

A rate limiter caps how many requests a client may make in a period: 5 login attempts a minute, 100 API calls a second. It protects against brute-force logins, scrapers, runaway scripts and bills from paid APIs. Over the limit, the server answers **429 Too Many Requests** with a `Retry-After` header.

## What to limit by

User ID when logged in; API key for developers; IP address otherwise (careful: a whole office or mobile network can share one IP). For logins, limit by account *and* by IP, so an attacker can't spread one password guess across many accounts from one IP or many IPs against one account.

## Algorithms

### Fixed window

Count requests per calendar minute. Simple, but allows bursts at the edges: 100 requests at 12:00:59 and 100 more at 12:01:00 means 200 in two seconds.

### Sliding window

Count requests in the last 60 seconds, measured from now. A cheap approximation weights the previous window by how much of it still overlaps:

```text
estimate = current_count + previous_count × (1 − elapsed_fraction_of_current_window)
```

### Token bucket (the most common)

A bucket holds up to `capacity` tokens and refills at `rate` tokens per second. Each request takes one token; with none left, the request is refused. It allows short bursts up to the capacity while holding the long-run average to the rate.

```python
import time


class TokenBucket:
    def __init__(self, rate: float, capacity: int):
        self.rate, self.capacity = rate, capacity
        self.tokens = capacity
        self.updated = time.monotonic()

    def allow(self) -> bool:
        now = time.monotonic()
        self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
        self.updated = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False


login_limit = TokenBucket(rate=5 / 60, capacity=5)   # 5 tries, then one every 12 s
```

## With many servers

Each server keeping its own counts lets a client get N× the limit by spreading requests. Keep the counters in Redis, and update them atomically (a Lua script or `INCR` with `EXPIRE`) so two servers can't both read "4" and both allow request 5.

## Where to put it

At the edge (API gateway, Cloudflare, Nginx `limit_req`) to stop junk before it costs anything, plus inside the app for rules that need business knowledge ("3 OTP messages per phone number per hour").
