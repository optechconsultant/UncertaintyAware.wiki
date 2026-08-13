# Interface & Data Contract

The detailed I/O reference is maintained separately as the module's contract.

## Calibration

### Inputs

| Input                 | Description                                     |
| --------------------- | ----------------------------------------------- |
| Question              | Calibration question given to the LLM           |
| Reference answer      | Ground truth used for correctness evaluation    |
| LLM                   | Model used to generate the answer               |
| `α`                   | Target miscoverage level                        |
| Scoring configuration | Configuration for the selected scoring approach |

### Outputs

| Output               | Description                               |
| -------------------- | ----------------------------------------- |
| Generated answer     | LLM response                              |
| Non-conformity score | Score in `[0,1]`                          |
| Correctness label    | Correct / incorrect                       |
| `q̂`                 | Calibrated conformal threshold            |
| `θ_low`              | Lower proposed threshold                  |
| `θ_high`             | Upper proposed threshold                  |
| Calibration results  | Scores, labels, thresholds and statistics |

## Inference

### Inputs

| Input             | Description                                  |
| ----------------- | -------------------------------------------- |
| Question          | New user question                            |
| LLM               | Model generating the answer                  |
| Selected scorer   | Scoring function selected during calibration |
| Calibration state | Active calibrated threshold/state            |

### Outputs

| Output               | Description                                      |
| -------------------- | ------------------------------------------------ |
| Generated answer     | LLM response                                     |
| Non-conformity score | Score in `[0,1]`                                 |
| Binary prediction    | Threshold-based conforming/non-conforming result |

The project requires `scorer.py` to expose `compute_nonconformity()`, `calibrate()`, `predict()`, and `predict_binary()`. 

---

## Integration

### S1 ↔ S4

S4 is the pipeline orchestrator.

The project specifies that `pipeline.py` controls the global pipeline state through `pipeline_state.json`.

Relevant states include:

* `calibration`
* `locked`
* `inference`

During calibration:

```mermaid
flowchart TD
    S4[S4] --> L[mode = locked]
    L --> R[run S1 calibration]
    R --> S[save calibration results]
    S --> I[mode = inference]
```

External queries receive a calibration response while the system is locked. 

**Boundary:** S4 controls lifecycle. S1 performs scoring and calibration.

### S1 → S2

S1 provides:

```text
non_conformity_score
```

S2 consumes that score for downstream flagging.

S2 owns the adaptive flagging policies, OOD detection, and drift-related logic. 

Therefore:

```mermaid
flowchart LR
    S1[S1] -- score --> S2[S2]
    S2 --> D[PASS / REVIEW / FLAG]
```

S1 should not duplicate S2's policy logic.

### S1 → S3

S3 records the inference provenance.

The logger is expected to record the non-conformity score and the intermediate scoring outputs produced by S1. The proposal states that the logger schema must be agreed with S1 once the scoring function is finalized. 

This means the final S1 scoring output schema must be stable enough for S3 to consume.

---

## Persistence

The project currently specifies two important artifacts.

### `calibration_results.json`

Contains calibration results including:

* Score/label pairs.
* Thresholds.
* Separation statistics.

### `pipeline_state.json`

Owned by S4 and used for operational pipeline state.

It contains:

* Current mode.
* Calibration completion state.
* Current thresholds.
* Drift status.

During recalibration, the previous calibration results are archived before being overwritten. 

**Ownership:**
* **S1**: produces calibration outputs
* **S4**: owns global pipeline state
