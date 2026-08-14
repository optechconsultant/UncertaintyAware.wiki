# Evaluation

## Synthetic Data Validation
Before real data is used, the method is validated on synthetic (score, label) pairs with a known, controllable distribution, to confirm:
- The standard method's saturation bug is reproducible at small n
- The cross-conformal method avoids saturation under the same conditions

## Success Criteria
- Cross-conformal threshold standard deviation is lower than the standard method's at small n (e.g. n = 25)
- Cross-conformal stuck rate is at or near 0% where the standard method's stuck rate is significantly above 0%
- At larger n, both methods should converge to similar threshold values

```mermaid
flowchart LR
    A[Synthetic data, varying n] --> B[Run both methods]
    B --> C[Compare std dev + stuck rate]
    C --> D{Cross-conformal better at small n?}
    D -->|Yes| E[Success criteria met]
    D -->|No| F[Investigate and re-tune]
```

## Reporting
Results are reported as a comparison table across dataset sizes, showing threshold mean, standard deviation, and stuck rate for both methods side by side.