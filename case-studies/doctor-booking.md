# Case study: doctor booking (like Clinora)

[Clinora](https://clinora-cwxu.onrender.com) is my health platform: patients book real doctors, pay online, have video visits and get printable prescriptions. The interesting design problem is booking; this note is how I would design it.

## Requirements

- Doctors publish time slots; patients see free slots and book one, paying online.
- **Never** give the same slot to two patients.
- Reminders before the appointment; a prescription after it.
- Health records are sensitive: encrypted, access-controlled, audited.

## Data model

```sql
CREATE TABLE slots (
  id          BIGSERIAL PRIMARY KEY,
  doctor_id   BIGINT NOT NULL,
  starts_at   TIMESTAMPTZ NOT NULL,
  status      TEXT NOT NULL DEFAULT 'free',   -- free | held | booked
  held_until  TIMESTAMPTZ,
  patient_id  BIGINT,
  UNIQUE (doctor_id, starts_at)
);
```

## The core problem: double booking

Two patients click the same slot at the same moment. If the code does "read status, see it's free, then update", both reads see "free" and both book. This is a **race condition**, and a cache can't fix it ([note 3](../03-caching.md)); the database has to.

**Option 1: conditional update** (my choice). Make the check and the change one atomic statement:

```sql
UPDATE slots
SET status = 'held', patient_id = $1, held_until = now() + interval '10 minutes'
WHERE id = $2
  AND (status = 'free' OR (status = 'held' AND held_until < now()))
RETURNING id;
```

If it returns a row, this patient holds the slot; if it returns nothing, someone else got it first. No locks held across network calls, and it's correct under any concurrency.

**Option 2: row lock.** `SELECT ... FOR UPDATE` inside a transaction, then update. Also correct; just don't hold the lock while calling the payment provider.

**Option 3: unique constraint.** A separate `bookings` table with `UNIQUE (slot_id)`; the second insert fails. Simple, and a good safety net alongside option 1.

## Payment without losing the slot or the money

1. Hold the slot for 10 minutes (the update above).
2. Create a payment with the provider, passing an **idempotency key** (the hold's ID), so a retry never charges twice.
3. The provider calls a webhook when payment succeeds. The webhook sets `status = 'booked'` only if the hold is still ours. Webhooks can arrive twice or late, so the handler must be idempotent ([note 6](../06-queues.md)).
4. If payment never completes, the hold expires and the slot is free again automatically (`held_until < now()` in the query).

Edge case: payment succeeds after the hold expired and someone else booked. Detect it in the webhook and refund automatically; don't silently double-book.

## Consistency choices per feature

| Feature | Need | Approach |
|---|---|---|
| booking a slot | strong | conditional update on the primary database |
| list of free slots | can be seconds old | cache for a few seconds; the booking step re-checks |
| reminders | at-least-once, not twice | delayed queue + job IDs |
| prescriptions, records | durable, private | encrypted at rest, every access logged |

## Security notes

Health data needs more than a login: two-factor authentication for doctors, role-based access (a doctor sees only their own patients), encryption of records, an audit log of who opened what, and rate limits on login and OTP endpoints ([note 7](../07-rate-limiting.md)).
