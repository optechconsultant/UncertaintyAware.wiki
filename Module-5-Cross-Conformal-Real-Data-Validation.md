# Real-Data Validation

## Purpose
Confirms the method's behavior holds once synthetic data is replaced with a real, labeled dataset (e.g. sourced from Kaggle, MMLU, or Module 1's own calibration output).

## Required Format
A dataset with at minimum `score` and `label` columns, matching the format described in Input and Output.

## Validation Steps

```mermaid
flowchart TD
    A[Load real dataset] --> B[Run standard vs cross-conformal comparison]
    B --> C{Matches synthetic-data pattern?}
    C -->|Yes| D[Confirmed: reduced variance and stuck rate at small n]
    C -->|No| E[Report deviation - real score distribution differs]
```

1. Load the real dataset in place of synthetic data
2. Re-run the standard vs. cross-conformal comparison described in Stability Analysis
3. Confirm results follow the same pattern observed on synthetic data — reduced variance and stuck rate at small sample sizes
4. Report any deviations from the synthetic-data results, since real data may have different score distributions than the synthetic generator assumed