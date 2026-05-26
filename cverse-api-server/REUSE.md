# cverse-api-server — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

`server/internal/kanshan/constants.go` contains hardcoded character IDs and related logic specific to the 'Kanshan' character. `server/internal/api/anonymous_owner.go` and `server/internal/api/kanshan_owner.go` are specific owner implementations. Configuration details are expected to be provided via `CYBERVERSE_CONFIG_PATH` pointing to a project-specific YAML file.

## Required environment variables

- `CYBERVERSE_CONFIG_PATH`
- `LIVEKIT_API_KEY`
- `LIVEKIT_API_SECRET`
- `LIVEKIT_WS_URL`

## Required peer capsules

- `cverse-protobuf`
- `cverse-livekit-adapter`
- `cverse-webrtc-direct-peer`
- `cverse-inference-core`

## Invariants you must not break

- API endpoints must be stable and well-documented.
- Session state must be consistent and recoverable.
- Inference service calls must be robust and handle failures gracefully.
