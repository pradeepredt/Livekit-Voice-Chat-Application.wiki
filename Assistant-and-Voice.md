# Assistant and voice pipeline

[Wiki home](Home.md) · **Status: Current**

## Text and voice share orchestration

`agent/assistant.py` coordinates model responses and optional search. It keeps the last 16 messages (approximately eight user/assistant exchanges) in a per-meeting deque and serializes requests with a per-meeting lock. Context is held in memory, not reconstructed from the complete chat transcript. Restarting the API or finishing the meeting clears it.

Text chat recognizes `@hellobuddy` with word-boundary rules. A mention is persisted first, then a background response task runs with a timeout. The answer is stored with a reply reference and source links. Failed AI responses produce a transient error rather than inventing a successful stored answer.

## Local wake recognition

`setup.py` downloads the pretrained `vosk-model-small-en-us-0.15`, verifies its SHA-256, and packages it for browser loading. `WakeWordDetector.tsx` uses a grammar containing `hello buddy` and an unknown-word option. Both partial and final recognizer results can trigger the callback.

Recognition reads a live microphone track only while the detector is enabled. It is not custom model training, a system-wide wake service, or background listening after the page closes. Browser UI controls and the API cooldown handle repeated detections. False positives/negatives remain possible.

## Voice activation lifecycle

1. A member requests activation with trigger `manual` or `wake_word`.
2. The API checks provider/internal configuration and applicable limits.
3. An atomic meeting update reserves a fresh agent-session ID and marks dispatching.
4. An `agent_sessions` document records who activated it and when.
5. The API requests LiveKit dispatch with meeting/session metadata.
6. The worker accepts with identity `buddy:<session-id>`, reports joining, and connects.
7. The worker subscribes to user microphone tracks only and publishes its response audio track.
8. Heartbeats update state; idle timeout, dismissal, errors, or room completion stop the session.

Activating Buddy does not mean only the activating user can speak. It is a shared meeting assistant. Usage follows the speaker or chat sender. The shared greeting is excluded.

## Recognition and turn scheduling

Each participant microphone gets a Deepgram Flux recognition stream at 16 kHz mono. Audio frames are forwarded to that stream. Speech-start events interrupt the current output; final transcripts enqueue turns with the participant's LiveKit identity. Near-duplicate transcripts from the same identity within 1.5 seconds are suppressed.

The worker currently uses an in-memory queue. It does not write a durable queue or exactly-once turn log. The greeting is a synthetic initial turn without a participant identity. The default idle timeout is 120 seconds, with a heartbeat every ten seconds.

## Model and tool execution

The NVIDIA adapter uses an OpenAI-compatible streaming client, a configured model and maximum output setting, a 20-second timeout, and one SDK retry. The first model step may request `search_web`; a second model step uses its result. The current orchestration supports one selected tool call in this two-step flow, not an unlimited autonomous tool loop.

The adapter requests streaming usage and checks chunks even when they contain no choices. It records missing usage separately from known token totals.

Tavily search is limited to short public-keyword queries; basic filtering rejects several obvious identifiers, URLs, and long numeric sequences. Results are reduced to safe HTTP(S) links and cleaned snippets. These checks and the prompt reduce accidental disclosure but cannot guarantee confidentiality against all prompt manipulation or sensitive search terms.

## Synthesis and interruption

The API streams text fragments as NDJSON to the worker. The worker groups them at sentence/length boundaries, strips markup/URLs for speech, and feeds Deepgram Aura. Audio is published at 24 kHz. Speech onset cancels the current response task and clears queued playback audio. A generated response may therefore be only partially heard.

“Goodbye Buddy” and “Buddy, stop listening” stop the session. The host can also dismiss through the API. Worker cleanup cancels tasks, closes speech/audio resources, disconnects, and reports inactive/error where possible.

## Existing visibility

There are structured startup/failure logs and a first-audio-frame timing log. Its measurement starts from the queued turn timestamp; it is not automatically the listener's end-to-end audible latency. Browser playback, network jitter, and endpointing affect user-perceived latency.

[Tracing](Observability-and-Tracing.md) and [metering](Usage-Metering-and-Reporting.md) cover the custom pipeline. Trace retention and Atlas reporting are independent.

## Important failure tests

Test overlapping speakers, cancel-before-first-audio, cancel-after-partial-audio, participant disconnect, room end during inference, failed tool response, provider timeout/retry, worker crash, and duplicate activation. Verify that errors release resources and do not leave a stuck speaking indicator or duplicate worker.

Sources: [worker](../../backend/agent/worker.py), [recognition](../../backend/agent/voice/participant_audio.py), [turn manager](../../backend/agent/voice/turn_manager.py), [orchestration](../../backend/agent/assistant.py), [NVIDIA adapter](../../backend/agent/providers/nvidia_nim.py).
