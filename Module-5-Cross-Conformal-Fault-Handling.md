# Fault Handling

```mermaid
flowchart TD
    A[Calibration request] --> B{Data valid?}
    B -->|Missing columns / bad types| C[Reject with error]
    B -->|Valid| D{n >= k?}
    D -->|No| E[Reduce k to n, or reject]
    D -->|Yes| F[Build folds]
    F --> G{Any fold has 0 correct examples?}
    G -->|Yes| H[Flag that round's threshold as saturated]
    G -->|No| I[Compute normally]
    H --> J{All folds saturated?}
    I --> K[Return threshold]
    J -->|Yes| L[Return threshold=1.0 with warning]
    J -->|No| K
```

## Empty Fold Correct-Score Set
If a fold's calibration split contains zero correct-labeled examples, the threshold for that round cannot be computed meaningfully and defaults to the maximum value (1.0), consistent with the standard formula's saturation behavior. This round is flagged rather than silently included in the median calculation without note.

## Dataset Too Small for k Folds
If the total dataset size is smaller than k, fold construction is not possible. In this case, k is reduced automatically to at most n, or the calibration request is rejected with a clear error indicating insufficient data.

## Malformed Input Data
Missing `score` or `label` columns, non-numeric scores, or labels outside {0, 1} are rejected at the input-validation stage before any fold logic runs.

## All Folds Saturated
If every fold's threshold saturates at 1.0, the final median will also be 1.0, and this is surfaced explicitly as a warning rather than presented as a normal, trustworthy result.