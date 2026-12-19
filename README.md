# System design notes

My notes on how large systems stay fast and reliable, written while preparing for interviews and while scaling my own projects ([Clinora](https://clinora-cwxu.onrender.com), [XENO](https://xeno-olive.vercel.app)). Each note explains one idea in plain words, with numbers you can use in an interview and the trade-offs that come with it.

Inspired by the reading list [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability); these are my own summaries, not a copy of it.

## Notes

| # | Note | In one line |
|---|---|---|
| 1 | [Back-of-the-envelope maths](01-estimation.md) | turn "100M users" into requests per second, storage and bandwidth |
| 2 | [Load balancing](02-load-balancing.md) | spread requests over many servers, and notice when one dies |
| 3 | [Caching](03-caching.md) | keep hot data close; the hard part is keeping it correct |
| 4 | [Databases: replication and sharding](04-databases.md) | copies for reads and safety, splits for size |
| 5 | [Consistency and CAP](05-consistency.md) | what you give up when the network breaks |
| 6 | [Queues and async work](06-queues.md) | do slow work later, absorb spikes, retry safely |
| 7 | [Rate limiting](07-rate-limiting.md) | token bucket and sliding window, with code |

## Case studies

| Design | Ideas it uses |
|---|---|
| [URL shortener](case-studies/url-shortener.md) | ID generation, base62, read-heavy caching, 301 vs 302 |
| [Chat app (like XENO)](case-studies/chat-app.md) | WebSockets, fan-out, message ordering, end-to-end encryption, offline delivery |
| [Doctor booking (like Clinora)](case-studies/doctor-booking.md) | double-booking prevention, transactions, reminders through a queue |

## How I answer a design question

1. **Requirements**: what must it do, and for how many users? Ask, don't assume.
2. **Estimates**: requests per second, storage, read/write ratio ([note 1](01-estimation.md)).
3. **API and data model**: the endpoints and the tables, before any boxes.
4. **High-level design**: client, load balancer, app servers, cache, database, queue.
5. **Deep dive**: the one or two parts that are actually hard for *this* problem.
6. **Bottlenecks and trade-offs**: what breaks first at 10x, and what I would change.

## License

Text under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), code snippets under MIT.
