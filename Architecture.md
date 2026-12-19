# Architecture

[Wiki home](Home.md) · **Status: Current**

## Component responsibilities

| Component | Owns | Does not own |
| --- | --- | --- |
| React browser app | Navigation, Firebase login, device controls, LiveKit tracks, chat presentation, local wake recognition | Server credentials or authorization decisions |
| FastAPI | Firebase verification, membership, room lifecycle, chat persistence, assistant orchestration, provider calls | WebRTC media routing |
| MongoDB Atlas | Persistent application documents and TTL-backed transient records | Media transport or trace storage |
| LiveKit Server | SFU media routing, participant presence, signed events, worker dispatch | Application history access policy |
| LiveKit worker | Microphone subscriptions, recognition, turn queue, audio synthesis/publication, heartbeat | Direct database persistence |
| External providers | Firebase identity; Deepgram speech; NVIDIA inference; Tavily search | Application membership decisions |

## Deployment diagram

```mermaid
flowchart TB
    Browser[Browser: React + Firebase SDK + LiveKit + Vosk]
    subgraph LocalDocker[Local Docker network]
        Frontend[Vite frontend :5173]
        API[FastAPI :8000]
        LK[LiveKit signaling :7880 / media :7881, :7882]
        Agent[Voice worker / internal health :8081]
        J[Jaeger]
    end
    API -->|OTLP and admin queries| J
    Agent -->|OTLP| J
    API -->|Optional export| LF[Langfuse]
    Agent -->|Optional export| LF
    subgraph External[Identity and data services]
        Firebase[Firebase Auth]
        Atlas[(MongoDB Atlas)]
    end
    Browser --> Frontend
    Browser <-->|REST and WebSocket| API
    Browser <-->|WebRTC| LK
    API <-->|Room APIs and signed webhooks| LK
    LK <-->|Dispatch and media| Agent
    Agent <-->|Internal authenticated HTTP| API
    API --> Atlas
    Browser --> Firebase
    API --> Firebase
    Agent --> Deepgram[Deepgram]
    API --> NVIDIA[NVIDIA NIM]
    API --> Tavily[Tavily]
```

Local published ports bind to `127.0.0.1`. Addresses inside containers use Compose service names. A browser cannot resolve `backend` or `livekit`; containers cannot use host-loopback addresses to reach other containers.

## Authentication and application request flow

1. The browser obtains a Firebase ID token after sign-in.
2. The API client sends it as `Authorization: Bearer …`.
3. `core/security.py` validates the token and checks revocation with Firebase Admin.
4. The profile is upserted by the verified Firebase UID.
5. The route evaluates ownership/membership, validates input, and executes its operation.

Authentication identifies the caller. Authorization decides which meeting the caller may access. Knowing a meeting UUID does not bypass membership. Knowing an invitation code allows an authenticated user to request a room token; this is the current invitation-based policy.

## Meeting creation and participation

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Atlas
    participant L as LiveKit
    B->>A: POST /meetings + Firebase token
    A->>D: Insert creating meeting
    A->>L: Create room
    L-->>A: Room SID
    A->>D: Mark active
    A-->>B: Meeting and five-minute room token
    B->>L: Connect media session
    L->>A: Signed participant_joined event
    A->>D: Record participation interval
    A-->>B: Participant event over chat socket
```

If room creation fails, the provisional meeting is removed and the API returns a service-unavailable response. Actual joining is determined by LiveKit, not by the browser requesting a token. Reconciliation periodically compares stored state with LiveKit and repairs missing presence transitions.

## Chat versus media

Media goes through LiveKit. Application chat goes through FastAPI and Atlas; media tokens disallow publishing LiveKit data messages. Chat uses a save-before-broadcast design and a stable client idempotency key. This separates message persistence and membership checks from the media channel.

The browser maintains an in-memory outbox, reconnects with a new single-use ticket, retrieves messages after its last cursor, and retries pending sends with their original IDs. Reloading the browser does not preserve that in-memory outbox.

## Assistant paths

Text mentions run inside the API: message → assistant orchestration → NVIDIA → optional Tavily → stored answer. Voice runs across processes: activation → LiveKit dispatch → worker STT → internal API turn stream → NVIDIA/Tavily → worker TTS → LiveKit audio.

The worker does not need Atlas access. Compose overrides its MongoDB URI to an empty value. Only the API imports and uses the database client during normal service operation.

## Concurrency and lifecycle

- One FastAPI process holds connected WebSockets and assistant conversation memory.
- A per-meeting async lock serializes assistant orchestration within that process.
- An atomic database update reserves an agent session to avoid concurrent activation dispatches.
- Worker microphone streams feed a room-level turn queue. Speech onset cancels active output.
- A periodic API reconciliation task repairs presence, completes empty/ending rooms, and detects stale agent state.
- Shutdown cancels background tasks and closes the database client.

These mechanisms are not a distributed event bus. Adding API replicas without redesign would split socket delivery and assistant memory. Future horizontal scaling needs shared pub/sub, shared ephemeral context, and explicit job ownership.

## Failure boundaries

| Failure | Expected effect |
| --- | --- |
| Firebase unavailable or invalid token | New authenticated API requests fail; existing media is a separate session |
| Atlas unavailable | Startup/readiness or database-backed requests fail |
| LiveKit unavailable | Media, room creation, dispatch, and readiness fail |
| NVIDIA unavailable | AI answers fail; ordinary calls/chat can still work |
| Deepgram unavailable | Voice fails; text chat and video remain separate |
| Tavily unavailable | Search attempt reports inability to verify current information |
| API restart | Saved records survive; sockets reconnect; in-memory assistant context clears |
| Worker restart | Active voice work can be interrupted; reconciliation detects stale state |

## Source map

See [API lifespan](../../backend/app/main.py), [meeting service](../../backend/app/services/meeting_service.py), [LiveKit adapter](../../backend/app/services/livekit_service.py), [socket manager](../../backend/app/websocket/manager.py), and [Compose](../../docker-compose.yml).
