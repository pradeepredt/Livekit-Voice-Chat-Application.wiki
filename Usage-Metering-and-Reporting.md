# Usage metering and reporting

[Wiki home](Home.md) · [Admin dashboard](Super-Admin-and-User-Management.md)

Choose a synced account in Admin → Users. Today and the last 7, 30 or 90 calendar days include today. Custom dates include both selected days in the browser timezone. The client sends midnight on the first day and midnight after the final day as UTC instants. The server caps the end at the current time and rejects ranges exceeding 367 days.

| Measure | Counting rule |
| --- | --- |
| Calls attended | Distinct meeting IDs with positive participation inside the range |
| Hosted | Rooms created by the user during the range, excluding provisional rooms |
| Time in calls | Clip participant intervals to the range and merge overlaps within each meeting |
| STT | Microphone samples submitted to recognition divided by sample rate, including any submitted silence |
| TTS | Generated reply frames attributed to the speaker, excluding shared greetings. Playback may be interrupted |
| Model requests | Recorded model stream operations, including follow-up inference after search |
| Tokens | Sum available input and output values separately. Missing reports increment the unknown counter |
| Tools | Search execution attempts in chat and voice, including failures |

For example, joining a room from 10:00 to 10:10 and reconnecting from 10:08 to 10:15 counts as one call and 15 minutes. Creating a room without joining adds one hosted room and zero attendance.

The worker sends speech batches at approximately 15 seconds and on stream close. Each batch belongs to its reporting timestamp, so a batch crossing midnight can fall entirely on the next day. Retries reuse an event ID. The API stores model and tool events asynchronously. Failed delivery or process termination can leave gaps. These measurements do not establish provider charges.

The API shows the 30 latest events alongside period totals. The user who triggered a voice session may differ from the speaker who consumes inference. Prior participation records support older call reports. AI coverage begins at the tracking start in Atlas. Jaeger restarts can remove linked traces without changing the totals.
