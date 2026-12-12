# Projection recovery design

## Current behaviour
The projection subscribes from the beginning and applies create and status events to PostgreSQL. The initial hardening avoids duplicate inserts during sequential replay. Status assignments are repeatable for the same event but older events can still temporarily regress a read model during replay. Multiple concurrent projection workers can race.

## Target design
Persist the last processed event position and processed-event identity in PostgreSQL in the same transaction as the read-model update. Resume from the durable position; use a unique constraint for deduplication. Enforce one ordered projection worker per partition or use an explicit concurrency strategy. Use expected stream revisions for commands and stable versioned event types. For a full rebuild, project into a separate read model and switch only after catch-up.

## Acceptance tests
- Replay a creation event twice: one row, unchanged existing status.
- Replay a complete stream: same final state.
- Stop after committing projection but before acknowledging: restart without duplicate effects.
- Simultaneous duplicate delivery: one logical effect.
- Conflicting stream writes: reject stale expected revision.
- Unknown event version: observable failure or documented skip policy.

Upgrade the historical .NET 7 and preview dependencies before treating the service as maintained. No recovery guarantees have been independently validated yet.
