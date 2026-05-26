# Decomposition

**Source:** `https://github.com/dsd2077/CyberVerse`

**Plan summary.** This repository implements a real-time digital human interaction system, CyberVerse, featuring a Vue.js frontend, a Go backend for orchestration and real-time media, and a Python inference backend for various AI models (ASR, LLM, TTS, Avatar, RAG, VoiceLLM). The decomposition aims to separate core services, AI model adapters, and the frontend application into reusable capsules, while identifying project-specific elements as templates or leftover files.

## Capsules produced (13)

- [`cverse-protobuf`](cverse-protobuf/) — see [REUSE.md](cverse-protobuf/REUSE.md)
- [`cverse-frontend-app`](cverse-frontend-app/) — see [REUSE.md](cverse-frontend-app/REUSE.md)
- [`cverse-api-server`](cverse-api-server/) — see [REUSE.md](cverse-api-server/REUSE.md)
- [`cverse-inference-core`](cverse-inference-core/) — see [REUSE.md](cverse-inference-core/REUSE.md)
- [`cverse-asr-inference-adapter`](cverse-asr-inference-adapter/) — see [REUSE.md](cverse-asr-inference-adapter/REUSE.md)
- [`cverse-llm-inference-adapter`](cverse-llm-inference-adapter/) — see [REUSE.md](cverse-llm-inference-adapter/REUSE.md)
- [`cverse-tts-inference-adapter`](cverse-tts-inference-adapter/) — see [REUSE.md](cverse-tts-inference-adapter/REUSE.md)
- [`cverse-avatar-inference-adapter`](cverse-avatar-inference-adapter/) — see [REUSE.md](cverse-avatar-inference-adapter/REUSE.md)
- [`cverse-voice-llm-inference-adapter`](cverse-voice-llm-inference-adapter/) — see [REUSE.md](cverse-voice-llm-inference-adapter/REUSE.md)
- [`cverse-rag-inference-adapter`](cverse-rag-inference-adapter/) — see [REUSE.md](cverse-rag-inference-adapter/REUSE.md)
- [`cverse-livekit-adapter`](cverse-livekit-adapter/) — see [REUSE.md](cverse-livekit-adapter/REUSE.md)
- [`cverse-webrtc-direct-peer`](cverse-webrtc-direct-peer/) — see [REUSE.md](cverse-webrtc-direct-peer/REUSE.md)
- [`cverse-deployment-templates`](cverse-deployment-templates/) — see [REUSE.md](cverse-deployment-templates/REUSE.md)

## Leftover files: 61

These files are considered leftover because they are either project-specific metadata (.git*, .nvmrc, .vscode, root package/pyproject files), documentation tailored to this specific project and its features (docs/), build/development scripts unique to this repository's setup (Makefile, scripts/), or integration/unit tests that validate the overall system's functionality rather than a single reusable capsule's internal logic (tests/). They are not designed for direct reuse in other projects without significant modification or are specific to the original repository's context.

## Next steps

```bash
# Validate every produced capsule
capsule validate .

# Reconstruct the whole composition into a runnable site
capsule reconstruct --from . --out ./out
```
