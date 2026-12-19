# OpenTelemetry and Jaeger tracing

[Wiki home](Home.md) · **Current implementation**

The API and LiveKit job processes use the OpenTelemetry SDK with batch HTTP exporters. Compose points both at Jaeger on port 4318. Adding both Langfuse keys enables a second exporter to the project base URL plus `/api/public/otel/v1/traces`. The current stack sends spans directly without a separate Collector.

The API records HTTP route templates and response status, excluding readiness and health. The worker registers a provider with LiveKit and disables PII capture. Only the application's own instrumentation scope is exported. Custom stages cover dispatch, join, STT streams, turns, playback, inference and search. Dispatch metadata carries trace context into join. Each voice turn starts a separate trace and passes context to the internal API.

The Admin dashboard queries private Jaeger through FastAPI. It shows up to 25 traces from the last hour by service or one trace by ID. The viewer filters span attributes. Local memory clears on restart. Langfuse has separate project permissions and retention. See [setup](../../setup.md#admin-and-tracing).

---

## Extended design proposal

The following design includes future capabilities. Use the current implementation above for setup and supported behavior.

## Goal and scope

Allow an authorized super admin to follow an application request or assistant turn across FastAPI, database operations, LiveKit dispatch, worker execution, STT, model inference, search, TTS, and publication. Show where time was spent, which step failed, which retry occurred, and which usage records belong to that execution.

Ordinary users must not obtain cross-user traces. Instrumentation should run independently of whether an admin is currently logged in. “Super admin mode” means privileged access to diagnostics, not switching data capture on through a browser flag. Any temporary increase in capture/sampling should be server-authorized, audited, narrowly scoped, and expire automatically.

## Proposed topology

```mermaid
flowchart LR
    API[FastAPI OTel SDK] -->|OTLP private network| Collector[OpenTelemetry Collector]
    Worker[Voice worker OTel SDK] -->|OTLP private network| Collector
    Collector -->|Redaction, batching, sampling| Jaeger[Jaeger trace backend]
    Admin[Super-admin browser] -->|Verified Firebase token| Gateway[Admin API / authenticated trace gateway]
    Gateway --> Jaeger
    API --> Usage[(Atlas usage ledger)]
    Worker -->|Authenticated metering reports| API
    Gateway --> Usage
```

Add an optional Compose `observability` profile with a Collector, Jaeger, and explicit storage/configuration volumes. This profile does not exist yet; do not run guessed profile commands. Select and pin maintained compatible versions during implementation. Use ephemeral storage only for local experiments; choose supported persistent trace storage and retention for production.

Typical OTLP receiver ports are 4317/gRPC and 4318/HTTP, and Jaeger commonly exposes a UI on 16686. Treat these as proposed internal wiring, not already configured host ports. Do not publish ingestion or query endpoints directly to the internet. Jaeger's own [security guide](https://www.jaegertracing.io/docs/2.dev/deployment/security/) describes multiple HTTP/gRPC surfaces; protect all enabled surfaces, not only the browser UI.

## Instrumentation boundaries

| Code area | Proposed spans | Notes |
| --- | --- | --- |
| FastAPI entry/middleware | HTTP server spans | Route templates, method, status; never raw ticket query strings |
| Firebase verification | `auth.verify` | Duration and outcome, no bearer token |
| Membership/limits | `authorization.check`, `rate_limit.check` | Decision codes; no sensitive record dump |
| PyMongo operations | Database client spans | Collection/operation metadata; disable query/document content capture |
| Meeting service | `meeting.create`, `meeting.end`, `meeting.reconcile` | Correlate lifecycle events without a span lasting the entire meeting |
| LiveKit adapter/dispatch | `livekit.room.create`, `agent.dispatch` | SDK/client spans or manual wrappers after compatibility review |
| Chat service | `chat.persist`, `assistant.turn` | Background response retains/links initiating context |
| Worker entry | `agent.session.start`, `agent.session.stop` | Session correlation, resource cleanup and failure |
| Recognition | `stt.stream.segment` | Bounded intervals and final summaries rather than one span per audio frame |
| Turn queue | `agent.turn.queue`, `agent.turn.execute` | Separate queue wait from processing time |
| NVIDIA adapter | `gen_ai.inference` | Every actual provider attempt, model, duration, usage availability |
| Tavily adapter | `tool.execute` | Tool name, attempt, outcome; omit raw search terms/results |
| TTS/publication | `tts.generate`, `audio.publish` | First generated frame versus first submitted frame; interruption outcome |

Add FastAPI/HTTP client instrumentation where compatible, then manual spans around application-specific boundaries. Avoid double-instrumenting the same request or recording tokens on both parent and child as additive usage. Keep noisy health/readiness/reconciliation traces reduced or separately sampled.

## Trace shape for a voice turn

```text
agent.turn.execute (speaker, turn ID, session reference)
├── agent.turn.queue (queue wait)
├── internal.turn HTTP client/server
│   └── assistant.answer
│       ├── gen_ai.inference attempt 1
│       ├── tool.execute search_web attempt 1
│       └── gen_ai.inference attempt 1 (answer after tool)
├── tts.generate (one or more segments)
└── audio.publish / cancellation
```

Use linked traces or events for recognition that began before the final turn existed. Do not force a potentially hours-long STT stream into a single short turn's parent hierarchy. The diagram expresses logical relationships; implementation should place queue spans before execution or link them rather than recording impossible overlapping parent times.

## Context propagation

Use W3C trace context for trusted backend-to-worker HTTP. Propagate bounded validated `traceparent`/`tracestate` through server-authored LiveKit dispatch metadata, together with application meeting/session correlation. Dispatch now includes trace context.

Create a new per-turn ID when recognition produces a turn or when a chat message triggers an answer. Carry it through the internal HTTP request, provider operations, TTS chunks, usage events, and admin links. Async background tasks, queue items, retries, and cancellation callbacks must retain or explicitly link the intended context. Python context-local state should be attached/detached within each operation to prevent concurrent-user contamination.

Treat browser-provided trace context as untrusted: validate or replace it, do not accept baggage containing role/UID/cost claims, and do not let it control a privileged capture policy. Trace IDs are correlation identifiers, not authorization. Meeting ID or trace ID in a URL must still be checked against admin scope.

LiveKit media transport and third-party provider internals do not become traced automatically. Instrument the boundaries the application owns and document blind spots instead of implying that every audio packet is visible in Jaeger.

## Attribute policy

Resource attributes should identify service (`hellobuddy-api`, `hellobuddy-agent`), version/release, environment, and instance. Span attributes may include route template, operation name, model, tool name, attempt index, outcome, duration, cancellation reason, and stable pseudonymous correlation IDs.

Use standard semantic conventions when supported; pin their version because GenAI conventions evolve. Provider-reported input/output token fields can map to `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens`; consult the [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/docs/gen-ai) at implementation time. The durable usage schema remains versioned independently so convention changes do not rewrite accounting history.

Default exclusions: Authorization/Cookie headers, service keys, Mongo URI, Firebase credentials, invitation codes, WebSocket tickets, email/name, prompt/completion bodies, raw transcripts, audio, tool arguments/results, and exception text containing request payloads. Store only normalized safe error categories. Do not put user/meeting IDs into metric labels with unbounded cardinality.

Redact in application instrumentation before export, with a Collector allowlist/redaction layer as defense in depth. OpenTelemetry documents [sensitive-data handling](https://opentelemetry.io/docs/security/handling-sensitive-data/) and [Collector security practices](https://opentelemetry.io/docs/security/config-best-practices/). Hashing personal data alone does not guarantee anonymity; protect any mapping and limit correlation access.

## Sampling, cost, and reliability

- Local development can capture all test traces. Production uses a configurable baseline with a carefully bounded error/slow-turn retention strategy.
- Tail sampling needs enough upstream spans, memory, and routing consistency to evaluate whole traces; head-sampled-away data cannot be recovered later.
- Keep span/event counts bounded. Summarize audio intervals, do not emit a span per frame/token.
- Export asynchronously with bounded queues and shutdown flushes. A telemetry outage must not block normal calls indefinitely.
- Monitor exporter drops, Collector health, queue pressure, storage capacity, and trace retention.
- Usage events must be persisted independently of trace sampling/export. Missing traces do not erase usage.

Suggested initial retention is a short configurable operational window, such as 7–14 days, subject to the deployment's privacy/storage policy. This is a proposed default, not existing behavior or a compliance requirement.

## Super-admin trace experience

From a user's usage detail or meeting/session page, expose “Inspect execution.” Show operation status, safe timeline, per-stage latency, retry count, usage quality, and a trace availability indicator. Filter by date range, service, route, model, tool, outcome, and slow-duration threshold. A trace can be absent because of sampling, retention, or export failure; usage should still be visible.

Prefer a backend trace gateway with strict allowlisted query parameters and pagination. Alternatively put Jaeger behind an authenticated admin proxy, but ensure direct URLs and alternative query listeners cannot bypass it. Do not embed a public Jaeger URL and rely on hiding the iframe/menu.

Audit privileged trace views and exports. Use short-lived authorized deep links where applicable; never put an admin bearer token in a URL. Super admins see operational metadata, not automatic access to raw conversations.

## Proposed configuration

Document and implement validated variables such as `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_RESOURCE_ATTRIBUTES`, sampler settings, and a project-specific telemetry enable flag. Keep collector credentials server-side. Current configuration uses the project settings in the setup guide. Avoid enabling broad auto-capture of request bodies or GenAI content when installing instrumentation packages.

## Acceptance criteria

1. A chat turn and a voice turn can each be followed across every owned boundary with correct user/session correlation.
2. Simultaneous users never share context accidentally; SDK retries have distinct attempt records.
3. Cancellation, errors, and process shutdown finish spans with useful safe status.
4. Seeded fake secrets in headers/payloads never appear in Collector output, Jaeger, or logs.
5. Ordinary users, revoked admins, and unauthenticated callers cannot query traces directly or through the app.
6. Turning sampling to zero or taking Jaeger offline leaves usage totals unchanged and ordinary calls operational.
7. Performance/load tests establish overhead, queue limits, and safe retention before rollout.
