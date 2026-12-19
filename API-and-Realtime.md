# API and realtime reference

[Wiki home](Home.md) · **Status: Current**

## General conventions

The HTTP prefix is `/api/v1`. User routes require a Firebase ID token in the bearer Authorization header. The API derives identity from the verified token; request bodies cannot choose their sender UID. Times are stored as UTC and returned as ISO timestamps. Most responses are plain objects or lists, without a universal wrapper.

`mid` means meeting ID; `sid` under `/internal` means agent-session ID. An optional `sid` on the leave endpoint instead means LiveKit participant SID. These identifiers are not interchangeable.

Use `/docs` and `/openapi.json` in development to inspect the generated schema. Production mode disables both; ReDoc is disabled in all modes. The reference below describes application behavior; the generated schema is authoritative for field typing.

## Route catalog

| Method | Path after `/api/v1` | Access and behavior |
| --- | --- | --- |
| GET | `/health` | Public process status: `{ "ok": true }` |
| GET | `/ready` | Public Atlas/LiveKit check; 503 while unavailable |
| POST | `/users/sync` | Authenticated profile sync; update last-login time |
| GET | `/users/me` | Authenticated caller's profile |
| PATCH | `/users/me` | Update own display name |
| POST | `/meetings` | Create a room and return connection information |
| POST | `/meetings/join` | Resolve an active invitation code and return connection information |
| GET | `/meetings/history` | Only caller's hosted/participated meetings |
| GET | `/meetings/{mid}` | Host or recorded participant |
| GET | `/meetings/{mid}/participants` | Host or recorded participant; joined intervals |
| POST | `/meetings/{mid}/token` | Member of an active meeting; fresh media token |
| POST | `/meetings/{mid}/leave` | Disconnect caller; optional participant `sid` guards stale requests |
| POST | `/meetings/{mid}/end` | Host only; end active room |
| GET | `/meetings/{mid}/messages` | Member; paginated saved messages |
| POST | `/meetings/{mid}/messages` | Member of active room; persist a message |
| POST | `/meetings/{mid}/ws-ticket` | Member of active room; one-use socket ticket |
| POST | `/meetings/{mid}/agent/activate` | Member of active room; manual/wake activation |
| POST | `/meetings/{mid}/agent/deactivate` | Host only; dismiss active assistant |
| GET | `/meetings/{mid}/agent/status` | Member; current agent state and cooldown |
| POST | `/webhooks/livekit` | Signed LiveKit webhook; no Firebase token |
| POST | `/internal/{mid}/{sid}/status` | Internal bearer secret plus active matching session |
| POST | `/internal/{mid}/{sid}/turn` | Internal bearer secret/session plus present participant identity; streaming response |

| Method | Path after `/api/v1` | Contract |
| --- | --- | --- |
| GET | `/admin/users` | Search synced profiles by `q` and page with `skip`. Returns 20 users at most and a `more` flag |
| GET | `/admin/usage` | Required `uid`, `start` and `end` with offsets. Returns attendance, usage, recent events and account status |
| POST | `/admin/account` | JSON fields `uid`, boolean `disabled` and `reason` of 3–240 characters. Protected accounts return 403 |
| GET | `/admin/traces` | Filter by `service` or request one 32-character lowercase hexadecimal `traceId` |
| POST | `/internal/{mid}/{sid}/usage` | Worker bearer token, matching session and participant. Accepts UUID4 eventId, identity, stt/tts kind, milliseconds, timestamp and optional traceId |

All four admin endpoints require a verified UID on the server allowlist. Account actions are limited to 10 per minute and trace queries to 60 per minute per admin. Audio reports allow a two-minute grace period after session end. See [admin routes](../../backend/app/routes/admin.py).

## Request bodies and filters

Input models strip surrounding whitespace and reject extra fields.

