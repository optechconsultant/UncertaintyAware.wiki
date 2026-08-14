# Interface & Data Contract

## Purpose

Interface & Data Contract defines exactly what Module 5 receives as input and what it returns as output, so that Module 1 (upstream) and Module 2 (downstream) can integrate against it without ambiguity.

## Data Flow

```mermaid
flowchart LR
    A["Input: score + label pairs<br/>+ alpha, k (optional)"] --> B[Module 5:<br/>Cross-Conformal Calibration]
    B --> C["Output: threshold,<br/>fold_thresholds,<br/>stability_metrics"]
```

## Input

A labeled calibration dataset containing:

- `score` — the non-conformity score produced by Module 1 (float, range 0 to 1)
- `label` — correctness of the answer (1 = correct, 0 = wrong)

Optional parameters:

- `alpha` — target error rate (default 0.10)
- `k` — number of folds (default 5)

## Output

- `threshold` — the final aggregated threshold value, consumed by Module 2 for flagging decisions
- `fold_thresholds` — the list of k individual per-fold threshold values, used for stability reporting
- `stability_metrics` — standard deviation and stuck rate across folds/trials

## Contract Guarantees

- Module 5 does not modify or regenerate the `score` or `label` values it receives — it only consumes them
- `threshold` is always a single float in the range 0 to 1, even in saturated/fault cases (see Fault Handling)
- `fold_thresholds` will always contain exactly k values, one per fold rotation

## Related Pages

See **Cross-Conformal Method** for how `threshold` is calculated from the input, and **Fault Handling** for how this contract behaves under missing or malformed input.