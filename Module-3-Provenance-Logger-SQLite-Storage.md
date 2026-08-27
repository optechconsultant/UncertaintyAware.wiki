<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SQLite Storage</h1>
<p>S3 persists events in a single SQLite database rather than plain log files, so that the query and trend functions in the <a href="https://claude.ai/chat/logging-contract.md">Logging Contract</a> can be answered quickly even as the log grows to tens of thousands of records.</p>
<h2>Table design</h2>

Table | Purpose | Indices
-- | -- | --
events | One row per inference, matching the Event Schema. | topic, timestamp, decision, non_conformity_score
alerts | One row per failure-analyser alert, referencing the topic and time window that triggered it. | topic, created_at


<p>The four indices on <code>events</code> mirror the four ways the dashboard and analyser actually query the table — by topic, by time range, by decision type, and by score band — so no query needs a full table scan as the log grows.</p>
<h2>Atomic write protocol</h2>
<p>A single event write can be interrupted by a crash or a power loss halfway through. To guarantee no reader ever sees a half-written record, every write follows a strict rename protocol rather than an in-place update:</p>
<pre><code class="language-mermaid">flowchart TD
    A["1. Serialise the event and write it\nto a temporary file tagged INPROGRESS"] --&gt; B["2. Flush and fsync the\ntemporary file to disk"]
    B --&gt; C["3. Atomically rename it to DONE\nand insert the row into events"]
    C --&gt; D["4. Any reader only ever\nsees files tagged DONE"]
</code></pre>
<p>Because a filesystem rename is atomic, there is no possible interruption point at which a reader can observe a record that is neither fully absent nor fully present.</p>
<hr>
<p>⬅ <a href="https://claude.ai/chat/event-schema.md">Event Schema</a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://claude.ai/chat/provenance-requirements.md">Provenance Requirements →</a></p></body></html><!--EndFragment-->
</body>
</html># SQLite Storage

S3 persists events in a single SQLite database rather than plain log files, so that the query and trend functions in the [[Logging Contract](https://claude.ai/chat/logging-contract.md)](./logging-contract.md) can be answered quickly even as the log grows to tens of thousands of records.

## Table design

| Table | Purpose | Indices |
|---|---|---|
| `events` | One row per inference, matching the [[Event Schema](https://claude.ai/chat/event-schema.md)](./event-schema.md). | `topic`, `timestamp`, `decision`, `non_conformity_score` |
| `alerts` | One row per failure-analyser alert, referencing the topic and time window that triggered it. | `topic`, `created_at` |

The four indices on `events` mirror the four ways the dashboard and analyser actually query the table — by topic, by time range, by decision type, and by score band — so no query needs a full table scan as the log grows.

## Atomic write protocol

A single event write can be interrupted by a crash or a power loss halfway through. To guarantee no reader ever sees a half-written record, every write follows a strict rename protocol rather than an in-place update:

```mermaid
flowchart TD
    A["1. Serialise the event and write it\nto a temporary file tagged INPROGRESS"] --> B["2. Flush and fsync the\ntemporary file to disk"]
    B --> C["3. Atomically rename it to DONE\nand insert the row into events"]
    C --> D["4. Any reader only ever\nsees files tagged DONE"]
```

Because a filesystem rename is atomic, there is no possible interruption point at which a reader can observe a record that is neither fully absent nor fully present.

---
⬅ [[Event Schema](https://claude.ai/chat/event-schema.md)](./event-schema.md) &nbsp;&nbsp;|&nbsp;&nbsp; [[Provenance Requirements →](https://claude.ai/chat/provenance-requirements.md)](./provenance-requirements.md)