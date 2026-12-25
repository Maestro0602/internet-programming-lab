# Week 12 Extra Practice: Answers

### 1. `POST /jobs` answers `202 Accepted`, not `201 Created`. What does `202` promise, and what would go wrong if the request waited until the job was printed?
`202 Accepted` promises that the server has received and accepted the job into its queue for processing, but the work has not finished yet. If the request waited until printing finished, the client would be blocked for a long time (e.g., 16+ seconds for 20 pages, or even longer with retries), and reverse proxies or browsers could time out and cut the HTTP connection after ~60 seconds.

### 2. `live.ts` loads the list in the `open` listener, after the stream is connected. What could the page miss if it loaded the list first and opened the stream after? Why does the store compare `version` before it replaces a job?
If the page loaded `GET /jobs` first and opened the SSE stream afterward, any job added or updated in the brief gap between the HTTP response and the stream connecting would be missed completely. Opening the stream first guarantees events are buffered/received from that point on, and comparing `version` ensures an older snapshot from `GET /jobs` cannot overwrite a newer update that already arrived over the stream.

### 3. This app uses Server-Sent Events, the main practice used `socket.io`. Why are SSE enough here? Give one feature that would make you switch to WebSockets.
SSE are enough because live updates here are strictly one-way (server-to-browser): clients submit or cancel jobs via normal `POST`/`DELETE` HTTP requests and only need the server to push progress updates over a standard HTTP stream with built-in reconnection. A feature that would require switching to WebSockets is real-time bidirectional communication over the same persistent connection, such as live collaborative editing, a chat room, or streaming low-latency user presence/cursor movements.

### 4. Why wait longer after each failure (exponential backoff) instead of retrying at once? Think of a mail server that is down and 200 jobs that all retry together.
Retrying immediately when a downstream service is overloaded or down creates a "thundering herd" where all 200 jobs hammer the struggling server at the exact same moment, preventing it from recovering. Exponential backoff (e.g., 1 s, 2 s, 4 s) spreads out the retries and gives the failing resource breathing room to come back online before the next attempt.

### 5. The API restarts while 3 jobs are waiting. What happens to them? What would a real job queue (for example BullMQ with Redis, lecture slide 22) change?
Because `JobsStore` keeps all jobs in the Node process's memory, those 3 waiting jobs are permanently lost when the API restarts. A real job queue backed by Redis (such as BullMQ) persists jobs outside the API process so they survive restarts, and it also lets multiple worker processes safely pull and process jobs without duplicating work.
