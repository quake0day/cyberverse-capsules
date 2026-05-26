# cverse-voice-llm-inference-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

The `doubao_config.py` contains specific Doubao API configurations. The Persona Agent's default tools and agent logic might need customization for different use cases or domains.

## Required peer capsules

- `cverse-inference-core`
- `cverse-llm-inference-adapter`

## Invariants you must not break

- VoiceLLM plugins must process real-time audio/text inputs and generate appropriate responses.
- Persona Agent must maintain conversational context and execute tasks reliably.
- Plugins must adhere to the defined VoiceLLM plugin interface.
