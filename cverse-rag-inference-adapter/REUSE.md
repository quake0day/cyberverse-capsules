# cverse-rag-inference-adapter — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

The RAG engine might require configuration for specific vector databases, embedding models, or knowledge source connectors, which would need to be parameterized by the consumer.

## Required peer capsules

- `cverse-inference-core`

## Invariants you must not break

- The RAG engine must retrieve relevant information based on queries.
- Plugins must adhere to the defined RAG plugin interface.
