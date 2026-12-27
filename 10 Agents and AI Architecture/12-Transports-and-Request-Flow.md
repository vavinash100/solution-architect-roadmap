# 12 Transports and request flow

**Step 168 of 219** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Spec 2026-07-28 changes are explained below (checked on modelcontextprotocol.io).

## 1. Title and learning goals
- Choose between stdio and Streamable HTTP.
- Follow a request end to end, in both the older and the 2026-07-28 models.
- Scale remote servers.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Architecture](10-MCP-Architecture-Host-Client-Server.md); [Load balancing](../01%20Start%20Here/08-Scalability-and-Load-Balancing.md).

## 4. Why
Transport decides deployment, security and scale. The 2026-07-28 revision made the protocol stateless so any instance can serve any request behind a plain load balancer.

## 5. What it is
**Plain language.** How messages travel: through a local process pipe, or over HTTP.
**Technical definition.** *stdio*: client launches the server as a subprocess; JSON-RPC over stdin/stdout. *Streamable HTTP*: single MCP endpoint; POST requests, optional SSE streaming for responses. The old HTTP+SSE transport is deprecated.

## 6. How it works
### 6.1 The one picture
![Animated: MCP 2026-07-28: why the load balancer got simple](../images/10-12-1.svg)

### 6.2 What changed in 2026-07-28
| Topic | Before (2025-11-25 and earlier) | Now (2026-07-28) |
|---|---|---|
| Start of a conversation | `initialize` then `notifications/initialized` | No handshake; each request carries version and capabilities in `_meta` |
| Sessions | `Mcp-Session-Id` header | Removed. Servers return explicit handles that are passed as tool arguments |
| Discovering a server | Initialize response | `server/discover` (servers MUST implement it; clients MAY call it) |
| Server asks the client something | Server-initiated request over a stream | Multi Round-Trip Requests (MRTR): an `input_required` result, then a retry |
| Change notifications | HTTP GET stream, `resources/subscribe` | One `subscriptions/listen` request with opt-in notification types |
| Broken stream | Resume with `Last-Event-ID` | Not resumable: send the request again with a new id |
| Routing | Gateway had to read the body | `Mcp-Method` and `Mcp-Name` headers |
| Results | No type field | `resultType`: `complete` or `input_required` |
| Long-running work | Experimental tasks in core | `io.modelcontextprotocol/tasks` extension (`tasks/get`, `tasks/update`) |
| Removed | | `ping`, `logging/setLevel`, `notifications/roots/list_changed` |
| Deprecated (at least 12 months) | | Roots, Sampling, Logging, Dynamic Client Registration, old HTTP+SSE transport |

### 6.3 Anatomy of one request
```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Content-Type: application/json
Accept: application/json, text/event-stream
Authorization: Bearer <access-token>
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_order_status

{ "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {
    "name": "get_order_status",
    "arguments": { "orderId": "A-1001" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {} } } }
```
The server replies with one JSON object, or with an SSE stream that belongs to this request only (progress messages, then the final result). Closing that stream cancels the request.

| Error | Meaning | What the client does |
|---|---|---|
| 400, code `-32022` | Unsupported protocol version (body lists `supported`) | Pick a supported version and retry |
| 400, code `-32020` | Headers do not match the body | Fix the client; refresh `tools/list` if a custom header changed |
| 400, code `-32021` | A required client capability is missing | Declare it, or do not call that tool |
| 404, code `-32601` | Method not found | Check the server version and features |
| 401 / 403 | Token missing or invalid / not enough scope | See [MCP security](14-MCP-Security.md) |

### 6.4 MRTR: when the server needs an answer
![Animated: MRTR: how a server now asks a question](../images/10-12-3.svg)

1. The client calls a tool. The server cannot finish without more input.
2. It returns `resultType: "input_required"` with `inputRequests` (for example an elicitation form) and optionally `requestState`.
3. The client collects the answer and **retries the original request** with a new `id`, adding `inputResponses` and echoing `requestState` unchanged.
4. Any server instance can finish, because everything it needs is in the retry.

```json
{ "jsonrpc": "2.0", "id": 1, "result": {
  "resultType": "input_required",
  "inputRequests": { "confirm": { "method": "elicitation/create", "params": {
      "mode": "form", "message": "Delete branch feature/x?",
      "requestedSchema": { "type": "object", "properties": { "ok": { "type": "boolean" } }, "required": ["ok"] } } } },
  "requestState": "<opaque, integrity-protected value>" } }
```
**Security rule:** `requestState` passes through the client, so treat it as attacker input. Protect it (HMAC or authenticated encryption), bind it to the user and the original request, give it a short expiry, and enforce single use on the server for one-time actions.

### 6.5 Old and new together
![Animated: Old meets new: the fallback that keeps you working](../images/10-12-4.svg)

| Client | Server | Result |
|---|---|---|
| Modern | Modern | Works |
| Modern | Legacy | Fails |
| Dual-era | Legacy or modern | Works (falls back when needed) |
| Legacy | Dual-era | Works |
| Legacy | Modern only | Fails: legacy clients cannot fall forward |

