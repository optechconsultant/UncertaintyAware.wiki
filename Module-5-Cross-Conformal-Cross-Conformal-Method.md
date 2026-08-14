# Cross-Conformal Method

## Standard Split-Conformal Calibration
Given n correct-answer scores, the threshold is the value at position:

    ceil((n + 1) * (1 - alpha))

in the sorted list of scores, where alpha is the allowed error rate.

## The Small-Sample Problem

```mermaid
flowchart TD
    A[Small calibration set] --> B[Standard threshold formula]
    B --> C{Position exceeds available scores?}
    C -->|Yes| D[Threshold saturates at 1.0 - bug]
    C -->|No| E[Usable threshold]
```

When n is small, the position calculated by the formula can exceed the number of available scores, causing the threshold to saturate at its maximum value (1.0) instead of producing a usable cutoff.

## The Cross-Conformal Fix

```mermaid
flowchart LR
    A[Calibration set] --> B[Split into k folds]
    B --> C[Round 1: hold out fold 1]
    B --> D[Round 2: hold out fold 2]
    B --> E[... Round k]
    C --> F[k threshold values]
    D --> F
    E --> F
    F --> G[Combine into final threshold]
```

1. Divide the calibration set into k equal folds
2. For each of the k rounds, hold out one fold and calibrate a threshold using the remaining k-1 folds
3. Repeat for all k folds, producing k threshold values
4. Combine the k thresholds into one final threshold (see Stability Analysis for aggregation method)

This reuses each data point in k-1 of the k calibration rounds, rather than only ever appearing in one fixed half of the data.