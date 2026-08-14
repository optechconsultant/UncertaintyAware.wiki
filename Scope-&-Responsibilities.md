# Scope & Responsibilities

## In Scope
- Computing a calibration threshold from a labeled (score, correctness) dataset using k-fold rotation
- Aggregating per-fold thresholds into a single final threshold
- Measuring and reporting threshold stability (variance across folds)
- Comparing k-fold cross-conformal calibration against standard single-split calibration

## Out of Scope
- Producing the non-conformity score itself (Module 1)
- Deciding what action to take once a threshold is applied (Module 2)
- Logging or storing calibration history (Module 3)

## Dependencies
- Requires a labeled dataset of (score, correctness) pairs, sourced from Module 1
- Does not require real-time data — can run entirely offline during calibration