### 6.6 Migration checklist
1. List every client and server, with the spec version each one speaks.
2. Upgrade **servers first to dual-era**, so old and new clients both work.
3. Delete session storage and sticky-routing rules; turn any needed state into explicit handles (bound to the user, with expiry).
4. Implement `server/discover`, add `resultType`, `ttlMs` and `cacheScope`.
5. Replace server-initiated sampling, elicitation and roots calls with MRTR; plan an exit from Roots, Sampling and Logging.
6. Replace GET streams and `resources/subscribe` with `subscriptions/listen`.
7. Update gateways: allow the new headers, route on `Mcp-Method` and `Mcp-Name`, turn off response buffering for SSE.
8. Upgrade SDKs (Tier 1 SDKs for TypeScript, Python, Go and C# support this version) and pin versions.
9. Test the compatibility matrix above, then retire legacy support when logs show no legacy clients.

## 7. Need and when to use it
stdio: local, single-user tools (file system, dev tools). Streamable HTTP: shared, remote or enterprise servers.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Remote hosting | Container Apps, Functions (remote MCP), App Service | Lambda, ECS | Cloud Run | any HTTP host |
| Gateway | APIM (supports Streamable HTTP; legacy SSE deprecated in the spec; check APIM docs) | API Gateway (verify) | Apigee | Envoy |
| Load balancing | Front Door/App Gateway | ALB | LB | NGINX |

## 9. How to use it (hands-on, Azure first)
1. Local: configure the host with a command to start the server (stdio).
2. Remote: deploy the server to Container Apps with HTTPS ingress, min replicas 2.
3. Put APIM in front and apply policies using the `Mcp-Method`/`Mcp-Name` headers (check that your APIM tier and MCP feature support this spec version).
4. Test with MCP Inspector against both spec versions if you support both.
5. Never write non-protocol output to stdout in stdio servers (logs go to stderr).
- AWS/GCP: same container hosting.

## 10. Architecture patterns and a reference scenario
![Animated: Running remote MCP servers at scale](../images/10-12-2.svg)

### Worked failure walkthrough: the stream dies in the middle of a refund
| Step | What happens | What to do |
|---|---|---|
| 1 | Client calls `refund_order`; the server starts work and streams progress | Include a client-generated idempotency key as a tool argument |
| 2 | A proxy times out and the stream breaks | The request is lost: streams cannot be resumed. Closing the stream also signals cancellation, which may arrive too late |
| 3 | Client sends the same call again with a new JSON-RPC id | Same idempotency key |
| 4 | Server finds the key already completed | Return the stored result; do not refund twice |
| 5 | Prevent the repeat | Send keep-alive comments, disable proxy buffering, move long work to the Tasks extension |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Stateless instances restart freely. |
| Security | HTTPS, origin checks, auth on every request. |
| Cost | Scale to demand. |
| Operations | Header-based routing and metrics. |
| Performance | No handshake round trip in the new model. |

## 12. Security, governance and cost
Validate `Origin` for HTTP servers; bind local servers to localhost only; authenticate each request; limit body size.

## 13. Common pitfalls and anti-patterns
- Printing logs to stdout on stdio servers (corrupts protocol).
- Depending on server-side session memory.
- Exposing a local HTTP server on all interfaces.
- Ignoring version negotiation.

## 14. Solution Architect decision lens
**Trade-offs:** local simplicity vs remote governance. **Ask:** Which spec versions do our clients speak? **Checklist:** [ ] transport chosen [ ] version support matrix [ ] auth per request [ ] LB tested.

## 15. Glossary
- **stdio:** talking to a local program through its standard input and output.
- **Streamable HTTP:** the HTTP way of talking to an MCP server.
- **SSE:** server-sent events: the server keeps sending updates over one HTTP connection.
- **Session:** what the two sides remember between requests.
- **`server/discover`:** the request that asks what a server can do.
- **`_meta`:** the field for extra information in an MCP message.
- **`Mcp-Method`:** the header that says which MCP method is called.
- **Handle:** a reference to something that is kept elsewhere.

## 16. Self-check questions and an exercise
1. When use stdio?
2. What replaced the initialise handshake?
3. Why mirror JSON-RPC fields into headers?
**Exercise.** Plan migration of a server from sessions to stateless.
**Answers.** 1) Local single-user tools. 2) Per-request version/capabilities plus `server/discover`. 3) Let gateways route without parsing bodies. Exercise: remove session storage, use explicit handles, add discover, support old clients during transition.

## 17. Further reading
- [modelcontextprotocol.io/specification/latest/basic/transports](https://modelcontextprotocol.io/specification/latest/basic/transports) (checked).
- MCP blog post for release 2026-07-28 ([blog.modelcontextprotocol.io](https://blog.modelcontextprotocol.io), checked).

## 18. Gaps identified and filled
**Also covered:** Stateless revision, headers, migration plan.

---
**Previous:** [Tools, resources, prompts](11-Tools-Resources-and-Prompts.md) · **Next:** [Building an MCP server](13-Building-an-MCP-Server.md) · [Learning path](../LEARNING-PATH.md)
