# 2. Load balancing

One server has a ceiling. A load balancer sits in front of many identical servers, spreads requests over them, and stops sending traffic to any that fail.

```text
clients ──▶ load balancer ──▶ app server 1
                         ├──▶ app server 2
                         └──▶ app server 3
```

## Layer 4 or layer 7

| | Layer 4 (TCP/UDP) | Layer 7 (HTTP) |
|---|---|---|
| sees | IPs and ports | URLs, headers, cookies |
| can route by | connection | path (`/api` vs `/static`), host, user |
| speed | faster, simpler | slower, much more flexible |
| examples | AWS NLB, HAProxy in TCP mode | Nginx, AWS ALB, Envoy |

## Choosing a server

- **Round robin**: next server in turn. Fine when requests cost about the same.
- **Least connections**: the server doing the least right now. Better when some requests are slow (video calls, uploads).
- **Weighted**: bigger machines get more traffic.
- **Consistent hashing**: the same key (user ID, room ID) always goes to the same server, and adding a server moves only about 1/N of the keys. Used when servers keep state, such as a chat server holding a room's WebSocket connections.

## Health checks

The balancer calls something like `GET /health` every few seconds. After a few failures the server is taken out; after a few successes it comes back. A good health check tests what the server actually needs (can it reach the database?), but must be cheap, or the checks become the load.

## Stateless servers

Load balancing is easy only if any server can handle any request. So keep sessions out of the server's memory: put them in Redis or a signed cookie/JWT. "Sticky sessions" (pinning a user to one server) work, but a server crash then logs those users out and uneven users make uneven load.

## The balancer as a single point of failure

Run two balancers, active and standby, sharing a floating IP, or use DNS to spread over several. Managed balancers (AWS, GCP, Render, Vercel) handle this for you.

## Applying it to my projects

For Clinora to scale out, the app servers must be stateless: sessions in the database or Redis, not in server memory, so any instance can serve any request and a managed platform can add instances freely. Features that hold open connections, like video-visit signalling, are where consistent hashing (one room → one server) starts to matter.
