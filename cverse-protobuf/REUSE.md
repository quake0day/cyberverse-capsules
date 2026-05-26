# cverse-protobuf — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

None. This capsule is highly reusable as it only contains interface definitions and generated code.

## Invariants you must not break

- The .proto files must be valid Protobuf definitions.
- Generated code must accurately reflect the .proto definitions.
