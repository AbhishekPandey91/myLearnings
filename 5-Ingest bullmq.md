# INGEST (Workers, Offloading) and BullMQ

## Ingest pattern
Accept the request fast, do the heavy work later in the background.

```
Client -> API (validate, save, enqueue) -> returns 202 Accepted
                         |
                       Queue
                         |
                  Workers (process)
                         |
               DB / external APIs / results
```

### Why
- API stays fast (no waiting on slow work).
- Spikes get absorbed by the queue.
- Failures are retried automatically.
- Scale workers separately from the API.

### What to offload
- Emails, notifications
- File/image/video processing
- Webhooks, third-party API calls
- AI/LLM calls, report generation
- Bulk imports

### Rules for good workers
- **Idempotent**: running the same job twice must not break anything (use job IDs / unique keys).
- **Retries with backoff**, then move to a dead-letter / failed set.
- **Concurrency limit** so you don't overload DB or APIs.
- **Graceful shutdown**: finish the current job before exiting.
- Return `202` + a job ID so the client can poll status (or push via SSE/WebSocket).

## BullMQ
- Job queue library for **Node.js**, built on **Redis**.
- Parts: `Queue` (add jobs), `Worker` (process jobs), `QueueEvents` (listen to events).

### Install
```bash
npm i bullmq
```

### Producer (API)
```ts
import { Queue } from 'bullmq';

const connection = { host: 'localhost', port: 6379 };
export const ingestQueue = new Queue('ingest', { connection });

app.post('/upload', async (req, res) => {
  const job = await ingestQueue.add(
    'process-file',
    { fileId: req.body.fileId },
    {
      attempts: 3,
      backoff: { type: 'exponential', delay: 1000 },
      removeOnComplete: true,
      removeOnFail: 1000,       // keep last 1000 failed
      jobId: `file-${req.body.fileId}`, // dedupe
    }
  );
  res.status(202).json({ jobId: job.id });
});
```

### Worker (separate process)
```ts
import { Worker } from 'bullmq';

const worker = new Worker(
  'ingest',
  async (job) => {
    await processFile(job.data.fileId);
    return { ok: true };
  },
  { connection, concurrency: 5 }
);

worker.on('completed', (job) => console.log('done', job.id));
worker.on('failed', (job, err) => console.error('failed', job?.id, err.message));
```
If you pass an `ioredis` instance as the connection, set `maxRetriesPerRequest: null`.

### Useful features
| Feature | How |
|---|---|
| Delay | `{ delay: 5000 }` |
| Priority | `{ priority: 1 }` (lower number = higher priority) |
| Cron / repeat | job schedulers (`upsertJobScheduler`) |
| Rate limit | `limiter: { max: 10, duration: 1000 }` on Worker |
| Parent-child jobs | Flows (`FlowProducer`) |
| Dashboard | Bull Board |

### Job states
`waiting -> active -> completed` or `failed` (also `delayed`).

### Limits
- Needs Redis (data lives in Redis memory; set persistence).
- Node.js focused.
- No replay of old messages like Kafka. It's a job queue, not an event log.