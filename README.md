# Voice Exchanger

Desktop app for **real-time voice transformation**. It captures the microphone, streams 20 ms frames of 16 kHz mono PCM over a local WebSocket to a Node.js server, runs each frame through a pluggable voice model, and plays the transformed audio back. The end-to-end latency target is under 200 ms.

```
 mic ─► AudioWorklet ─► Electron renderer ─► WebSocket (localhost) ─► provider ─► model
                                                                         │
 speaker / virtual mic ◄── jitter buffer ◄── WebSocket ◄─────────────────┘
```

| provider | how it works |
|---|---|
| `inhouse` (default) | Any local CommonJS model exporting `createModel()` or `process()` |
| `resemble` | Resemble AI streaming API, plus Python scripts to create, upload and build a voice |
| `voicemod` | Voicemod desktop app, which transforms OS audio directly |

**Stack:** Electron, Node.js, WebSockets, Web Audio (AudioWorklet), Python scripts for the Resemble AI API.

## Quick start

```powershell
cd voice-pipeline
copy .env.example .env
npm install
npm start
```

Setup, provider switching, the latency budget and troubleshooting are in **[voice-pipeline/README.md](voice-pipeline/README.md)**.
