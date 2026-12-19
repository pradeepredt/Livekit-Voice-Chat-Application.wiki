# Frontend and user flows

[Wiki home](Home.md) · **Status: Current**

## Pages and navigation

| Area | Entry point | Responsibility |
| --- | --- | --- |
| Authentication | `LoginPage.tsx` | Login, registration, Google popup, password reset and verification actions |
| Dashboard | `DashboardPage.tsx` | Create/join entry points and shared navigation |
| Pre-join | `PreJoinPage.tsx` | Invitation resolution and device preview before entering |
| Meeting | `MeetingPage.tsx` | LiveKit room, controls, chat and Buddy controls |
| History | `HistoryPage.tsx` | Past/current meeting summaries and saved details |
| Root | `App.tsx` | Firebase observer, profile synchronization, protected navigation |

The application preserves an invitation path in session storage when sign-in is needed. The path is validated before navigation. Meeting and pre-join code is lazy-loaded. There is no native Android/iOS project, installable app workflow, or background mobile listening service.

## State ownership

- Firebase SDK owns the sign-in session and ID-token retrieval.
- TanStack Query caches API state such as the current profile.
- Zustand handles meeting UI state.
- LiveKit components expose media tracks and participant state.
- `useEvents` maintains live chat messages, socket status, pending sends, errors, and typing indicators.
- Vosk model loading is shared within the browser module; each detector owns its audio processing lifecycle.

Signing out clears the query cache. UI state is not an authorization boundary: the backend always checks identity and meeting access.

## A normal meeting

1. Sign in and synchronize the profile.
2. Create a meeting or open an invitation.
3. Choose devices and join. Browser permission prompts are controlled by the browser/OS.
4. Enable video/audio and optionally share the screen. Camera and screen sharing are distinct media sources.
5. Open chat and send messages. An acknowledgement means a message was saved, not that every participant has read it.
6. Leave your own session, or use the host-only action to end the room for everyone.
7. Open History to review persisted text chat and meeting details.

Email verification messages are supported, but verified email is not a server prerequisite for joining. Read receipts and waiting-room approvals remain future work.

## Chat recovery

The client deduplicates by `messageId` and sorts by timestamp. It obtains a fresh ticket on each connection, retrieves missed messages, and resubmits pending messages using the same `clientId`. Retry delays grow exponentially up to eight seconds. Older pages are loaded using a message cursor.

Messages typed while disconnected live only in the current component's memory. A page reload can discard unsent text. A future durable outbox should explicitly address local-device privacy and account switching.

## Buddy interaction

Typing `@hellobuddy` invokes a text response without joining a voice participant. Manual activation dispatches a voice participant. Wake recognition is an opt-in convenience that triggers the same server activation path.

The detector requires a live, enabled microphone track and a loaded `/english.tar.gz` model. A missing model falls back to the Buddy button. Detection runs locally, but the microphone may already be shared with the meeting through LiveKit. Once Buddy joins, its subscribed microphone streams are sent to Deepgram.

Wait for the assistant greeting before asking a question. Speech interrupts playback; dismissal phrases stop the session. The UI shows state such as dispatching, joining, listening, thinking, searching, and speaking.

## Rendering and browser constraints

Chat content is rendered as text rather than injected HTML. Source links accept HTTP(S), open a new tab, and include `noopener noreferrer`. Browser microphone, camera, and screen permissions still apply on every supported device. Public hosting needs a secure context; localhost is suitable for local testing.

Responsive layout does not imply identical media features across all browsers. Test actual target devices for screen sharing, audio output selection, autoplay policies, reconnection, and Vosk performance. The wake model and recognition runtime are relatively large downloads and should be cached appropriately in a production static deployment.

## Admin navigation

The profile sync response supplies `isAdmin`. Authorized users see the [Admin dashboard](Super-Admin-and-User-Management.md) at `/admin`. The API independently checks the UID on every admin route.

Sources: [frontend source](../../frontend/src), [API client](../../frontend/src/services/api.ts), [socket client](../../frontend/src/services/websocket.ts), [wake detector](../../frontend/src/components/meeting/WakeWordDetector.tsx).
