# Provenance Requirements

These are the non-functional guarantees that S3 must uphold regardless of implementation details. Every requirement on this page is tested directly in [Evaluation](./evaluation.md).

## Guarantees

| Guarantee | Requirement |
|---|---|
| **Durability** | No lost writes. Once `log_result()` returns `True`, the event must survive a crash or restart immediately afterward. |
| **Atomicity** | No partially written records. A reader must never observe a record that is only partially serialised, as described in [SQLite Storage](./sqlite-storage.md). |
| **Ordering** | Chronological consistency. `query()` and `trend()` must return records in true timestamp order, even when multiple writes occur concurrently. |
| **Completeness** | Faults must be logged rather than dropped. A crashed or empty model response must still produce a record with `fault: true` instead of being silently skipped. |
| **Isolation** | No direct database access. Other modules must interact with S3 only through the [Logging Contract](./logging-contract.md). They must never access the SQLite database or `pipeline_state.json` directly. |

## Proposed Upgrade: Tamper-Evident Integrity

**`integrity.py` — PROPOSED**

As an additional integrity mechanism, each record can store a SHA-256 hash derived from the previous record's hash and the current record:

```text
SHA-256(prev_hash + record)