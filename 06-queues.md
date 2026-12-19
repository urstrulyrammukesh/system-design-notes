# 6. Queues and async work

Some work doesn't need to finish before the user gets a response: sending an email, resizing an image, generating a PDF prescription, sending a WhatsApp reminder. Put a message on a queue, reply immediately, and let workers do the job in the background.

```text
API server ──put job──▶ queue ──▶ worker 1
   │                         └──▶ worker 2
   └── responds "202 Accepted" right away
```

## Why queues help

- **Faster responses**: the user doesn't wait for slow work.
- **Absorbing spikes**: 10,000 jobs arrive in a minute; workers drain them at their own pace instead of the system falling over.
- **Isolation**: if the email provider is down, jobs wait in the queue; the website keeps working.
- **Scaling**: add workers when the queue grows.

## Delivery guarantees

| Guarantee | Meaning | Reality |
|---|---|---|
| at-most-once | a job may be lost, never repeated | fine for metrics |
| at-least-once | never lost, may run twice | **the usual one** |
| exactly-once | runs once | very hard end to end; you build it from at-least-once + idempotency |

### Idempotency: making "may run twice" safe

Design every job so running it twice has the same effect as once:

- Give each job an ID and record finished IDs; skip ones already done.
- Use "set status = sent" rather than "increment count".
- For payments, pass an idempotency key to the provider so a retry never charges twice.

## Retries and dead letters

Retry failed jobs with **exponential backoff and jitter** (wait 1 s, 2 s, 4 s ... plus a random bit) so a recovering service isn't hammered by everyone at once. After N failures, move the job to a **dead-letter queue** for a human to look at, instead of retrying forever.

## Ordering

Most queues don't promise global order. If order matters for one entity (messages in one chat), route all of that entity's messages to the same partition (Kafka partition key = conversation ID). Order is then kept per conversation, which is usually all you need.

## Tools

| Tool | Style | Typical use |
|---|---|---|
| Redis lists / streams, Celery, RQ | simple job queue | background jobs in a web app |
| RabbitMQ | message broker with routing | task distribution, many consumers |
| Kafka | durable, replayable log | event streams, analytics, high throughput |
| SQS / Cloud Tasks | managed | when you don't want to run anything |

## Example: appointment reminders (how I'd design them for Clinora)

A booking writes the appointment row and puts "remind patient 1 hour before" on a delayed queue. A worker sends the push, SMS or WhatsApp message when it's due. If the SMS provider fails, the job retries with backoff; the job ID prevents a double reminder.
