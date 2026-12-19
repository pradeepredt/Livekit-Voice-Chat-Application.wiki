# Data model

[Wiki home](Home.md) · **Status: Current**

## Storage conventions

Atlas is the application's durable store. `MONGODB_DATABASE` selects a dedicated database. All application collections are regular collections, not time-series collections. Startup creates indexes; it does not migrate incompatible existing schemas. Reusing a time-series `users` collection prevents unique-index creation and startup.

UTC-aware datetimes represent application times. UUID-style strings identify meetings, messages, and agent sessions; Firebase supplies user IDs and LiveKit supplies room/participant SIDs. Normal public queries exclude MongoDB `_id`. Message paging uses the internal `_id` as a timestamp tie-breaker without exposing it as the public cursor.

## Collection catalog

| Collection | Important fields | Purpose/lifecycle |
| --- | --- | --- |
| `users` | firebaseUid, displayName, email, emailVerified, photoURL, authProvider, createdAt, updatedAt, lastLoginAt | Profile synchronized from verified Firebase tokens; display name editable |
| `meetings` | meetingId, meetingCode, roomName, roomSid, hostUid, hostName, title, status, createdAt, startedAt, endedAt, durationSeconds | Room lifecycle and history |
| `meeting_participants` | meetingId, userId, sid, displayName, role, photoURL, joinedAt, leftAt, durationSeconds, tracks | One participation record per room/SID; tracks are presence metadata |
| `messages` | messageId, meetingId, senderId, senderName, senderType, clientId, content, createdAt, mentions, replyTo, sources | Persistent group chat and AI text replies |
| `agent_sessions` | agentSessionId, meetingId, triggeredBy, triggerType, startedAt, endedAt, status, dispatchId, webSearchCount | Voice activation lifecycle and limited search statistics |
| `tickets` | `_id` ticket, uid, mid, expires | Single-use chat admission; TTL cleanup |
| `events` | `_id` webhook event ID, expires | Processed webhook deduplication marker; two-day expiration |
| `limits` | `_id` key/bucket, hits, expires | Fixed-window application rate counters |

Meeting documents also hold counters and current assistant state: `participantCount`, `messageCount`, `agentUsed`, `agentState`, `agentSessionId`, `activatedAt`, and `agentUpdatedAt`. These are not per-user provider consumption measurements.

| Additional collection | Stored data |
| --- | --- |
| `usage_events` | User, meeting, channel, time, trace reference and speech, model or tool measurements. Indexed by UID and descending time |
| `usage_meta` | First tracking startup timestamp under ID `start` |
| `admin_audit` | Actor, time, action and relevant target, reason or query filters. Indexed by descending time |

These collections have no application TTL. Limit access to audit reasons and account identifiers.

## Indexes

| Collection | Index intent |
| --- | --- |
| users | Unique Firebase UID |
| meetings | Separate unique meeting ID, room name, and invitation code; host + creation time |
| meeting_participants | User + join time; meeting + user; unique meeting + participant SID |
| messages | Unique message ID; meeting + creation time + `_id`; unique meeting + sender + client ID |
| agent_sessions | Unique agent-session ID; meeting + session start |
| tickets/events/limits | TTL on `expires` |

TTL cleanup is asynchronous. Ticket validation explicitly checks expiry rather than relying on physical deletion. The unique message idempotency index prevents duplicate saved sends after retry.

## Lifecycle details

Meeting states progress through `creating`, `active`, `ending`, and `ended`. A failed media-room creation removes its provisional record. Ending closes the media room when appropriate, finalizes participant intervals, deactivates Buddy, computes duration, broadcasts completion, and clears in-memory assistant context.

Participant events may arrive late or out of order. A leave can create a partial placeholder before join data arrives. Reconciliation obtains actual LiveKit participants and repairs intervals. Reports must tolerate incomplete rows rather than treating every row as a completed session.

`participantCount` counts distinct known participant users, not simultaneous attendance. `messageCount` includes stored assistant messages. `webSearchCount` in agent sessions is updated by the voice endpoint after successful answers with sources; it omits general chat searches and does not represent all tool attempts or provider retries.

## Persistence and retention

Messages and meeting records survive container recreation. API context and pending browser sends do not. `docker compose down` does not delete Atlas data. There is no implemented automatic retention policy for profiles, meetings, chat, or agent sessions and no admin data-deletion workflow.

No audio/video recordings or durable voice transcripts are stored by the app. Provider processing is separate. Backup/restore and deletion policies must account for identities, participant rows, messages, and session records together; deleting only `users` leaves other linked records.

## What historical data can support

Existing records can help derive meetings hosted, meetings actually joined, participant intervals, and activations. Incomplete webhook history can reduce accuracy. A host creating a room does not prove that the host joined. Reconnect rows must not each count as a new call.

[Usage reports](Usage-Metering-and-Reporting.md) draw AI measurements from events recorded since tracking began. Earlier AI usage cannot be reliably reconstructed.

## Future schema changes

Use reviewed, repeatable migrations for new fields/indexes. Check duplicate/null values before adding uniqueness, deploy compatible readers before writers, and preserve rollback compatibility. Backfills should be resumable and tagged with their derivation/quality. Never run tests against the real Atlas database.

Source: [database initialization](../../backend/app/core/database.py), [meeting service](../../backend/app/services/meeting_service.py), [chat service](../../backend/app/services/chat_service.py).
