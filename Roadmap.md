# Remaining development work

[Wiki home](Home.md)

| Area | Next improvement | Acceptance check |
| --- | --- | --- |
| Tracing | Persistent Jaeger storage and configurable retention | Restart the service and retrieve an unexpired trace |
| Usage | Durable retry queue and reconciliation | Recover from worker termination without losing or duplicating measurements |
| Reporting | Daily charts, account comparisons and authorized exports | UI and export agree across timezone boundaries |
| Accounts | Disconnect active sessions on disable | Verify active sockets and media stop and cannot reconnect |
| Audit | Restricted audit viewer and access review | Ordinary accounts cannot retrieve admin records |

The [current dashboard](Super-Admin-and-User-Management.md) and [trace integration](Observability-and-Tracing.md) already work independently of these extensions.
