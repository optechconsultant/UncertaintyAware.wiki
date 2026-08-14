# Module 3 — Provenance Logger

## Module Overview

### Purpose

The **Provenance Logger (S3)** is responsible for recording the important inputs, intermediate results, decisions, and execution metadata produced by the ConformalGuard pipeline.

Its purpose is to provide a reliable, queryable, and auditable history of model outputs and downstream decisions.

The logger does not decide whether an answer is correct or whether a query is in-domain. Instead, it records the results produced by the upstream scoring and decision modules so that later components can analyze failures, detect trends, verify flagged outputs, and reproduce system behaviour.

### Position in the System

```text
User / Query
     ↓
LLM
     ↓
S1 — Non-Conformity Scorer
     ↓
Non-Conformity Score
     ↓
S2 — Adaptive Flagging
     ↓
PASS / REVIEW / FLAG
     ↓
S3 — Provenance Logger
     ├── JSONL Audit Log
     └── SQLite Database
             ↓
      ┌──────┴────────┐
      ↓               ↓
S3 Failure Analyzer   S3 Oracle
      ↓               ↓
Trend / Failure       Ground-Truth
Analysis              Verification
                      ↓
                Calibration Trigger
```

### Responsibilities

S3 is responsible for:

1. Recording each processed query and answer.
2. Recording intermediate scoring outputs supplied by S1.
3. Recording the final non-conformity score.
4. Recording the decision produced by S2.
5. Recording threshold and scoring metadata.
6. Recording timestamps and query ordering information.
7. Maintaining an append-only JSONL audit log.
8. Maintaining a SQLite representation for efficient analysis.
9. Preventing incomplete batches from being treated as completed logs.
10. Providing data to the failure-analysis and Oracle components.

### Storage Model

S3 maintains two complementary representations:

| Storage | Purpose |
|---|---|
| `results_log.jsonl` | Append-oriented, human-readable provenance record |
| `provenance.db` | Structured storage for filtering, aggregation, and statistical analysis |

During processing, the JSONL file is first written as:

```text
results_log_INPROGRESS.jsonl
```

After the complete batch has been successfully written, it is atomically renamed to:

```text
results_log.jsonl
```

### Operational Principle

The logger should record what the other modules actually produced. It should not silently recalculate upstream scores or alter decisions.

For example:

```json
{
  "query_index": 101,
  "topic": "biology",
  "question": "What is photosynthesis?",
  "answer": "Photosynthesis converts light energy into chemical energy.",
  "non_conformity_score": 0.18,
  "decision": "PASS",
  "oracle_eligible": false
}
```

The exact intermediate-score structure is defined by the Module 1 scoring contract.

### Outputs

S3 provides data for:

- Failure analysis
- Topic-level statistics
- Trend analysis
- Drift/failure alerts
- Oracle verification
- Calibration-pair collection
- Reproducibility
- Audit and debugging
- Dashboard integration

### Non-Responsibilities

S3 does **not**:

- Generate the LLM answer.
- Calculate the primary non-conformity score.
- Decide PASS / REVIEW / FLAG.
- Determine whether a query is out of domain.
- Perform model recalibration.
- Modify upstream decisions.

Those responsibilities belong to the corresponding modules.

### Related Pages

- [Logging Contract](Logging-Contract.md)
- [Event Schema](Event-Schema.md)
- [SQLite Storage](SQLite-Storage.md)
- [Provenance Requirements](Provenance-Requirements.md)
- [Evaluation](Evaluation.md)
