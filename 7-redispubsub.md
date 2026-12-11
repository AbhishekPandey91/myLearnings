# Redis Pub/Sub and Encore Pub/Sub

## Pub/Sub idea
- **Publisher** sends a message to a **topic/channel**.
- **Subscribers** of that topic all receive it.
- Publisher and subscriber don't know each other (decoupled).

## Redis Pub/Sub
- Built into Redis. Very fast, very simple.
- **Fire-and-forget**: no storage, no replay, no ack.
- If a subscriber is offline when a message is published, it **misses it** (at-most-once).

### Commands
```
SUBSCRIBE news
PUBLISH news "hello"
PSUBSCRIBE user:*      # pattern subscribe
```

### Node.js (ioredis)
```js
import Redis from 'ioredis';

const sub = new Redis();   // subscriber needs its OWN connection
const pub = new Redis();

await sub.subscribe('orders');
sub.on('message', (channel, message) => {
  console.log(channel, JSON.parse(message));
});

await pub.publish('orders', JSON.stringify({ id: 1, status: 'paid' }));
```

### Typical use
- Broadcast across multiple server instances (for example: push to SSE/WebSocket clients connected to different servers).
- Cache invalidation messages.
- Live notifications, presence, typing indicators.

### Not for
- Anything you can't afford to lose. Use a queue (BullMQ, Queen MQ), Redis Streams, or Kafka.

### Redis Pub/Sub vs Redis Streams
| | Pub/Sub | Streams |
|---|---|---|
| Stored | No | Yes |
| Replay | No | Yes |
| Consumer groups + ack | No | Yes |

## Encore Pub/Sub
- Built into **Encore**. You declare topics and subscriptions **in code**; Encore creates the infra.
- Local dev: runs in-memory. Cloud: uses managed services (for example GCP Pub/Sub, AWS SNS + SQS).
- **Persistent**, with retries and acks (unlike Redis Pub/Sub).

### Define topic, publish, subscribe (TypeScript)
```ts
import { Topic, Subscription } from "encore.dev/pubsub";

export interface SignupEvent { userID: string }

export const Signups = new Topic<SignupEvent>("signups", {
  deliveryGuarantee: "at-least-once",
});

// publish
await Signups.publish({ userID: "123" });

// subscribe
new Subscription(Signups, "send-welcome-email", {
  handler: async (event) => {
    await sendWelcomeEmail(event.userID);   // throw = retry
  },
});
```

### Key points
- Each **subscription** gets its own copy of every message (fan-out).
- Handler throws an error -> message is **retried**, then goes to a dead-letter queue.
- Delivery: `at-least-once` (default) or `exactly-once` (needs support from the cloud provider, with limits). Make handlers **idempotent**.
- Optional message **ordering** by attribute (ordered per key).
- Retry policy and ack deadline are configurable per subscription.

## Redis Pub/Sub vs Encore Pub/Sub
| | Redis Pub/Sub | Encore Pub/Sub |
|---|---|---|
| Durability | None | Yes (managed broker) |
| Offline subscriber | Misses messages | Gets them later |
| Retries / DLQ | No | Yes |
| Setup | Run Redis | Declared in code |
| Best for | Fast realtime broadcast | Reliable service-to-service events |

## Quick pick
- Realtime fan-out, losing a message is OK -> **Redis Pub/Sub**
- Reliable events between services -> **Encore Pub/Sub** (or Kafka / Queen MQ)
- Background jobs -> **BullMQ** / **Queen MQ**