| Operation | Body or query | Constraints |
| --- | --- | --- |
| Profile patch | `{"displayName":"Alex"}` | 1–64 characters |
| Create meeting | `{"title":"Weekly sync"}` | 1–100 characters |
| Join meeting | `{"meetingCode":"abc-defg-hij"}` | Lowercase alphanumeric 3-4-3 format |
| Chat message | `{"content":"Hello","clientId":"unique-id-123"}` | Content 1–4000; ID 8–80 letters/digits/underscore/hyphen |
| Activate | `{"trigger":"manual"}` | `manual` or `wake_word`; manual default |
| Worker state | `{"status":"listening"}` | joining/listening/thinking/searching/speaking/inactive/error |
| Worker turn | `{"identity":"u:verified-uid","text":"Question"}` | Identity 3–140; text 1–4000 |
| History filters | `q,start,end,skip,size` | q ≤100; skip ≥0; size 1–50, default 20 |
| Message filters | `before,after,size` | Cursor is a message ID in the same room; size 1–100, default 50 |

For history date filtering, pass **both** `start` and `end`: current code applies `[start,end)` to meeting `createdAt` only when both are supplied. This differs from the usage report's interval-based calculations. Send timezone-aware timestamps.

For message paging, use either `before` or `after`; if both are supplied, current code prioritizes `before`. Results are returned chronologically. Invalid or cross-room cursors receive 400.

## Connection response

Creating/joining returns meeting metadata plus `role`, `livekitUrl`, and `livekitToken`. The media token is valid for five minutes, limited to one room, and permits camera, microphone, screen-share, and screen-share-audio publication. Its expiry is an admission-token lifetime, not a forced five-minute meeting limit. Never log or expose it outside the intended client session.

## WebSocket handshake

1. POST to `/meetings/{mid}/ws-ticket` with the Firebase token.
2. Open `/api/v1/ws/meetings/{mid}?ticket=…` using the configured browser origin.
3. The API consumes the matching unexpired ticket atomically and checks membership.
4. The server sends initial agent status, then exchanges JSON events.

The ticket expires in 30 seconds. An invalid origin/ticket/membership closes with code 1008. Tickets must be redacted from reverse-proxy logs. Compose limits WebSocket messages to 16 KiB through Uvicorn.

Client-to-server examples:

```json
{"type":"chat.send","data":{"clientId":"example-id-123","content":"Hello"}}
```

```json
{"type":"chat.typing"}
```

| Server event | Payload intent |
| --- | --- |
| `chat.message` | Saved message broadcast to room |
| `chat.ack` | Saved message acknowledgement to sending connection |
| `chat.typing` | Display name and UID; ephemeral |
| `participant.joined` / `participant.left` | Presence transitions |
| `meeting.ended` | Final meeting state; socket closes normally |
| `agent.activated` / `agent.status` | Agent state information |
| `agent.deactivated` | Deactivation notification |
| `agent.typing` | AI chat activity indicator |
| `agent.error` | User-readable assistant failure |
| `error` | Message/retry error, optionally matching `clientId` |

## Worker streaming protocol

`/internal/.../turn` returns `application/x-ndjson`. Each line is an independent JSON object containing a text fragment or an error flag. The worker buffers fragments to sentence/length boundaries before submitting them for speech. Source links are stored separately as a chat message when a voice answer used search; they are not read aloud as raw URLs.

The internal token is not a user credential and is never sent to the browser. Public deployment should also block this route at the external proxy.

## Rate limits and errors

Current limits use fixed database-backed 60-second buckets: creates 10/user; invitation joins 30/user; tickets 25/user; messages 90/user; typing 60/user; mentions 10/user; activation 12/user when starting a new session; search 10/meeting. Activation also has a configurable cooldown. Counter documents expire, but this is not an IP firewall or a billing quota.

Typical statuses: 400 invalid cursor, 401 invalid/missing identity or webhook, 403 unauthorized membership/internal call, 404 unavailable invitation, 409 ended room/session conflict, 422 invalid input, 429 rate limit, and 503 unavailable database/media/provider operation. Internal authorization failures can be 403. WebSocket errors are event payloads or closes rather than HTTP status responses after acceptance.

Sources: [routes](../../backend/app/routes), [schemas](../../backend/app/schemas/requests.py), [security](../../backend/app/core/security.py).
