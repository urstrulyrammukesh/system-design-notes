# 5. Consistency and CAP

## CAP in one paragraph

When data is copied across machines and the network between them breaks (a **partition**), each side must choose: keep answering and risk returning old or conflicting data (**availability**), or refuse some requests until the network heals so nobody sees wrong data (**consistency**). You can't have both during a partition. Networks do fail, so the real choice is C or A *when that happens*.

| Choose | Behaviour during a partition | Good for |
|---|---|---|
| CP | some requests fail or wait | bookings, payments, inventory, usernames |
| AP | everything answers; copies may disagree for a while | likes, view counts, feeds, presence ("online") |

## PACELC: the part people forget

Even with no partition there is a trade-off: **latency vs consistency**. Waiting for every copy to agree makes every request slower. Many systems are "AP and low-latency" normally, and offer stronger guarantees only for the operations that need them.

## Levels of consistency, strongest to weakest

- **Strong / linearizable**: every read sees the latest write, as if there were one copy.
- **Read-your-writes**: you always see your own changes (others may lag).
- **Monotonic reads**: once you've seen a value, you never see an older one.
- **Causal**: if B was a reply to A, everyone sees A before B. Important for chat.
- **Eventual**: if writes stop, all copies end up the same, eventually.

## Quorums

With N copies, a write waits for W of them and a read asks R of them. If **R + W > N**, every read overlaps at least one copy that has the latest write. With N = 3, W = 2, R = 2 you survive one machine failing and still read fresh data. Lower W or R for speed, at the cost of freshness.

## How to use this in an interview

Don't say "I'll use an AP database" for the whole system. Split by feature:

- Chat messages: causal order within a conversation; delivery can be eventual.
- Online status: eventual; nobody is hurt if it's 5 seconds late.
- Booking a doctor's slot: strong; two patients must never get the same slot.
