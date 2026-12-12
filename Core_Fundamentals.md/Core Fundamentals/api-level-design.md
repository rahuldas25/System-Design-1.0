# HTTP (HyperText Transfer Protocol)

HTTP is the request/response protocol the web runs on. A **client** sends a request, a **server** returns a response. It is **stateless**: the server remembers nothing between requests, so every request must carry all the information it needs (auth token, params, body). Statelessness is what makes horizontal scaling easy: any server behind a load balancer can handle any request.

## 1. Anatomy of a request and response

```
POST /v1/chat HTTP/1.1                  <- request line: method, path, version
Host: api.example.com                   <- headers
Authorization: Bearer <token>
Content-Type: application/json

{"message": "Hello"}                    <- body
```

```
HTTP/1.1 200 OK                         <- status line
Content-Type: application/json

{"reply": "Hi! How can I help?"}
```

## 2. Methods

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Read a resource | Yes | Yes |
| POST | Create / trigger an action | No | **No** |
| PUT | Replace a resource entirely | No | Yes |
| PATCH | Partially update a resource | No | Usually not guaranteed |
| DELETE | Remove a resource | No | Yes |
| HEAD / OPTIONS | Metadata / CORS preflight | Yes | Yes |

- **Safe** = does not change server state.
- **Idempotent** = repeating the call gives the same end state as calling once (see idempotency note below).

## 3. Status codes

| Range | Meaning | Common codes |
|---|---|---|
| 1xx | Informational | 101 Switching Protocols (WebSocket upgrade) |
| 2xx | Success | 200 OK, 201 Created, 202 Accepted, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthenticated, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, **429 Too Many Requests** |
| 5xx | Server error | 500 Internal Error, 502 Bad Gateway, 503 Unavailable, 504 Gateway Timeout |

Rule of thumb: **4xx = don't retry unchanged** (except 429 after backoff); **5xx = may retry** (with backoff and idempotency).

## 4. Important headers

| Header | Use |
|---|---|
| `Authorization` | Bearer token / API key |
| `Content-Type` / `Accept` | Format of the body / format the client wants |
| `Cache-Control`, `ETag` | Caching and conditional requests |
| `Retry-After` | Tells the client when to retry after 429/503 |
| `Idempotency-Key` | Makes POST retry-safe |
| `Content-Type: text/event-stream` | Marks an SSE stream (LLM token streaming) |

## 5. HTTP versions

| Version | Key idea |
|---|---|
| HTTP/1.1 | Text-based, one request at a time per connection (head-of-line blocking), keep-alive connections |
| HTTP/2 | Binary, **multiplexing** many requests over one TCP connection, header compression. Basis of gRPC |
| HTTP/3 | Runs over **QUIC (UDP)**, removes TCP head-of-line blocking, faster connection setup, better on mobile/lossy networks |

## 6. HTTP vs HTTPS
HTTPS = HTTP over **TLS**. Provides encryption, integrity and server authentication. Always use it; terminate TLS at the load balancer or API gateway.

## 7. Cookies, sessions, auth
Because HTTP is stateless, state is added on top:
- **Cookies / session IDs:** server stores session, client sends ID each request.
- **JWT / bearer tokens:** the token itself carries identity and claims, so the server needs no session store.
- **API keys:** common for service and AI APIs (OpenAI, Anthropic).

## 8. Caching
- `Cache-Control: max-age=3600` lets clients/CDNs reuse a response for an hour.
- `ETag` + `If-None-Match`: client asks "has it changed?"; server replies `304 Not Modified` with no body.
- Only GET responses are normally cached. LLM completions are usually not, but **semantic caching** can be added at the gateway.

## 9. Example: calling an LLM API over HTTP

```bash
curl https://api.example.com/v1/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 7f3a9c-order-1001" \
  -d '{"model": "my-model", "stream": true,
       "messages": [{"role": "user", "content": "Explain HTTP"}]}'
```

- `POST` because it triggers computation, not a simple read.
- `stream: true` makes the server reply with `Content-Type: text/event-stream` and push tokens as they are generated (SSE).
- If it fails with `429`, wait for `Retry-After`, then retry with exponential backoff and jitter.
- The `Idempotency-Key` ensures a retry after a timeout does not run the job twice.

## 10. Common failure handling

| Problem | Response |
|---|---|
| Timeout / network drop | Retry with exponential backoff + jitter, using an idempotency key for writes |
| 429 rate limited | Respect `Retry-After`, back off |
| 502/503/504 | Retry; check health of upstream; use circuit breaker |
| Slow downstream | Set timeouts at every hop; fail fast |

## Interview takeaways
- HTTP is stateless, which enables horizontal scaling.
- Pick correct methods and status codes; know which methods are idempotent.
- HTTP/2 multiplexing and HTTP/3 (QUIC) address head-of-line blocking.
- Long-running AI jobs: return `202 Accepted` + a job ID, then poll or use webhooks/SSE instead of holding the connection open.
- Streaming LLM output uses SSE over a normal HTTP response.
