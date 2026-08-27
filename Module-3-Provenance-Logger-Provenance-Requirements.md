# Provenance Requirements

Provenance defines the guarantees that the S3 storage layer must provide for every inference event. These guarantees apply regardless of the underlying implementation and are intended to ensure that the event history remains reliable, complete, correctly ordered, and isolated from the rest of the system.

Every requirement described in this document is directly evaluated by the [Evaluation](./evaluation.md) suite.

## Core Guarantees

| Guarantee | Requirement | Expected Behaviour |
|---|---|---|
| **Durability** | No lost writes. Once `log_result()` returns `True`, the event must survive a crash or restart immediately afterward. | A successfully acknowledged event must remain available after the S3 process is restarted. |
| **Atomicity** | No partially written records. A reader must never observe an incomplete event. | An event is either completely committed or completely absent. |
| **Ordering** | Records must maintain chronological consistency. | `query()` and `trend()` must return records according to their event timestamps, regardless of write concurrency. |
| **Completeness** | Faults and abnormal model responses must be recorded rather than silently discarded. | Crashes, empty responses, and other failures must generate an event with `fault: true`. |
| **Isolation** | Other modules must not access the storage implementation directly. | Modules communicate with S3 only through the Logging Contract and never access the SQLite database or `pipeline_state.json` directly. |

---

## 1. Durability

Durability guarantees that a successfully recorded event is not lost.

When `log_result()` returns `True`, S3 is making a persistence guarantee to the caller. The event must therefore already be safely committed to persistent storage and must remain available after an immediate process crash or restart.

### Requirement

```text
log_result(event) → True