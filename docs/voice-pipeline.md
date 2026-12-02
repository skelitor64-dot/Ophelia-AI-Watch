# Voice interaction

The intended interaction begins with “Hey Ophelia” via OpenWakeWord, followed by audio capture, Faster-Whisper transcription, orchestration, streamed inference and Piper speech output. A silence threshold around 0.8 seconds has been explored; tune it against representative speech.

```mermaid
stateDiagram-v2
 [*] --> Idle
 Idle --> Listening: Wake phrase
 Listening --> Processing: End of speech
 Processing --> Speaking: Response
 Speaking --> Listening: Barge-in
 Speaking --> Idle: Complete
 Processing --> Idle: Error
 Listening --> Idle: Cancel
```

## Failure modes and acceptance tests

| Failure | Control / test |
|---|---|
| Stale audio | Reject chunks with obsolete turn IDs |
| Overlapping playback | Cancel synthesis and flush queues |
| Premature endpoint | Test natural pauses and noisy environments |
| Missing voice files | Startup validation and actionable diagnostics |
| Device disconnect | Reconnect and recover without restarting entire app |

Piper is the local TTS direction; optional cloud synthesis has been explored. Audio reliability after file transfers is a known development concern. No latency or recognition accuracy benchmark is claimed.
