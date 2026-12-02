# Ophelia AI Watch

**A privacy-focused, voice-first wearable AI assistant combining local language models, voice interaction, persistent memory, autonomous workflows, and custom wearable hardware.**

![Status](https://img.shields.io/badge/status-research%20%26%20prototype-orange) ![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20CM5-blue) ![Source](https://img.shields.io/badge/application%20source-private-lightgrey)

> **Portfolio showcase:** This repository documents the Ophelia AI Watch project exclusively. Application source code, private data, credentials and model assets are not distributed here.

## Project vision

Ophelia is designed to make personal AI accessible through natural voice interaction, persistent context and a wearable interface. Development begins on Windows, with a custom Raspberry Pi Compute Module 5 wearable as the hardware target. The project explores local-first inference, responsive audio, safe automation and maintainable software.

## Technical stack

| Subsystem | Technology | Development status |
|---|---|---|
| Wake word | OpenWakeWord — “Hey Ophelia” | Prototype integration |
| Speech recognition | Faster-Whisper | Prototype integration |
| Model runtime | Ollama; Qwen-family models | Desktop development |
| Speech synthesis | Piper; optional cloud TTS explored | Prototype; reliability validation pending |
| Memory | SQLite, embedding retrieval | Prototype design |
| Companion API | Python / FastAPI | Desktop prototype |
| Companion interface | React / Vite; Qt watch UI | Interface prototypes |
| Wearable compute | Raspberry Pi CM5, 16 GB RAM, 64 GB eMMC target | Hardware design |
| Enclosure | Curved CAD concept, side vents, strap lugs | Mechanical prototype design |
| Learning and maintenance | Failure registry, patch validation, backups | Experimental |

Status reflects owner-reported development history, not a fresh independent audit. No production-ready wearable or measured performance is claimed.

## System architecture

```mermaid
flowchart TD
 U[User speech] --> W[Wake-word detection]
 W --> S[Speech recognition]
 S --> O[Assistant orchestration]
 O <--> M[Persistent memory]
 O <--> L[Local LLM runtime]
 O --> A[Authorized workflows]
 O --> T[Speech synthesis]
 T --> P[Speaker]
 D[Desktop command center] <--> O
```

The diagram represents logical component boundaries, not a verified finished hardware deployment.

## Engineering highlights

- **Voice-first interaction:** wake phrase, streaming responses, barge-in, cancellation and prevention of stale playback.
- **Local inference:** development experiments with `qwen3.5:4b`, `qwen3.5:9b` and `embeddinggemma` through Ollama. Watch-side performance remains to be measured.
- **Context continuity:** short- and long-term memory, scoped retrieval and user-controlled persistence.
- **Agent workflows:** experimental failure tracking, candidate patches, validation, backups and regression checks. Unattended self-modification is not a production claim.
- **Companion interface:** FastAPI service, React/Vite command center and Qt watch UI concept.
- **Wearable design:** curved enclosure, wide display opening, ventilation, side controls, 22 mm strap and heart-rate sensor clearance.

## Documentation

| Document | Focus |
|---|---|
| [System architecture](docs/architecture.md) | Components, data flow and deployment boundaries |
| [Hardware design](docs/hardware.md) | Compute, enclosure, power and thermal constraints |
| [Voice pipeline](docs/voice-pipeline.md) | Wake word, STT, TTS and interruption |
| [Memory system](docs/memory-system.md) | Persistence, retrieval and privacy |
| [Autonomous learning](docs/autonomous-learning.md) | Guarded improvement and rollback |
| [Desktop integration](docs/desktop-integration.md) | Windows services and UI |
| [Installation boundaries](docs/installation.md) | Private implementation and release requirements |
| [Roadmap](ROADMAP.md) | Milestones and acceptance gates |
| [Security](SECURITY.md) | Security and publication policy |
| [Changelog](CHANGELOG.md) | Documentation history |

## Current engineering challenges

Audio recovery after environment changes, wearable battery and thermal feasibility, inference latency, secure device pairing, and safe automation remain important validation areas.

## Gallery

Sanitized screenshots, CAD renders and measured test results will be added when available. No concept image is presented as a completed device.

## Project owner

[skelitor64-dot](https://github.com/skelitor64-dot) — independent developer and project owner.

This repository demonstrates AI systems integration, embedded hardware planning, software architecture, full-stack development and release engineering. The proprietary implementation remains private. This project is separate from standalone language-model development.

*Documentation baseline: December 2026.*
