# cverse-livekit-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

Requires a running LiveKit server instance and corresponding API credentials (`LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_WS_URL`).

## Required environment variables

- `LIVEKIT_API_KEY`
- `LIVEKIT_API_SECRET`
- `LIVEKIT_WS_URL`

## Invariants you must not break

- LiveKit room creation and token generation must be reliable.
- Media stream processing must be efficient and correct.
