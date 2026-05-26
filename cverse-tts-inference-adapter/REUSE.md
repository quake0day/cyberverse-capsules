# cverse-tts-inference-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

Specific API keys, voice IDs, or endpoint URLs for OpenAI TTS or Qwen TTS would need to be parameterized or configured by the consumer.

## Required peer capsules

- `cverse-inference-core`

## Invariants you must not break

- TTS plugins must correctly convert text to audio.
- Plugins must adhere to the defined TTS plugin interface.
