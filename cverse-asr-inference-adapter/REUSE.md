# cverse-asr-inference-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

Specific API keys or endpoint configurations for Qwen ASR or Whisper would need to be parameterized or configured by the consumer.

## Required peer capsules

- `cverse-inference-core`

## Invariants you must not break

- ASR plugins must correctly transcribe audio inputs.
- Plugins must adhere to the defined ASR plugin interface.
