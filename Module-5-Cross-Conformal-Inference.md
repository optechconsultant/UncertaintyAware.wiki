# Inference

## Purpose

Inference describes how Module 5's cross-conformal method is applied once real, labeled data is available — replacing the synthetic data used during initial development and testing.

## Position in the Workflow

```mermaid
flowchart TD
    A[Synthetic data validation<br/>see Evaluation] --> B{Method confirmed<br/>working?}
    B -->|Yes| C[Load real labeled dataset]
    B -->|No| D[Return to Cross-Conformal Method<br/>and re-validate]
    C --> E[Run standard vs cross-conformal<br/>comparison on real data]
    E --> F{Matches synthetic-data pattern?}
    F -->|Yes| G[Confirmed: reduced variance<br/>and stuck rate at small n]
    F -->|No| H[Report deviation -<br/>real score distribution differs]
```

## Required Format

A dataset with at minimum `score` and `label` columns, matching the format described in Interface & Data Contract.

## Real-Data Source Options

- A labeled question-answering dataset (e.g. MMLU, or a Kaggle science QA set)
- Module 1's own calibration output, once its scoring function and correctness evaluation are finalized

## Validation Steps

1. Load the real dataset in place of synthetic data
2. Re-run the standard vs. cross-conformal comparison described in Stability Analysis
3. Confirm results follow the same pattern observed on synthetic data — reduced variance and stuck rate at small sample sizes
4. Report any deviations from the synthetic-data results, since real data may have a different score distribution than the synthetic generator assumed

## Related Pages

See **Evaluation** for the synthetic-data baseline this stage is compared against, and **Open Decisions** for which real dataset is ultimately selected for the paper's reported results.