# Configuration and operations

[Wiki home](Home.md) · **Status: Current**

## First-time setup

Use [setup.md](../../setup.md) as the executable installation guide. It covers Docker Desktop/Linux containers, Python setup, Firebase provider setup and service-account JSON, Atlas access, all env values, model download, startup, and two-browser checks. This page explains operational ownership and diagnostics rather than duplicating every credential step.

## Configuration ownership

| Location | Owner and scope |
| --- | --- |
| Root `.env` | Compose interpolation: LiveKit version/key/secret, node IP, internal service token, Firebase host-file path |
| `backend/.env` | Atlas, Firebase project, container URLs, provider/model configuration and behavior settings |
| `frontend/.env` | Public browser endpoints and Firebase web configuration |
| `secrets/firebase-admin.json` | Private server identity mounted read-only into backend |
| LiveKit YAML | Local media ports, room policy, logging and webhook configuration |

Compose explicitly overrides backend/worker LiveKit and internal credentials using root values. Changing only duplicate fields in `backend/.env` does not change those injected values. `VITE_*` values are browser-visible. `APP_ENV=production` affects API safety checks and docs visibility; it does not turn the frontend Docker image into a production server.

The LiveKit webhook key identifier must match `LIVEKIT_API_KEY`. The example uses `devkey` as the identifier; the separately generated secret provides authentication. Internal service and LiveKit secrets each need at least 32 characters.

## Startup ordering and health

LiveKit starts first. The backend initializes Firebase, validates secrets, pings Atlas, creates indexes, and starts reconciliation. Its readiness check pings Atlas and calls LiveKit. Frontend and worker wait for backend health. The worker's internal HTTP health port is not published to the host.

Health checks do not prove real Firebase login, billable provider inference, microphone permissions, TURN reachability, or wake accuracy. Validate those through the manual workflow.

```powershell
Set-Location E:\PROJECTS\videochat
docker compose config --quiet
docker compose up --build --wait --wait-timeout 600
docker compose ps
Invoke-RestMethod http://localhost:8000/api/v1/ready
```

## Diagnosing a failure

Start with the failing service and the first error, not the final dependency-unhealthy message.

```powershell
docker compose logs --tail 100 backend livekit agent frontend jaeger
docker compose logs -f backend agent
```

| Symptom | Investigation order |
| --- | --- |
| Backend fails before listening | Secret lengths → Admin JSON/mount → Atlas URI/access/collection types |
| Ready returns 503 | Atlas connectivity → LiveKit service/address/credentials |
| Login works but socket fails | Exact browser origin → ticket issuance → recorded participation/webhooks |
| Room joins without audio | Browser devices → mute state → LiveKit media ports/address → public TURN configuration |
| Voice activation fails | Keys/models → worker registration → internal secret → session lifecycle |
| Agent stays stale | Worker heartbeat/errors → API reconciliation → resource cleanup |
| History inconsistent | Participant events → reconciliation → incomplete intervals, not token issuance alone |

Do not share plain Compose configuration output, environment dumps, tokens, or unredacted logs. API access logs are disabled, but an external proxy may still log socket query strings.

## Updating and recovery

Recreate containers after env changes; a restart alone does not necessarily update container configuration. Rebuild after source or wake-model changes.

```powershell
docker compose up --build --force-recreate --wait --wait-timeout 600
docker compose down
```

The second command stops/removes local containers, not Atlas data. Container recreation does not constitute a database backup. Before production migrations, take an appropriate Atlas backup, test restoration in isolation, and verify application/index compatibility. Restoring only messages without their meetings and participant records can make data inaccessible.

## Production preparation

Serve a static frontend build through HTTPS with SPA fallback. Keep API and internal worker routes private behind a proxy. Configure WSS signaling, LiveKit public media routing, firewall rules and TURN. Set exact public URLs and Firebase authorized domains. Run one API process until shared socket/context infrastructure exists.

Introduce production secrets separately from local ones, least-privilege Atlas access, retention rules, monitoring, provider budget limits, and backup procedures. Keep Jaeger private. See [tracing](Observability-and-Tracing.md) and [setup](../../setup.md#admin-and-tracing).
