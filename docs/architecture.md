# System architecture

The Windows development host and intended CM5 wearable are distinct deployment environments. Logical modules are wake detection, turn management, speech recognition, orchestration, model runtime, memory, authorized tools, speech synthesis and companion UI.

```mermaid
sequenceDiagram
 participant U as User
 participant V as Voice frontend
 participant O as Orchestrator
 participant M as Memory
 participant L as Local model
 participant T as Speech output
 U->>V: Hey Ophelia + request
 V->>O: Transcription
 O->>M: Scoped retrieval
 M-->>O: Context
 O->>L: Request
 L-->>O: Streamed response
 O->>T: Current turn audio
 U->>V: Interruption
 V->>O: Cancel previous turn
 O->>T: Stop stale playback
```

## Deployment options

- Watch-side inference: benchmark compute, RAM, battery and thermal limits.
- Paired local host: wearable handles interaction while trusted host handles heavier inference.
- Optional external services: explicit consent, encrypted transport and graceful degradation.

These are design options, not three completed deployments.

## Reliability contracts

Use turn identifiers to reject stale events; bounded timeouts and retries; atomic persistence; least-privilege tools; authenticated pairing; and recoverable configuration. Verify end-to-end behavior on real hardware before production claims.
