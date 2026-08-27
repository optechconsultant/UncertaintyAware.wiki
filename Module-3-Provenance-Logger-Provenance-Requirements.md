<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Provenance Requirements</h1>
<p>These are the non-functional guarantees the store must uphold regardless of implementation detail. Every deliverable on this page is tested directly in <a href="https://claude.ai/chat/evaluation.md">Evaluation</a>.</p>

Guarantee | Requirement
-- | --
Durability | No lost writes. Once log_result() returns True, the event survives a crash or restart immediately afterward.
Atomicity | No half-written records. A reader never observes a record that is partially serialised, per the write protocol in SQLite Storage.
Ordering | Chronological consistency. query() and trend() always return records in true timestamp order, even under concurrent writes.
Completeness | Faults are logged, not dropped. A crashed or empty model response is still recorded, with fault: true, rather than silently skipped.
Isolation | No direct access. Every other module reaches S3 only through the Logging Contract — never by touching the SQLite file or pipeline_state.json directly.


<h2>Proposed upgrade — tamper-evident integrity</h2>
<p><strong><code>integrity.py</code></strong> <code>[PROPOSED]</code></p>
<p>Beyond the baseline requirements above, each record can additionally store <code>SHA-256(prev_hash + record)</code>, forming a hash chain across the whole log. A <code>verify_integrity()</code> pass can then prove the log has not been edited or reordered after the fact — turning the provenance store from "a file that could be edited" into an auditable trail, which matters if the system's decisions are ever reviewed after an incident.</p>
<hr>
<p>⬅ <a href="https://claude.ai/chat/sqlite-storage.md">SQLite Storage</a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://claude.ai/chat/evaluation.md">Evaluation →</a></p></body></html><!--EndFragment-->
</body>
</html># Provenance Requirements

These are the non-functional guarantees the store must uphold regardless of implementation detail. Every deliverable on this page is tested directly in [[Evaluation](https://claude.ai/chat/evaluation.md)](./evaluation.md).

| Guarantee | Requirement |
|---|---|
| **Durability** | No lost writes. Once `log_result()` returns `True`, the event survives a crash or restart immediately afterward. |
| **Atomicity** | No half-written records. A reader never observes a record that is partially serialised, per the write protocol in [[SQLite Storage](https://claude.ai/chat/sqlite-storage.md)](./sqlite-storage.md). |
| **Ordering** | Chronological consistency. `query()` and `trend()` always return records in true timestamp order, even under concurrent writes. |
| **Completeness** | Faults are logged, not dropped. A crashed or empty model response is still recorded, with `fault: true`, rather than silently skipped. |
| **Isolation** | No direct access. Every other module reaches S3 only through the [[Logging Contract](https://claude.ai/chat/logging-contract.md)](./logging-contract.md) — never by touching the SQLite file or `pipeline_state.json` directly. |

## Proposed upgrade — tamper-evident integrity

**`integrity.py`** `[PROPOSED]`

Beyond the baseline requirements above, each record can additionally store `SHA-256(prev_hash + record)`, forming a hash chain across the whole log. A `verify_integrity()` pass can then prove the log has not been edited or reordered after the fact — turning the provenance store from "a file that could be edited" into an auditable trail, which matters if the system's decisions are ever reviewed after an incident.

---
⬅ [[SQLite Storage](https://claude.ai/chat/sqlite-storage.md)](./sqlite-storage.md) &nbsp;&nbsp;|&nbsp;&nbsp; [[Evaluation →](https://claude.ai/chat/evaluation.md)](./evaluation.md)