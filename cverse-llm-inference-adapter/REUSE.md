# cverse-llm-inference-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

Specific API keys, model names, or endpoint URLs for OpenAI or Qwen would need to be parameterized or configured by the consumer.

## Required peer capsules

- `cverse-inference-core`

## Invariants you must not break

- LLM plugins must correctly generate text responses.
- Plugins must adhere to the defined LLM plugin interface.
