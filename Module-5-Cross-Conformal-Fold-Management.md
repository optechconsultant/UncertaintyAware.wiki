# Fold Management

## Fold Construction
- The calibration dataset is shuffled and split into k equal-sized folds
- Fold size = n / k, rounded as needed for datasets not evenly divisible by k

## Rotation Logic

```mermaid
flowchart TD
    A[100 questions] --> B[5 folds of 20]
    B --> C[Round 1: train folds 2-5, test fold 1]
    B --> D[Round 2: train folds 1,3-5, test fold 2]
    B --> E[Round 3: train folds 1,2,4,5, test fold 3]
    B --> F[Round 4 & 5: rotate similarly]
    C --> G[Every question: trained on 4x, tested on 1x]
    D --> G
    E --> G
    F --> G
```

For each round i (1 to k):
- Fold i is held out
- The remaining k-1 folds are used to compute a threshold via the standard split-conformal formula
- The result is stored as that round's threshold

## Choosing k
- k = 5 is the default starting value
- Smaller k means larger per-fold calibration sets but fewer rotations
- Larger k means more rotations but smaller per-fold calibration sets, which can reintroduce the small-sample saturation problem within each fold
- k should be chosen based on total dataset size — see Open Decisions