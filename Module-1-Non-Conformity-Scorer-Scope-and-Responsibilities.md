# Scope & Responsibilities

## Responsibilities

S1 is responsible for:

* Designing the non-conformity scoring function.
* Implementing multiple candidate scoring functions.
* Empirically comparing candidate functions.
* Selecting the best-performing scoring approach.
* Generating non-conformity scores.
* Evaluating correctness during calibration.
* Performing conformal calibration.
* Computing the calibrated threshold.
* Computing the proposed three-zone thresholds.
* Persisting calibration results.
* Handling required model-failure penalisation.
* Providing the scoring interfaces required by the pipeline.
* Validating the selected scorer experimentally.

The project requires at least three candidate scoring functions to be implemented and compared on the calibration dataset. 

## Outside the scope of S1

S1 does **not** own:

* Global pipeline lifecycle management.
* Calibration locking/state transitions.
* Runtime PASS/REVIEW/FLAG policy selection.
* Out-of-domain detection.
* Distribution-shift detection.
* Provenance logging.
* Dashboard functionality.
* Cross-conformal extension research.

The proposal assigns pipeline state/orchestration to S4 and adaptive flagging/drift detection to S2. 

---

## Implementation Deliverables

The project specification requires the following S1 deliverables.

### `scorer.py`

Must contain:

* At least three candidate scoring functions.
* `compute_nonconformity()`
* `calibrate()`
* `predict()`
* `predict_binary()`

### `scoring_evaluation_report.md`

Must document:

* Candidate scoring approaches.
* Separation results.
* Selected scoring function.
* Reason for selection.
* Failure modes of rejected approaches.

The rejected approaches are part of the research contribution rather than disposable experiments. 

### `calibration_results.json`

Must contain:

* Score/label pairs.
* Thresholds.
* Separation statistics.

### Unit tests

Required validation includes:

* Separation ≥ `0.20` on at least one domain.
* Coverage at `α = 0.10`.
* Fault penalisation on simulated model crashes.

---

## Research Workflow

The actual development process for S1 should therefore be:

```mermaid
flowchart TD
    A[Survey Candidate Methods]
    --> B[Define Scoring Signals]
    --> C[Implement ≥3 Candidates]
    --> D[Run Calibration Dataset]
    --> E[Evaluate Correctness]
    --> F[Measure Separation]
    --> G[Compare Candidates]
    --> H[Select Scorer]
    --> I[Calibrate Selected Scorer]
    --> J[Validate Coverage]
    --> K[Validate Fault Handling]
    --> L[Freeze Scorer Version]
```

The important point is that **implementation comes after defining the candidate scoring approaches and evaluation methodology**, not before.
