# cverse-webrtc-direct-peer — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

`server/internal/direct/turn.go` requires configuration for TURN server credentials and public IP (`ICE_PUBLIC_IP`, `TURN_PORT`, `TURN_USERNAME`, `TURN_PASSWORD`). These values need to be parameterized for deployment in different environments.

## Required environment variables

- `ICE_PUBLIC_IP`
- `TURN_PORT`
- `TURN_USERNAME`
- `TURN_PASSWORD`

## Invariants you must not break

- WebRTC connections must be stable and low-latency.
- Media streams must be correctly transmitted and received.
- TURN server must be correctly configured and accessible.
