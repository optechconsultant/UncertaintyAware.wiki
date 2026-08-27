<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SQLite Storage</h1><p>S3 persists events in a single SQLite database rather than plain log files. This allows the dashboard and failure analyser to query events and calculate trends efficiently, even as the database grows to tens of thousands of records.</p><h2>Table Design</h2>
Table | Purpose | Indices
-- | -- | --
events | One row per inference, matching the Event Schema. | topic, timestamp, decision, non_conformity_score
alerts | One row per failure-analyser alert, referencing the topic and time window that triggered it. | topic, created_at

<p>The indices on <code inline="">events</code> support the main dashboard and analyser queries: filtering by topic, time range, decision type, and non-conformity score.</p><h2>Atomic Write Protocol</h2><p>SQLite transactions ensure that each event is written atomically. Readers cannot see a partially written event.</p><pre><code class="language-mermaid">flowchart TD
    A["1. Begin SQLite transaction"] --&gt; B["2. Insert complete event into events"]
    B --&gt; C["3. Commit transaction"]
    C --&gt; D["4. Event becomes visible to readers"]
</code></pre><p>If the process crashes before the transaction is committed, SQLite rolls back the incomplete write. If the commit succeeds, the complete event becomes visible.</p><p>This eliminates the need for separate <code inline="">INPROGRESS</code> and <code inline="">DONE</code> files.</p></body></html><!--EndFragment-->
</body>
</html>