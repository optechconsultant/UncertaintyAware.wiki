# Inference

Once calibration has completed, the system enters inference mode.

The orchestrator loads the saved calibration state and serves new queries. 

## Runtime flow

```mermaid
flowchart LR
    A[User Question] --> B[LLM]
    B --> C[Generated Answer]
    C --> D[S1 Scorer]
    D --> E[Non-Conformity Score]
    E --> F[S2 Decision Layer]
    F --> G[PASS / REVIEW / FLAG]
```

## Important rule

The **same selected scoring function used during calibration must be applied during inference**.

Otherwise, the runtime score would no longer correspond to the distribution from which the threshold was calibrated.

## Ground truth

Normal inference does not have a reference answer.

Therefore:

```text
Calibration:
Question + Reference → Score + Correctness

Inference:
Question → Answer → Score
```

The project explicitly states that ground truth is unavailable and unnecessary at runtime.
