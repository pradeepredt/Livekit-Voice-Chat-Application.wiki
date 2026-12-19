# HelloBuddy repository wiki

Use this local wiki alongside the project checkout. The parent repository ignores this directory. The README and setup guide contain the instructions available to a fresh clone.

**Status legend:** **Current** describes checked-in behavior. **Proposed** describes future work, not a working endpoint, environment variable, dashboard, or service.

## Reading guide

| Page | Contents |
| --- | --- |
| [Architecture](Architecture.md) | Components, boundaries, request flows, process model, scaling |
| [Frontend and user flows](Frontend-and-User-Flows.md) | Pages, state, meeting experience, device access, reconnects |
| [API and realtime reference](API-and-Realtime.md) | HTTP routes, authentication, request schemas, socket messages, limits |
| [Data model](Data-Model.md) | Atlas collections, fields, indexes, lifecycle, current reporting limitations |
| [Assistant and voice](Assistant-and-Voice.md) | Wake recognition, dispatch, STT, LLM, tools, TTS, interruption |
| [Configuration and operations](Configuration-and-Operations.md) | Docker, env ownership, startup, troubleshooting, recovery |
| [Security and testing](Security-and-Testing.md) | Trust boundaries, access policy, credentials, tests, production requirements |
| [Development roadmap](Roadmap.md) | Ordered milestones, dependencies, release acceptance criteria |
| [Observability and tracing](Observability-and-Tracing.md) | OpenTelemetry, Collector, Jaeger, API and agent traces, privacy |
| [Super admin and user management](Super-Admin-and-User-Management.md) | Roles, privileged actions, audit, user dashboard, trace access |
| [Usage metering and reporting](Usage-Metering-and-Reporting.md) | Calls, STT/TTS time, LLM tokens, tool calls, attribution, date selection |

For a first run, follow [the complete Docker setup guide](../../setup.md). For an overview, see [README](../../README.md).

## What runs today

HelloBuddy is a responsive web application. React provides the interface; Firebase handles identity; FastAPI handles application authorization and persistence; Atlas stores application records. LiveKit handles audio, video, and screen sharing. A separate worker connects Deepgram speech services to the API's NVIDIA/Tavily assistant pipeline.

Compose runs frontend, backend, LiveKit, voice agent and Jaeger. Atlas and Firebase are external. Langfuse export is optional.

## Reporting

Super admins can inspect [usage](Usage-Metering-and-Reporting.md) and [traces](Observability-and-Tracing.md). See the [roadmap](Roadmap.md) for remaining work.

## Terminology

- **Meeting:** one application room, identified by `meetingId`; not the same as a user's join attempt.
- **Participant session:** one LiveKit participant SID. A reconnect may produce another SID.
- **Agent session:** one activation of Buddy in a meeting, identified by `agentSessionId`.
- **Turn:** one user request and its assistant response. A turn can invoke multiple providers or retries.
- **Provider operation:** a model request, recognition stream segment, synthesis request, or tool invocation.
- **Trace:** diagnostic spans explaining execution. It is not a billing record.
- **Usage event:** stored operational measurement with explicit units and attribution.
- **Super admin:** allowlisted platform role, distinct from a meeting host and from an Atlas administrator.

## Maintaining this wiki

When changing a route, update the API page. When changing persistence, update the data-model page and its migration implications. When shipping a roadmap feature, move its verified behavior into the current documentation and leave unfinished requirements explicitly proposed. Keep credentials and real user data out of examples.
