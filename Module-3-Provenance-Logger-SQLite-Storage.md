<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SQLite Storage</h1><p>S3 persists events in a single SQLite database rather than plain log files. This allows the dashboard and failure analyser to query events and calculate trends efficiently, even as the database grows to tens of thousands of records.</p><h2>Table Design</h2>
Table | Purpose | Indices
-- | -- | --
events | One row per inference, matching the Event Schema. | topic, timestamp, decision, non_conformity_score
alerts | One row per failure-analyser alert, referencing the topic and time window that triggered it. | topic, created_at

<p>The indices on the <code inline="">events</code> table correspond to the main query patterns used by the dashboard and analyser: filtering by topic, time range, decision type, and non-conformity score. This avoids unnecessary full-table scans as the event log grows.</p><h2>Atomic Write Protocol</h2><p>SQLite transactions ensure that each event is written atomically. A reader will never see a partially written database row.</p><pre><code class="language-mermaid">flowchart TD
    A["1. Begin SQLite transaction"] --&gt; B["2. Insert complete event into events"]
    B --&gt; C["3. Commit transaction"]
    C --&gt; D["4. Event becomes visible to readers"]

    C --&gt;|Commit fails or process crashes| E["Transaction is rolled back"]
    E --&gt; F["No incomplete event is visible"]
</code></pre><p>If the process crashes or power is lost before the transaction is committed, SQLite rolls back the incomplete transaction. If the commit succeeds, the complete event becomes visible to readers.</p><p>This provides atomicity without requiring separate <code inline="">INPROGRESS</code> and <code inline="">DONE</code> files.</p><hr><p>⬅ <a href="https://claude.ai/chat/event-schema.md">Event Schema</a> | <a href="https://claude.ai/chat/provenance-requirements.md">Provenance Requirements →</a></p></body></html><!--EndFragment-->
</body>
</html># SQLite Storage

S3 persists events in a single SQLite database rather than plain log files. This allows the dashboard and failure analyser to query events and calculate trends efficiently, even as the database grows to tens of thousands of records.

## Table Design

| Table    | Purpose                                                                                      | Indices                                                  |
| -------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `events` | One row per inference, matching the [[Event Schema](https://claude.ai/chat/event-schema.md)](https://claude.ai/chat/event-schema.md).  | `topic`, `timestamp`, `decision`, `non_conformity_score` |
| `alerts` | One row per failure-analyser alert, referencing the topic and time window that triggered it. | `topic`, `created_at`                                    |

The indices on the `events` table correspond to the main query patterns used by the dashboard and analyser: filtering by topic, time range, decision type, and non-conformity score. This avoids unnecessary full-table scans as the event log grows.

## Atomic Write Protocol

SQLite transactions ensure that each event is written atomically. A reader will never see a partially written database row.

```mermaid
flowchart TD
    A["1. Begin SQLite transaction"] --> B["2. Insert complete event into events"]
    B --> C["3. Commit transaction"]
    C --> D["4. Event becomes visible to readers"]

    C -->|Commit fails or process crashes| E["Transaction is rolled back"]
    E --> F["No incomplete event is visible"]
```

If the process crashes or power is lost before the transaction is committed, SQLite rolls back the incomplete transaction. If the commit succeeds, the complete event becomes visible to readers.

This provides atomicity without requiring separate `INPROGRESS` and `DONE` files.

---

⬅ [[Event Schema](https://claude.ai/chat/event-schema.md)](https://claude.ai/chat/event-schema.md)   |   [[Provenance Requirements →](https://claude.ai/chat/provenance-requirements.md)](https://claude.ai/chat/provenance-requirements.md)