# Module 5 — Cross-Conformal

## Purpose

The Cross-Conformal module (S5) is the calibration-reliability layer of ConformalGuard.

Its purpose is to take the `(score, label)` pairs produced during calibration and convert them into a stable decision threshold, even when the number of labeled calibration examples is small. Standard split-conformal calibration relies on a single fixed split of the calibration set, and this split can leave too few correct-answer scores to compute a meaningful threshold — in which case the threshold saturates at its maximum value and the system loses its ability to distinguish reliable answers from unreliable ones.

The project does not fix the fold count or aggregation method in advance. Determining the appropriate number of folds and the most reliable way to combine per-fold thresholds is part of S5's own evaluation work.

## Position in the System

S5 sits between calibration and flagging. It consumes the same `(score, label)` pairs that standard calibration would use, but instead of a single split, it rotates through k folds — using k−1 folds to compute a threshold in each round, so that every calibration example contributes to threshold estimation multiple times rather than once.

The project architecture defines this as: taking the calibration set already produced by S1's scoring and evaluation process, partitioning it into k folds, computing a threshold from each fold rotation, and aggregating the k resulting thresholds into a single final value. This final threshold is what S2 subsequently uses to make pass, review, or flag decisions — S5 does not consume runtime queries directly; it operates entirely on the calibration set.

## Module 5, Flowchart

```mermaid
flowchart TD
    A["S1: (score, label) pairs<br/>from calibration set"] --> B[S5: Cross-Conformal Calibration]

    subgraph B[" "]
        direction TB
        C[Partition calibration set into k folds] --> D[Round 1: calibrate on k-1 folds,<br/>hold out fold 1]
        C --> E[Round 2: calibrate on k-1 folds,<br/>hold out fold 2]
        C --> F[... Round k]
        D --> G{Fold has correct<br/>examples?}
        E --> G
        F --> G
        G -->|Yes| H[Compute threshold via<br/>standard formula]
        G -->|No, empty fold| I[Mark round as<br/>saturated / 1.0]
        H --> J[k threshold values]
        I --> J
        J --> K[Aggregate: take median]
        K --> L[Compute stability metrics:<br/>std dev, stuck rate]
        L --> M[Final threshold +<br/>stability report]
    end

    M --> N[S2: Flagging Decision<br/>pass / review / flag]
```

## Module 5 at a Glance

This should be the final short reference on the Wiki.

**Core principle:** S1 determines how non-conforming a response is. S5 determines how reliably that score can be turned into a threshold when calibration data is limited. S2 determines what operational action is taken once that threshold exists.

*(Note: We deliberately do not document a fixed fold count or aggregation rule here — such as "k = 5" or "aggregate by median" as the settled choice — since the appropriate fold count, alpha value, and aggregation method are open research deliverables, evaluated empirically rather than assumed in advance.)*