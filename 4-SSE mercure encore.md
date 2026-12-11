# SSE, Mercure.rocks, Encore.dev

## SSE (Server-Sent Events)
- **One-way** realtime: server -> client, over plain HTTP.
- Content type: `text/event-stream`. Browser API: `EventSource`.
- Built-in auto-reconnect and `Last-Event-ID` (resume after disconnect).
- Text only. For two-way chat use WebSocket.

### Server (Express)
```js
app.get('/events', (req, res) => {
  res.set({
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive',
  });
  res.flushHeaders();

  const timer = setInterval(() => {
    res.write(`data: ${JSON.stringify({ time: Date.now() })}\n\n`);
  }, 1000);

  req.on('close', () => clearInterval(timer));
});
```

### Client
```js
const es = new EventSource('/events');
es.onmessage = (e) => console.log(JSON.parse(e.data));
es.onerror = () => console.log('reconnecting...');
```

### Message format
```
id: 42
event: order-update
data: {"status":"shipped"}

```
(blank line ends the message)

### Gotchas
- Turn off proxy buffering (Nginx: `proxy_buffering off;`).
- `EventSource` can't set custom headers (no `Authorization`). Use cookies, or a fetch-based SSE library.
- HTTP/1.1 allows ~6 connections per domain. HTTP/2 fixes this.
- Many servers? A user may be connected to server A while the event happens on server B. Fix with Redis pub/sub or a hub (Mercure).

## Mercure.rocks
- An **open protocol + ready-made hub** built on top of SSE.
- The hub is a separate server (written in Go, runs standalone or as a Caddy module).
- Your app does NOT hold long connections. It just **publishes to the hub**; the hub pushes to browsers.

```
Your backend --POST--> Mercure Hub --SSE--> Browsers
```

### Publish (from backend)
```bash
curl -X POST https://hub.example.com/.well-known/mercure \
  -H "Authorization: Bearer <publisher-JWT>" \
  -d "topic=https://example.com/orders/1" \
  -d "data={\"status\":\"shipped\"}" \
  -d "private=on"
```

### Subscribe (browser)
```js
const url = new URL('https://hub.example.com/.well-known/mercure');
url.searchParams.append('topic', 'https://example.com/orders/1');
const es = new EventSource(url, { withCredentials: true });
es.onmessage = (e) => console.log(e.data);
```

### Why use it
- Scales connections separately from your app.
- Private updates via JWT (publisher JWT, subscriber JWT).
- Reconnect + missed-message recovery built in.
- Topic-based: many topics per subscriber.

## Encore.dev
- Open-source **backend framework** (TypeScript and Go). Its runtime is **Rust-based**.
- Declare APIs, databases, cron jobs, Pub/Sub in code. Encore sets up the infrastructure (local + cloud).
- Gives you: type-safe APIs, auto-generated docs/service catalog, tracing, local dashboard.
- **Streaming APIs** for realtime (WebSocket-based). For plain SSE use a raw endpoint.
- Has built-in **Pub/Sub** (see `redis-pubsub-encore-pubsub.md`).

### Simple API
```ts
import { api } from "encore.dev/api";

export const hello = api(
  { expose: true, method: "GET", path: "/hello/:name" },
  async ({ name }: { name: string }) => ({ message: `Hello ${name}` })
);
```

## Quick pick
| Need | Use |
|---|---|
| Simple server -> client updates | SSE |
| Many clients, separate scaling, private topics | Mercure |
| Whole backend with infra auto-managed | Encore |