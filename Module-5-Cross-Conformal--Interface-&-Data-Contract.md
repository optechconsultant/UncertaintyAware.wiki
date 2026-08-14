#  Interface & Data Contract

```mermaid
flowchart LR
    A["Input: score + label pairs<br/>+ alpha, k (optional)"] --> B[Module 5: Cross-Conformal Calibration]
    B --> C["Output: threshold,<br/>fold_thresholds,<br/>stability_metrics"]
```

## Input
A labeled calibration dataset containing:
- `score` — the non-conformity score produced by Module 1 (float, 0 to 1)
- `label` — correctness of the answer (1 = correct, 0 = wrong)

Optional parameters:
- `alpha` — target error rate (default 0.10)
- `k` — number of folds (default 5)

## Output
- `threshold` — the final aggregated threshold value, consumed by Module 2 for flagging decisions
- `fold_thresholds` — the list of k individual per-fold threshold values, for stability reporting
- `stability_metrics` — standard deviation and stuck rate across folds/trials