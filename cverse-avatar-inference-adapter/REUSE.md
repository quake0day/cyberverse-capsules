# cverse-avatar-inference-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

This capsule bundles two large, complex model implementations (FlashHead and SoulX-LiveAct). While the plugin interface is generic, the models themselves are highly specialized. Consumers would likely replace these with their own avatar models or use pre-trained versions. Model weights and specific training data are not included but are implied dependencies for these models to function.

## Required peer capsules

- `cverse-inference-core`

## Invariants you must not break

- Avatar plugins must generate video streams from audio/visual inputs.
- Plugins must adhere to the defined avatar plugin interface.
- Output video must be synchronized with audio.
