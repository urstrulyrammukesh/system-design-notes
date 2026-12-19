# Case study: chat app (like XENO)

[XENO](https://xeno-olive.vercel.app) is my privacy-first messenger with groups, stories and end-to-end encryption. These notes describe how a chat app like it scales.

## Requirements

- 1:1 and group chats (up to ~500 members), delivered in real time.
- Message history, read receipts, online status.
- Messages sent while the receiver is offline arrive when they come back.
- End-to-end encrypted: the server must not be able to read messages.

## Real-time connection

HTTP request/response can't push to a client. Options:

| Option | How | Verdict |
|---|---|---|
| polling | ask "anything new?" every few seconds | wasteful, laggy |
| long polling | server holds the request until there's news | works, awkward |
| **WebSocket** | one persistent two-way connection | the standard for chat |

Each chat server holds many open WebSockets (tens of thousands per machine is normal). Because a user is connected to *one* server, the system needs to know where everyone is:

```text
sender ─WS─▶ chat server A ──▶ message store (write first)
                         └──▶ "where is the receiver?" (Redis: user → server)
                                    └──▶ chat server B ─WS─▶ receiver
```

Servers talk to each other through a pub/sub system (Redis pub/sub, NATS, Kafka): server A publishes to the receiver's channel; whichever server holds that user delivers it.

## Storing messages

Write the message to durable storage **before** acknowledging the sender, so a crash never loses an acknowledged message. Access is almost always "the latest messages of one conversation", so store by `(conversation_id, message_id)`. A wide-column store (Cassandra/ScyllaDB) or a PostgreSQL table partitioned by conversation both work. Shard by `conversation_id` ([note 4](../04-databases.md)) to keep a chat's history together.

## Ordering

Clocks on phones are wrong, so don't order by the sender's timestamp. The server gives each message an increasing ID per conversation (or a time-sortable ID like a Snowflake ID). Clients sort by that. The guarantee needed is **causal order inside one conversation** ([note 5](../05-consistency.md)), not a global order.

## Offline delivery

If the receiver isn't connected, the message waits in storage and a push notification (APNs/FCM) is sent. When the app reconnects it asks for everything after the last message ID it has. Because the client can also re-send if it never got an ack, each message carries a client-generated ID, and the server drops duplicates.

## Groups: fan-out

A message to a 500-person group means 500 deliveries. Fan-out on write (deliver to each member's inbox when sent) keeps reads simple and suits chat-sized groups. For huge channels (100k followers), fan-out on read (members fetch from the channel) is cheaper.

## End-to-end encryption

With E2EE the server only relays ciphertext, so it can't search, moderate or preview message contents; features must be designed client-side.

- **1:1**: the Signal-style approach (X3DH key agreement + Double Ratchet) gives every message its own key, so stealing one key doesn't expose past or future messages.
- **Groups**: sending a separately encrypted copy to every member gets expensive for big groups. **MLS** (Messaging Layer Security, RFC 9420), which XENO uses, organises members' keys in a tree so adding or removing a member costs about log(N) work instead of N.
- The server still sees metadata (who talks to whom, when, message sizes). Reducing that needs extra design, such as sealed sender.

## Presence ("online")

Each client sends a heartbeat every ~30 s; a user with no heartbeat for a minute is offline. Store it in Redis with a TTL. Presence is a good place for **eventual consistency**: being a few seconds late harms nobody, and broadcasting every change to every contact is expensive, so only send updates for chats that are open.
