# Kafka and Queen MQ

## Kafka
- Distributed **event log / streaming platform**.
- Messages are **appended to a log and kept** (retention by time/size). They are not deleted when read.
- Consumers track their own position (**offset**), so you can **replay** old data.

### Core terms
| Term | Meaning |
|---|---|
| Broker | A Kafka server. Many brokers = cluster |
| Topic | Named stream of messages |
| Partition | A topic is split into partitions. **Order is guaranteed only inside a partition** |
| Offset | Position of a message in a partition |
| Producer | Writes messages |
| Consumer | Reads messages |
| Consumer group | Consumers sharing work. Each partition is read by **one consumer per group** |
| Key | Same key -> same partition -> ordered |
| Replication | Each partition copied to other brokers (fault tolerance) |

```
Producer -> Topic [P0 | P1 | P2] -> Consumer Group A (3 consumers, 1 per partition)
                                 -> Consumer Group B (independent, reads all again)
```

### Rules to remember
- Max parallelism in a group = number of partitions.
- Different groups each get a full copy of the data.
- Delivery: at-least-once by default. Exactly-once possible with transactions + idempotent producer.
- Modern Kafka runs with **KRaft** (no ZooKeeper).

### Use when
- Very high throughput event streams
- Event sourcing, log aggregation, analytics pipelines
- Many independent consumers of the same data
- Need replay

### Downsides
- Heavy to run and operate.
- Overkill for simple background jobs.

## Queen MQ (what we use)
- **PostgreSQL-backed message queue**. Broker is built in C++ and stores messages in Postgres.
- Kafka-like ideas, simpler to run (you already have Postgres).

### Key features
- **Unlimited FIFO partitions**: strict order per partition (for example per user or per session). A slow job blocks only its own partition.
- **Consumer groups**: each group gets every message. Rewind a group to any timestamp (replay).
- **Transactions**: atomic ack + push (supports exactly-once style pipelines).
- **Dead Letter Queue (DLQ)**: failed messages go there automatically.
- **Leases**: a consumer leases a message; if it dies, the lease expires and the message is redelivered.
- **Message tracing** and a **web dashboard**.
- **Client-side buffering** for fast bulk pushes.
- Clients: JavaScript, Python, plus a plain HTTP API.

### Example (HTTP)
```bash
# push
curl -X POST http://localhost:6632/api/v1/push \
  -H "Content-Type: application/json" \
  -d '{"items":[{"queue":"demo","payload":{"hello":"world"}}]}'

# pop
curl "http://localhost:6632/api/v1/pop/queue/demo?autoAck=true"
```

### Example (JS client style)
```js
await queen.queue('tasks').push([{ data: { task: 'send-email' } }]);

await queen.queue('tasks')
  .concurrency(10)
  .batch(20)
  .consume(async (message) => {
    await handle(message.data);   // success = auto-ack, error = auto-retry
  });
```
(Check the Queen docs for the exact client version we use.)

## Kafka vs Queen MQ vs BullMQ
| | Kafka | Queen MQ | BullMQ |
|---|---|---|---|
| Storage | Own log on disk | PostgreSQL | Redis |
| Replay | Yes | Yes (per consumer group) | No |
| Ordering | Per partition | Per partition (unlimited) | Not strict |
| Consumer groups | Yes | Yes | No (competing workers) |
| Ops effort | High | Low-medium | Low |
| Best for | Huge event streams | Reliable queues + ordering on Postgres | Simple background jobs |