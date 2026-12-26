# Reliable AI-Assisted Systems

Two local engineering pilots exploring reliable automation, built with coding agents and independently validated.

## Site Watch
Node.js, local LLM

- Deterministic website health checks; AI analysis only on anomalies.
- 21 automated tests passed. Scheduled live check covered five public URLs; a separate synthetic failure successfully triggered local-model diagnosis.

## Integration Lab
Node.js, SQLite

- An event-ingestion API with durable, client-scoped idempotency and atomic transactions.
- 13 automated tests passed. Six simultaneous requests created one event; five replayed the stored result. Reusing a key with changed data returned HTTP 409.

[Runnable Integration Lab source and tests](https://github.com/aidar-kz/integration-lab) are available in the public repository. The sanitized release includes three additional safety tests (16 total).

Both are local demonstrations, not enterprise production deployments. No private data, credentials or internal addresses are included.
