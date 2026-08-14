# Stability Analysis

## Aggregation

```mermaid
flowchart LR
    A[k per-fold thresholds] --> B[Take median]
    B --> C[Final stable threshold]
```

The k per-fold thresholds are combined by taking their median, producing one final threshold that is more robust than any single fold's result.

## Stability Metrics
- **Standard deviation** across the k threshold values — lower indicates a more stable, reliable threshold
- **Stuck rate** — the proportion of folds (or repeated trials) where the threshold saturates at 1.0

## Comparison Protocol

```mermaid
flowchart TD
    A[Run standard method x20 trials] --> B[Measure std dev + stuck rate]
    C[Run cross-conformal method x20 trials] --> D[Measure std dev + stuck rate]
    B --> E[Compare]
    D --> E
```

Both the standard single-split method and the k-fold cross-conformal method are run across many random trials (for example, 20 trials) at the same dataset size, and their standard deviation and stuck rate are compared directly.

## Scaling Study
The comparison above is repeated at increasing dataset sizes (e.g. 25, 50, 100, 200, 500, 1000) to identify the point at which the standard method becomes adequate on its own, without requiring the cross-conformal fix.