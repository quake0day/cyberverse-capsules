# cverse-inference-core — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

Configuration details are expected to be provided via `INFERENCE_CONFIG_PATH` pointing to a project-specific YAML file.

## Required environment variables

- `INFERENCE_CONFIG_PATH`

## Required peer capsules

- `cverse-protobuf`

## Invariants you must not break

- gRPC endpoints must be available and respond to requests.
- Plugins must be discoverable and loadable at runtime.
- The core service must provide a consistent interface for all AI capabilities.
