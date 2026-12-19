# Security and testing

[Wiki home](Home.md) · **Status: Current, with explicit future recommendations**

## Trust boundaries

Browser inputs are untrusted. Firebase tokens establish identity; server-side membership and host checks establish access. A signed LiveKit event is trusted only after signature/body verification and room correlation. The internal worker token authorizes a service, while meeting/session checks constrain the operation it can perform.

The current shared internal token is not a replacement for network isolation. Production should block internal endpoints from the public proxy. The API checks Firebase UIDs against the server allowlist. Admin status in the browser only controls navigation.

## Implemented controls

- Firebase ID-token validation includes revocation checking on authenticated HTTP requests.
- History/messages require host ownership or recorded participation; ending and API dismissal require host ownership.
- Chat tickets are single-use, expire after 30 seconds, and require the configured exact origin.
- LiveKit tokens are short-lived and room-scoped; sender identity is server-derived.
- Request models reject unexpected fields and restrict size/format.
- Common mutation paths have application rate limits; chat sends are idempotent.
- API responses use no-store, nosniff, and no-referrer headers.
- Production mode hides Swagger/OpenAPI and checks HTTPS/WSS public URL schemes.
- Compose publishes only loopback ports and bounds WebSocket payload size.
- Git and Docker exclusions cover env files, common private keys, service accounts, and local artifacts; backend images exclude test authentication fixtures.

## Known policy and deployment limits

Invitation holders with a valid account may join; there is no waiting room or organization restriction. Email verification is optional. Prior participants retain history access. Revoking a Firebase token does not immediately disconnect an already-open socket/media session. Frontend hiding is never permission enforcement.

Application rate limits do not protect every unauthenticated handshake/read path from denial of service. Add edge limits and resource budgets. The local frontend is Vite development mode, not a public production server. There is no claim of server-blind end-to-end media encryption.

AI requests and search are external data disclosures. Never assume prompts alone guarantee search privacy. Do not log raw speech, prompts, chats, access tokens, room tokens, connection strings, or service-account keys. Application traces export metadata only.

## Secrets workflow

Commit `.env.example`, not actual `.env` files. Keep model downloads, training data, recordings, and build output ignored. Review the staged file list and diff before pushing. Ignore rules do not remove secrets already in history. A published private credential must be revoked/rotated; deleting it is not sufficient.

Firebase web config is public client configuration; it does not authorize backend access. Atlas credentials, Firebase Admin private keys, provider keys, LiveKit secret, and internal token are private. Use an Atlas account scoped to the application database, not an administrator.

## Local verification

```powershell
npm.cmd ci --prefix frontend
npm.cmd run lint --prefix frontend
npm.cmd run build --prefix frontend
uv sync --project backend --frozen
Set-Location backend
uv run ruff check app agent tests
uv run pyright
uv run python -m pytest -q
```

Unit fixtures select an isolated database configuration. Security tests check anonymous-route rejection, membership/host separation, revoked-token handling, unsigned-webhook rejection, and insecure production URLs. These checks are not a complete external penetration test.

Integration tests require explicit `RUN_INTEGRATION=true`, separate test MongoDB/LiveKit services, and dedicated test credentials. Inspect the fixtures before enabling them. Never set test identity overrides against production or expose `tests.browser_server`. Browser tests use synthetic devices; real media and real provider behavior still need manual checks.

`tests/provider_smoke.py` calls real providers and may cost money. Run deliberately with appropriate test-account limits. Dependency audit results are time-sensitive and should be rerun before release.

## Admin checks

[Admin tests](../../backend/tests/test_admin.py) cover exact UID matching, protected accounts, overlapping attendance, audio retry IDs, token-only chunks and trace context. Real account changes and external provider exports require separate verification.

## Future test gates

Tracing must redact secrets even on provider exceptions and preserve context across concurrent turns. Admin tests must exercise direct API calls by ordinary users, role revocation, last-admin protection, and export permissions. Usage tests must prove deduplication, crash recovery, timezone correctness, attribution, unknown-usage handling, and invariance under trace sampling. See the [roadmap](Roadmap.md).
