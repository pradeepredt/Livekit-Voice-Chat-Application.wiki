# Super admin and user management

[Wiki home](Home.md) · **Current implementation**

Set `SUPER_ADMIN_UIDS` in the backend environment to a comma-separated list of exact Firebase UIDs. Empty denies access. Recreate the backend after editing and refresh the browser. Use [setup](../../setup.md#admin-and-tracing) for instructions.

The dashboard has Users and Traces tabs. Search synced profiles, select one user, inspect [date-filtered usage](Usage-Metering-and-Reporting.md), or follow an available trace. Account status comes from Firebase. Enabling or disabling requires confirmation and a reason. The API protects admins and requests refresh-token revocation when disabling. Existing calls and sockets can continue.

Atlas audit records cover usage and trace reads plus requested, completed or failed account changes. Directory searches and denied requests do not have dedicated audit records. The [API catalog](API-and-Realtime.md) lists deployed contracts.

---

## Extended design proposal

The following design includes future capabilities. Use the current implementation above for setup and supported behavior.

## Product scope

Add a protected administration area where authorized operators can manage accounts and inspect user activity/consumption over a selected period. It should answer who used the service, which meetings they actually joined, how much speech/model/tool capacity they consumed, and where a failed execution spent time.

Meeting hosts are not platform administrators. A user's `displayName`, email address, client request, or membership of a room must never grant an admin role. Atlas administrative privileges are also unrelated to application roles.

## Proposed roles and permission model

| Role | Permissions |
| --- | --- |
| User | Existing meeting features; optionally own usage summary in a later phase |
| Super admin | User directory, cross-user usage reports, safe trace access, audited account actions |
| Service identity | Only narrowly scoped worker metering/status operations; no admin dashboard access |

Start with one explicit privileged role and action-level permission checks (`users.read`, `users.manage`, `usage.read_all`, `usage.export`, `traces.read`, `roles.manage`) so a future read-only support role does not need a rewrite. Deny by default.

Use a protected server-managed role store keyed by Firebase UID. Firebase custom claims may provide a UI hint, but the API should re-check authoritative current role/status for privileged operations so stale claims do not preserve revoked privileges. Never allow the generic profile PATCH endpoint to set roles.

Bootstrap the first super admin with a controlled operator command targeting an exact Firebase UID. Do not ship default credentials, auto-promote the first registrant, or accept an email supplied from the browser as proof. Audit grants/revocations and prevent accidentally disabling/removing the last active super admin. Require stronger authentication/recent reauthentication for sensitive actions; design MFA with the selected Firebase capabilities at implementation time.

## Proposed screens

### Overview

Selected-period active users, unique meetings, participant time, AI turns, STT/TTS consumption, input/output tokens, tool calls, failure rates, and data completeness. Label every card with its unit and counting rule. Separate meetings hosted from meetings attended and separate successful tool calls from attempts.

### User directory

Search display name/email/UID on authorized endpoints; filter account status, role, creation date, and last activity. Columns: identity, status, role, last activity, calls attended, hosted meetings, STT minutes, TTS minutes, tokens, tool calls, and usage quality. Provide server-side sorting, pagination, and stable row identifiers.

Use bounded queries and avoid fetching every profile into the browser. Account lookup contains personal data and must be excluded from generic traces/log payloads.

### User detail

Show a profile tab, usage charts, per-meeting breakdown, agent turns, provider/model breakdown, tool outcomes, audit history, and eligible trace links. Display measurement coverage start, timezone, `asOf`, and reconciliation status. Unknown historical usage must read “Not measured,” not zero.

### Trace explorer

Expose safe execution timelines and links from a specific turn or usage record. This is a diagnostic view separate from usage aggregation. See [tracing design](Observability-and-Tracing.md).

### Management actions

Proposed actions: disable/enable account access, revoke sessions, grant/revoke admin permission, set usage limits, and schedule a data-deletion/export workflow. Each action needs a reason, actor identity, target UID, idempotency key, validation, confirmation appropriate to impact, and an auditable result.

Disabling requires more than a UI flag: update Firebase account status and server-side access status, deny new tokens/tickets/actions, disconnect known sockets/media participants, stop affected AI work where policy requires, and reconcile failures. Current revocation alone does not close existing sessions. Avoid deleting historical usage just because an account is disabled.

## Proposed API contracts

This proposed expansion includes existing and future `/api/v1/admin` routes, require current verified super-admin authorization, and return no-store responses.

| Method/path | Purpose |
| --- | --- |
| GET `/users` | Bounded searchable, filtered user directory |
| GET `/users/{uid}` | Profile/status/role summary |
| GET `/users/{uid}/usage` | Per-user aggregate for an explicit date/timezone range |
| GET `/users/{uid}/usage/events` | Cursor-paginated detailed usage records |
| GET `/usage` | Cross-user summary and ranking |
| POST `/users/{uid}/actions` | Typed enable/disable/revoke/limit operation; reason/idempotency required |
| POST `/users/{uid}/role-changes` | Separately authorized role grant/revoke |
| GET `/traces` / `/traces/{traceId}` | Sanitized authorized trace queries |
| POST `/exports` | Audited asynchronous usage export |
| GET `/audit-events` | Restricted audit lookup |

Do not implement arbitrary Mongo filters or unrestricted Jaeger query forwarding. Enumerate sort fields/filters and limit page sizes, ranges, export size, and concurrency. Reject malformed dates and unknown timezones.

## Audit and data protection

Propose an `admin_audit_events` collection with event ID, actor UID, action, target reference, timestamp, outcome, reason, safe changed-field summary, request/trace correlation, and version. Keep secrets, full profile snapshots, and transcript content out of audit payloads. Restrict write paths; append corrections rather than rewriting audit history.

Audit successful and denied privileged actions, role changes, trace inspection, and exports. Admin access to personal data should have retention and access-review policies. Apply CSV formula-injection protection to exports and deliver files through expiring authorized download endpoints rather than public permanent links.

## Date selector behavior

Offer Today, Yesterday, Last 7 days, Last 30 days, Last 90 days, and a custom date range plus timezone. Default to the admin's chosen timezone, visibly labeled. Define whether presets include the current partial day; the proposed rule is inclusive calendar dates ending today, not a hidden rolling-hour window. Provide an explicit rolling-hours mode separately if needed.

The [metering page](Usage-Metering-and-Reporting.md) defines UTC conversion, interval splitting, counting rules, aggregation, and examples. Every export should include those filter semantics and a measurement-quality column.

## Acceptance criteria

- Direct API calls from ordinary users return 403 even if the UI is bypassed.
- Revoked/disabled admins lose access promptly; stale token claims cannot restore it.
- Last-admin safeguards and concurrent role-change tests pass.
- Every management operation and export is attributable and retry-safe.
- Reports distinguish unknown/estimated/exact usage and explain attribution.
- Cross-user trace links are available only through authorized paths.
- Disabling a user is tested against active media, sockets, and in-flight AI, not only the next page load.
