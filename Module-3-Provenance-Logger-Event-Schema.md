<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Module 3 — Event Schema</h1>
<p><a href="https://claude.ai/chat/Overview.md">← Back to Overview</a></p>
<p>Each provenance event is a single JSON object combining the relevant outputs of Module 1 and Module 2, plus Module 3's own bookkeeping fields. This is the record produced under the rules in the <a href="https://claude.ai/chat/Logging-Contract.md">Logging Contract</a>.</p>
<hr>
<h2>Schema</h2>
<pre><code class="language-json">{
  "event_id": "uuid-v4",
  "run_id": "string",
  "timestamp": "ISO-8601 UTC",
  "pipeline_stage": "calibration | inference",

  "query": "string",
  "model_output": "string",

  "non_conformity_score": "float [0,1]",
  "ood_threshold": "float",
  "conformal_threshold": "float",
  "initial_ood_centroid": "vector&lt;float&gt; | reference id",

  "ood_status": "In_domain | Out_of_domain",
  "decision": "PASS | REVIEW | FLAG",
  "drift_status": "NO_Drift | Drift",
  "final_decision": "PASS | REVIEW | FLAG | FLAG+DRIFT",
  "alpha": "float",
  "ks_drift_detector": "NO_Drift | Drift",

  "correctness_label": "correct | incorrect | null",
  "binary_prediction": "conforming | non_conforming | null",

  "pipeline_state_ref": "string | null",
  "schema_version": "string"
}
</code></pre>
<hr>
<h2>Field notes</h2>
<ul>
<li><strong><code>final_decision</code></strong> is derived once, at write time, from <code>decision</code> + <code>drift_status</code> per Module 2's override rule (<code>FLAG + DRIFT</code> whenever drift is detected, regardless of the original decision). Module 3 stores both the pre-override <code>decision</code> and the resolved <code>final_decision</code> so failure analysis can distinguish "flagged on conformal grounds" from "flagged on drift grounds."</li>
<li><strong><code>correctness_label</code></strong> and <strong><code>binary_prediction</code></strong> are only populated in <code>calibration</code> and <code>inference</code> modes respectively, matching Module 1's two operating modes — the other is stored as <code>null</code>, not omitted, so the schema stays uniform across rows.</li>
<li><strong><code>initial_ood_centroid</code></strong> is stored as a reference (id/pointer) rather than the raw vector inline, to keep event rows small; the raw centroid is persisted once per calibration run, not per query.</li>
<li><strong><code>schema_version</code></strong> is included on every event so the Failure Pattern Analyser (and any future consumer) can handle schema evolution without breaking on old rows.</li>
</ul>
<hr>
<h2>Storage split</h2>
<p>Every event is written to <strong>two sinks</strong> on every successful commit:</p>

Sink | Purpose
-- | --
SQLite | Structured, queryable store — used by the Failure Pattern Analyser and any dashboarding.
JSONL (append-only file) | Raw, human-readable, replay-safe audit trail — used for recovery and external audit, independent of the SQLite engine.


<p>This dual-write is not redundancy for its own sake: SQLite gives query performance, JSONL gives a format that survives database corruption and is trivially diffable/greppable.</p>
<p>See <a href="https://claude.ai/chat/SQLite-Storage.md">SQLite Storage</a> for the table definition and write protocol.</p></body></html><!--EndFragment-->
</body>
</html># Module 3 — Event Schema

[[← Back to Overview](https://claude.ai/chat/Overview.md)](Overview.md)

Each provenance event is a single JSON object combining the relevant outputs of Module 1 and Module 2, plus Module 3's own bookkeeping fields. This is the record produced under the rules in the [[Logging Contract](https://claude.ai/chat/Logging-Contract.md)](Logging-Contract.md).

---

## Schema

```json
{
  "event_id": "uuid-v4",
  "run_id": "string",
  "timestamp": "ISO-8601 UTC",
  "pipeline_stage": "calibration | inference",

  "query": "string",
  "model_output": "string",

  "non_conformity_score": "float [0,1]",
  "ood_threshold": "float",
  "conformal_threshold": "float",
  "initial_ood_centroid": "vector<float> | reference id",

  "ood_status": "In_domain | Out_of_domain",
  "decision": "PASS | REVIEW | FLAG",
  "drift_status": "NO_Drift | Drift",
  "final_decision": "PASS | REVIEW | FLAG | FLAG+DRIFT",
  "alpha": "float",
  "ks_drift_detector": "NO_Drift | Drift",

  "correctness_label": "correct | incorrect | null",
  "binary_prediction": "conforming | non_conforming | null",

  "pipeline_state_ref": "string | null",
  "schema_version": "string"
}
```

---

## Field notes

- **`final_decision`** is derived once, at write time, from `decision` + `drift_status` per Module 2's override rule (`FLAG + DRIFT` whenever drift is detected, regardless of the original decision). Module 3 stores both the pre-override `decision` and the resolved `final_decision` so failure analysis can distinguish "flagged on conformal grounds" from "flagged on drift grounds."
- **`correctness_label`** and **`binary_prediction`** are only populated in `calibration` and `inference` modes respectively, matching Module 1's two operating modes — the other is stored as `null`, not omitted, so the schema stays uniform across rows.
- **`initial_ood_centroid`** is stored as a reference (id/pointer) rather than the raw vector inline, to keep event rows small; the raw centroid is persisted once per calibration run, not per query.
- **`schema_version`** is included on every event so the Failure Pattern Analyser (and any future consumer) can handle schema evolution without breaking on old rows.

---

## Storage split

Every event is written to **two sinks** on every successful commit:

| Sink | Purpose |
|---|---|
| **SQLite** | Structured, queryable store — used by the Failure Pattern Analyser and any dashboarding. |
| **JSONL (append-only file)** | Raw, human-readable, replay-safe audit trail — used for recovery and external audit, independent of the SQLite engine. |

This dual-write is not redundancy for its own sake: SQLite gives query performance, JSONL gives a format that survives database corruption and is trivially diffable/greppable.

See [[SQLite Storage](https://claude.ai/chat/SQLite-Storage.md)](SQLite-Storage.md) for the table definition and write protocol.